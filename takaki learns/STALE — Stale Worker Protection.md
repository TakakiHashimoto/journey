**期限切れになった古いWorkerが、新しいWorkerによる正常な同期結果を上書きしてしまう問題を解決**

例えば、worker Aが先にleaseを取得し処理をロックしたのに処理に時間がかかりleaseのexpireが切れ、
worker Bが次にleaseを取得。そのままworker Bの処理が終わりデータを更新。
なのにworker Aが今更worker Bの最新を上書きしてしまう可能性がある、それを防ぎたい。

今回の問題を解決するための核心は、**Workerがデータを書き込む瞬間に、そのWorkerがまだ書き込み権限を持っているかをPostgreSQL側で検証すること**です。

Leaseの有効期限が切れても、Worker Aの処理自体は停止しません。そのため、Worker Aを停止させるのではなく、Worker Aによる不正な書き込みをDB側で拒否する設計にしています。

この仕組みを **Fencing（フェンシング）** と呼びます。

## **1. そもそもLeaseは何をロックしているのか**

まず重要なのは、Leaseを取得している間、PostgreSQLの行が5分間ロックされ続けているわけではないということです。

BankOSのLeaseは、`plaid_items`テーブルに保存されたデータによって実現している論理的なロックです。

```
sync_lock_token       uuid
sync_lock_expires_at  timestamptz
```

Worker AがLeaseを取得すると、DBに以下のような値が保存されます。

PostgreSQL — plaid_items

|Column|Value|
|---|---|
|id|item_001|
|sync_lock_token|token_A|
|sync_lock_expires_at|10:05|
|transactions_cursor|cursor_X|

Node.js — Worker Aのメモリ

```
lease = {
  acquired: true,
  token: "token_A",
  cursor: "cursor_X"
}
```

ここで重要なのは、**Lease TokenとCursorがDBだけでなく、Worker Aのメモリにも保存されている**ことです。

この情報を後で書き込み権限の検証に使います。

## **2. どのように古いWorkerを識別するのか**

実際の処理を時系列で追ってみましょう。

Stale Worker Simulation

1 / 5

## **10:00** **—** **Worker AがLeaseを取得**

**Worker A**

Plaid API呼び出し中

メモリ上の値

token_A

cursor_X

**Worker B**

未起動

メモリ上の値

—

—

**PostgreSQL**

sync_lock_token

token_A

sync_lock_expires_at

10:05

transactions_cursor

cursor_X

last_sync_status

previous status

Worker Aは取得時のTokenとCursorをメモリに保持します。

前へ

次へ

つまり、Worker A自身が古いWorkerであることを認識する必要はありません。

**DBが保持している現在のTokenと、Workerが取得時に受け取ったTokenを比較すれば、書き込み権限を判定できます。**

## **3. 実際のコードではどう実現しているのか**

今回の実装は大きく3つの処理で構成されています。

### **① Workerが取得時のLease情報を保持する**

`syncPlaidItem.ts`

```javascript
const lease = await aquireSyncLease({
  // ...
});
```

Lease取得に成功すると、以下のような値が返ります。

```
{
  acquired: true,
  token: "token_A",
  cursor: "cursor_X"
}
```

この値は同期処理を実行しているWorkerのメモリに保持されます。

その後、DB上のTokenやCursorが変更されても、この変数の値は自動的には変わりません。

### **② 同期に失敗したら、取得時の情報をDBに送る**

`syncPlaidItem.ts`

```javascript
await recordSyncFailure({
  supabase,
  userId,
  plaidItemUuid,
  leaseToken: lease.token,
  expectedCursor: lease.cursor,
  errorCode,
  requiresUpdate,
});
```

`recordSyncFailure()`の内部では、Supabase RPCを呼び出します。

```javascript
await supabase.rpc("record_plaid_sync_failure", {
  p_user_id: userId,
  p_item_id: plaidItemUuid,
  p_lease_token: leaseToken,
  p_expected_cursor: expectedCursor,
  p_error_code: errorCode,
  p_requires_update: requiresUpdate,
});
```

つまり、Worker AはDBに対して次のような要求をしています。

「私はtoken_Aを持っています。同期開始時のCursorはcursor_Xでした。現在も私に書き込み権限があるなら、失敗を記録してください。」

### **③ PostgreSQL側で書き込み権限を検証する**

ここが今回の実装の最も重要な部分です。

`20261125180944_fence_plaid_sync_failure.sql`

まず、DBの現在の値を取得します。

```
SELECT
  i.transactions_cursor,
  i.sync_lock_token,
  i.sync_lock_expires_at,
  i.status
INTO
  v_cursor,
  v_token,
  v_expiry,
  v_item_status
FROM public.plaid_items AS i
WHERE i.id = p_item_id
  AND i.user_id = p_user_id
FOR UPDATE;
```

変数の意味を整理すると、以下のようになります。

|変数|値の出どころ|
|---|---|
|`p_lease_token`|Workerが送ってきたToken|
|`v_token`|DBに現在保存されているToken|
|`p_expected_cursor`|Workerが同期開始時に取得したCursor|
|`v_cursor`|DBに現在保存されているCursor|
|`v_expiry`|DBに現在保存されている有効期限|

そして、それらを比較します。

```
IF v_token IS DISTINCT FROM p_lease_token
   OR v_expiry IS NULL
   OR v_expiry <= clock_timestamp()
THEN
  RETURN false;
END IF;
```

さらにCursorを比較します。

```
IF v_cursor IS DISTINCT FROM p_expected_cursor THEN
  RETURN false;
END IF;
```

revoked状態も拒否します。

```
IF v_item_status = 'revoked' THEN
  RETURN false;
END IF;
```

すべての検証を通過した場合にのみ、実際のUPDATEが実行されます。

```
UPDATE public.plaid_items AS i
SET
  last_sync_status = 'failed',
  last_sync_error = p_error_code,
  updated_at = clock_timestamp(),
  status = CASE
    WHEN p_requires_update THEN 'error'
    ELSE i.status
  END
WHERE i.id = p_item_id
  AND i.user_id = p_user_id
  AND i.sync_lock_token = p_lease_token;

RETURN FOUND;
```

これがFencingの具体的な実装です。

## **4. なぜToken、有効期限、Cursorのすべてを確認するのか**

それぞれが異なる問題を解決しているためです。

### **Fencingを実際に試す**

DBの状態を変更して、Worker Aの書き込みが許可される条件を確認できます。

**Worker Aから送信された値（固定）**

Lease Token: token_A

Expected Cursor: cursor_X

**現在のDBの状態**

sync_lock_token

token_A

token_B

NULL

Lease Expiration

有効期限内

期限切れ

transactions_cursor

cursor_X

cursor_Y

Itemはrevoked状態

Lease Tokenの一致

PASS

Leaseが有効期限内

PASS

Expected Cursorの一致

PASS

Itemがrevokedではない

PASS

## **UPDATEを許可**

RPC returns true

初期状態に戻す対象Itemが存在し、User IDが一致していることを前提としたシミュレーションです。

|検証対象|防止する問題|
|---|---|
|Token|別のWorkerがLeaseを取得している|
|Expiration|他のWorkerがいなくても、自分のLeaseが既に失効している|
|Cursor|同期開始時からデータの同期位置が変化している|
|Status|接続解除されたItemを復活させてしまう|
|User ID|別ユーザーのItemを書き換えてしまう|

例えば、Worker AのLeaseが切れたものの、Worker Bがまだ起動していない場合を考えます。

この場合、DBにはまだ`token_A`が残っています。

Tokenだけを比較すれば一致してしまうため、有効期限も検証する必要があります。

## **5. なぜSELECT FOR UPDATEが必要なのか**

ここも非常に重要です。

Tokenと有効期限を検証するだけでは、検証と更新の間に別のWorkerが割り込む可能性があります。

**行ロックなし**

競合が発生する可能性

A: SELECT

検証成功

B: Lease取得・更新

A: UPDATE

検証時の前提が変化

**SELECT FOR UPDATEあり**

検証と更新を保護

Transaction A

A: SELECT FOR UPDATE

行ロック取得・検証

B: 更新を試みるが待機

A: UPDATE

COMMIT・ロック解放

B: 処理を再開

このように、`SELECT FOR UPDATE`で対象行のロックを取得し、そのロックを保持したまま検証と更新を同一トランザクション内で実行します。

別のトランザクションは、その行に対する競合する更新を行う場合、ロックの解放を待つ必要があります。

これは **TOCTOU（Time-of-check to time-of-use）** と呼ばれる、検証時点と利用時点の間に状態が変化する問題を防ぐための設計です。

厳密には、今回のUPDATEにもToken一致条件があるため、一部の競合はその条件でも防げます。しかし、Token、Cursor、有効期限、Statusという複数の条件を一貫した状態で検証するために行ロックを利用しています。

### **なぜclock_timestamp()を使うのか**

仮に次の状況が発生したとします。

```
10:04:58  Worker AがRPCを呼び出す
10:04:58  別のTransactionが行ロックを保持中
          Worker Aはロック取得を待つ

10:05:00  Lease失効

10:05:03  行ロックが解放される
10:05:03  Worker Aが行ロックを取得
10:05:03  Lease有効期限を検証
```

PostgreSQLの`now()`はトランザクション開始時刻を返します。一方、`clock_timestamp()`は呼び出された時点の実際の時刻を返します。

そのため、ロック取得を待っている間にLeaseが失効した場合でも、正しく更新を拒否できます。

## **6. なぜFailure Recordingの場所まで変更したのか**

Fencingを実装するだけでは不十分だったためです。

以前はRoute Handlerが失敗を記録する責務を持っていました。

変更前

Route Handler

syncPlaidItem()

同期失敗

finally: Lease解放

Routeのcatch

Failure Update

Leaseを解放した後にDBを更新していた。

変更後

Route Handler

syncPlaidItem()

同期失敗

Fenced Failure Update

finally: Lease解放

Routeのcatch・HTTP応答

Leaseを解放する前に書き込み権限を検証する。

Leaseを解放した後では、正常なWorkerであってもTokenが一致しなくなるため、Fencingによって失敗記録が拒否されます。

そこで、Failure Recordingの責務をRoute Handlerから`syncPlaidItem()`に移動しました。

これによって、同期Workerが自分のLeaseを保持している間に失敗記録を試み、その後Leaseを解放する構造になります。

## **7. ドキュメントに記載するなら**

あなたが書いたWHATの説明は合っています。ただし、今回のP32-STALEでは特に、古いWorkerによる**同期ステータスやエラー情報の上書き**を防止しています。TransactionとCursorについては既存のAtomic Sync RPCで既に保護されています。

HOWまで含めると、以下のように説明できます。

### Stale Worker Protection（Fencing）

**期限切れになった古いWorkerが、新しいWorkerによる正常な同期結果を上書きしてしまう問題を解決する。**

例えば、Worker Aが先にLeaseを取得したものの、処理に時間がかかりLeaseの有効期限が切れたとする。その後、Worker BがLeaseを取得して同期を完了しても、Worker Aの処理自体は停止していないため、遅れてWorker Bの同期結果を上書きしてしまう可能性がある。

#### How — どのように解決するか

Lease取得時に一意のLease Tokenを生成し、DBに保存すると同時に、Worker側でもそのTokenと同期開始時のCursorを保持する。

Workerが同期の失敗をDBに記録する際には、取得時のLease TokenとCursorをPostgreSQLのRPCに渡す。

RPCでは、SELECT FOR UPDATEによって対象行のロックを取得し、Workerから渡された値と現在のDBの状態を比較する。

具体的には以下を検証する。

- Lease Tokenが一致しているか
    
- Leaseの有効期限が切れていないか
    
- 同期開始時のCursorと現在のCursorが一致しているか
    
- Itemが接続解除されていないか
    

すべての条件を満たした場合にのみ、失敗状態をDBに記録する。

これにより、古いWorkerの処理が実行され続けていたとしても、書き込み時点で権限を失っていればPostgreSQL側で更新が拒否される。

また、SELECT FOR UPDATEによって検証から更新までの間に別のWorkerが対象行を変更することを防止する。

従来はRoute HandlerがLease解放後に失敗を記録していたが、Failure Recordingの責務を同期Workerに移動し、Leaseを解放する前にFencing付きの更新を実行する構造に変更する。

この仕組みをFencingと呼ぶ。

なお、今回の変更対象は同期失敗状態の記録処理である。TransactionとCursorの更新は既存のAtomic Sync RPCで保護されており、Account Persistenceの保護は別途対応する。

## **8. 自分の言葉で説明できるか確認する**

以下の5問にコードを見ずに答えられるようになると、今回の仕組みを本質的に理解できていると言えます。

Q1. なぜLeaseの有効期限が切れてもWorker Aは停止しないのか？

Q2. なぜWorker側でもLease Tokenを保持する必要があるのか？

Q3. Tokenだけでなく有効期限も確認するのはなぜか？

Q4. なぜSELECT FOR UPDATEを使うのか？

Q5. なぜFailure Recordingをfinallyより前に実行する必要があるのか？

今回の設計で最も覚えておいてほしいのは、以下の原則です。

**Lease Acquisitionは処理を開始する権限を取得する仕組みであり、Fencingは書き込み時点でもその権限が有効であることを保証する仕組みです。**

この2つは別の役割を持っています。分散システムやバックグラウンドジョブ、複数Workerによる並行処理を設計する際にも、この考え方は応用できます。
