# **P32-ACCOUNTS — 自分で実装する場合の手順**


## **1. まず完成形を理解する**

今回の目的は大きく3つあります。

|問題|解決方法|
|---|---|
|古いWorkerが口座情報を上書きする|Fencing|
|Accounts RefreshがLeaseを無視して書き込む|Lease取得後に処理する構造へ変更|
|Accountsの更新が途中で失敗する|Database TransactionによるAtomicity|

実装する順番は次のとおりです。

1. **Database Schemaの確認**
    
    テーブル構造、型、制約、外部キーを調べる。
    
2. **PostgreSQL RPCの作成**
    
    FencingとAtomicityを保証する書き込み処理を作る。
    
3. **TypeScriptのPersistence Layer変更**
    
    直接UPDATEする処理をRPC呼び出しに置き換える。
    
4. **Workerの変更**
    
    取得時のLease情報をPersistence Layerへ渡す。
    
5. **Route Handlerの変更**
    
    Leaseを迂回する処理経路をなくす。
    
6. **初回銀行接続経路の変更**
    
    exchangeの処理も保護する。
    
7. **テスト**
    
    正常系・異常系・並行処理・Rollbackを確認する。
    

現在Codexが同じブランチで作業しているので、以下は学習用として読んでください。同時にファイルを編集すると変更が競合する可能性があります。

## **2. 変更前と変更後の全体像**

**Before**

書き込み経路によってLeaseが異なり、DB操作も分離されている。

**After（設計案）**

すべてのPlaid口座スナップショット更新を保護し、DB内で一体として実行する。

この完成形を頭に入れてから、個別のコードを書いていきます。

## **3. Step 1 — Database Schemaを調べる**

自分で開発するとき、いきなりMigrationを書くのではなく、まず変更対象のデータ構造を調べます。

ローカルSupabaseのSQL Editorで以下を実行します。

```sql
SELECT
  column_name,
  data_type,
  udt_name,
  is_nullable,
  column_default
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name = 'accounts'
ORDER BY ordinal_position;
```

次に、Constraintsを調べます。

```sql
SELECT
  conname,
  pg_get_constraintdef(oid)
FROM pg_constraint
WHERE conrelid = 'public.accounts'::regclass;
```

Indexも確認します。

```sql
SELECT indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'public'
  AND tablename = 'accounts';
```

### **なぜ最初にこれをするのか？**

例えば、既存のTypeScriptでは以下の指定があります。

```typescript
.upsert(accountsToUpsert, {
  onConflict: "plaid_item_id,plaid_account_id",
});
```

これはPostgreSQLにおける次のSQLに相当します。

```sql
INSERT INTO accounts (...)
VALUES (...)
ON CONFLICT (plaid_item_id, plaid_account_id)
DO UPDATE SET ...;
```

しかし、このSQLが動作するためには、対応する一意制約や一意インデックスが必要です。

また、カラムが `text` なのか `enum` なのか、金額が `numeric` なのか、NULLを許可しているのかによってSQLの書き方が変わります。

**実際のDatabase Schemaを根拠にコードを書くことが重要です。**

## **4. Step 2 — PostgreSQL RPCを自分で作る**

今回の中心となる実装です。

```
npx supabase migration new fence_plaid_accounts
```

Supabase CLIがタイムスタンプ付きのMigrationファイルを作成します。

Supabase Docs

### **① Functionのインターフェースを設計する**

まず、SQLを書く前に、Node.jsからPostgreSQLへ何を渡す必要があるかを考えます。

|Parameter|型|目的|
|---|---|---|
|`p_user_id`|uuid|所有者|
|`p_item_id`|uuid|対象の銀行接続|
|`p_lease_token`|uuid|Workerの所有権|
|`p_expected_cursor`|text|同期開始時点のCursor|
|`p_accounts`|jsonb|Plaidから取得した口座情報|
|`p_snapshot_time`|timestamptz|スナップショット取得時刻|

Functionの外枠は以下のようになります。

```
CREATE FUNCTION public.commit_plaid_accounts(
  p_user_id uuid,
  p_item_id uuid,
  p_lease_token uuid,
  p_expected_cursor text,
  p_accounts jsonb,
  p_snapshot_time timestamptz
)
RETURNS boolean
LANGUAGE plpgsql
VOLATILE
SECURITY INVOKER
SET search_path = ''
AS $$
DECLARE
  v_token uuid;
  v_expiry timestamptz;
  v_cursor text;
  v_status text;
BEGIN

  -- 1. Validate arguments

  -- 2. Acquire row lock

  -- 3. Validate fencing conditions

  -- 4. Validate account payload

  -- 5. Upsert accounts

  -- 6. Deactivate missing accounts

  RETURN true;
END;
$$;
```

最初からすべてを書く必要はありません。このように処理の骨格を作ってから、一つずつ埋めていくと実装しやすくなります。

以下のSQLは手動実装する場合の設計例です。実際のSchemaに合わせた型、制約、全カラムの確認は必要です。

### **② Row Lockを取得する**

ここはP32-STALEとほぼ同じです。

```sql
SELECT
  sync_lock_token,
  sync_lock_expires_at,
  transactions_cursor,
  status
INTO
  v_token,
  v_expiry,
  v_cursor,
  v_status
FROM public.plaid_items
WHERE id = p_item_id
  AND user_id = p_user_id
FOR UPDATE;

IF NOT FOUND THEN
  RETURN false;
END IF;
```

今回、重要なのはロックするテーブルです。

**Accountsを更新するにもかかわらず、**`plaid_items` **をロックしています。**

なぜでしょうか。

一つのPlaid Itemには複数のAccountsが存在します。

しかし、Lease情報を管理しているのは `plaid_items` です。

そのため親となるItemの行をロックし、そのItemに対するAccounts更新処理を直列化します。

厳密には、親行をロックしただけで子テーブルへのすべての書き込みが禁止されるわけではありません。**すべての競合する書き込み経路が同じ親行をロックするというルールに従うことで成立する設計**です。

### **③ Fencingを実装する**

```sql
IF v_token IS DISTINCT FROM p_lease_token
   OR v_expiry IS NULL
   OR v_expiry <= clock_timestamp()
   OR v_cursor IS DISTINCT FROM p_expected_cursor
   OR v_status = 'revoked'
THEN
  RETURN false;
END IF;
```

この条件を通過した場合のみ、後続のAccounts更新処理へ進みます。

この部分については前回と同じなので、自分でも書けるようになってほしいところです。

## **5. Step 3 — JSONからAccountsを保存する**

ここが今回の新しい学習ポイントです。

### **なぜjsonbを使うのか？**

Plaid APIから以下のような複数の口座情報を取得したとします。

```typescript
[
  {
    "plaid_account_id": "account_A",
    "name": "Checking",
    "current_balance": 1500
  },
  {
    "plaid_account_id": "account_B",
    "name": "Savings",
    "current_balance": 5000
  }
]
```

Node.jsではJavaScriptの配列として保持しています。

PostgreSQL側では、その配列を `jsonb` として受け取り、SQLで扱える行に変換する必要があります。

そのために使えるのが `jsonb_to_recordset()` です。

```
SELECT *
FROM jsonb_to_recordset(
  '[
    {
      "plaid_account_id": "account_A",
      "name": "Checking",
      "current_balance": 1500
    },
    {
      "plaid_account_id": "account_B",
      "name": "Savings",
      "current_balance": 5000
    }
  ]'::jsonb
) AS a(
  plaid_account_id text,
  name text,
  current_balance numeric
);
```

実行結果：

|plaid_account_id|name|current_balance|
|---|---|---|
|account_A|Checking|1500|
|account_B|Savings|5000|

JavaScript / JSON

[ { id: A, balance: 1500 }, { id: B, balance: 5000 }]

HTTP / Supabase RPC

PostgreSQL jsonb

jsonb_to_recordset()

|   |   |
|---|---|
|id|balance|
|A|1500|
|B|5000|

INSERT / ON CONFLICT

public.accounts

つまり、JavaScriptの配列をSQLのテーブル形式に変換し、一括でINSERTやUPDATEができるようにしています。

### **UPSERTを実装する**

主要カラムだけを使った学習用の例です。

```
INSERT INTO public.accounts AS target (
  user_id,
  plaid_item_id,
  plaid_account_id,
  name,
  current_balance,
  balance_as_of,
  is_active
)
SELECT
  p_user_id,
  p_item_id,
  a.plaid_account_id,
  a.name,
  a.current_balance,
  p_snapshot_time,
  true
FROM jsonb_to_recordset(p_accounts) AS a(
  plaid_account_id text,
  name text,
  current_balance numeric
)
ON CONFLICT (plaid_item_id, plaid_account_id)
DO UPDATE SET
  name = EXCLUDED.name,
  current_balance = EXCLUDED.current_balance,
  balance_as_of = EXCLUDED.balance_as_of,
  is_active = true
WHERE target.user_id = p_user_id;
```

### **EXCLUDEDとは何か？**

例えば、DBにすでに以下のデータがあるとします。

|plaid_account_id|current_balance|
|---|---|
|account_A|1000|

今回INSERTしようとしているデータは以下です。

|plaid_account_id|current_balance|
|---|---|
|account_A|1500|

PostgreSQLが一意制約の競合を検出すると、`DO UPDATE` に進みます。

このとき、

```
EXCLUDED.current_balance
```

は、INSERTしようとした新しいデータの `1500` を指します。

```
current_balance = EXCLUDED.current_balance
```

によって既存の1000が1500に更新されます。

既存行をDELETEして作り直すわけではないため、既存のAccount UUIDやTransactionsとの関連も維持できます。

実際の実装では、既存のPersistence関数が扱っていた `official_name`、`mask`、`type`、`subtype`、`currency`、`available_balance` なども漏れなく移行します。また、所有者不一致でUPSERTがスキップされた場合は、更新件数を確認して例外を発生させる設計にします。

## **6. Step 4 — Missing Accountsを無効化する**

現在のTypeScriptでは以下の処理を行っています。

```
const currentPlaidAccountIds = new Set(
  accounts.map((account) => account.account_id),
);

const missingAccounts = existingAccounts.filter(
  (account) =>
    account.plaid_account_id !== null &&
    !currentPlaidAccountIds.has(account.plaid_account_id),
);
```

これは既存の口座と、今回Plaidから返された口座の集合を比較しています。

この処理をPostgreSQL内へ移動します。

```
UPDATE public.accounts AS a
SET is_active = false
WHERE a.user_id = p_user_id
  AND a.plaid_item_id = p_item_id
  AND a.plaid_account_id IS NOT NULL
  AND NOT EXISTS (
    SELECT 1
    FROM jsonb_to_recordset(p_accounts) AS incoming(
      plaid_account_id text
    )
    WHERE incoming.plaid_account_id = a.plaid_account_id
  );
```

### **実際に何が起きるのか**

### **Accounts Snapshot Simulator**

Plaidから返された口座を選択してください。

A — Checking

B — Savings

C — Credit Card

D — New Savings

|   |   |   |   |
|---|---|---|---|
|Account|Before|Operation|After|
|A|Active|UPDATE|Active|
|B|Active|UPDATE|Active|
|C|Active|Deactivate|Inactive|
|D|なし|INSERT|Active|

リセット

Plaidの `/accounts/get` は有効な口座を返し、閉鎖された口座などは返されなくなります。口座ID自体が変化する場合もあります。

Plaid Docs+1

ただし、部分的な取得結果を完全なスナップショットとして扱ってはいけません。

今回なら、空配列を無条件に受け入れて全口座を無効化するよりも、一旦拒否する保守的な仕様を採用できます。これは設計上の選択であり、Plaidが空配列を絶対に返さないという意味ではありません。

### **なぜAtomicになるのか？**

**一つのRPCリクエスト内のTransaction**

SELECT FOR UPDATE

Fencing Validation

UPSERT Accounts

Deactivate Missing Accounts

COMMIT

すべて成功

ROLLBACK

途中で未処理の例外

Function内で実行されるSQLは、呼び出し元の同一Transactionに属します。

例えばUPSERTが成功した後にMissing Accountsの無効化処理で例外が発生し、その例外が捕捉されずに伝播した場合、先ほどのUPSERTもRollbackされます。

これが現在の3回のHTTPリクエストと大きく異なる部分です。

## **7. Step 5 — RPCの権限を設定する**

前回と同じです。

```sql
REVOKE ALL ON FUNCTION public.commit_plaid_accounts(
  uuid, uuid, uuid, text, jsonb, timestamptz
) FROM PUBLIC, anon, authenticated;

GRANT EXECUTE ON FUNCTION public.commit_plaid_accounts(
  uuid, uuid, uuid, text, jsonb, timestamptz
) TO service_role;
```

このRPCは金融データを更新する信頼されたバックエンド処理です。

Browserから直接実行できるようにする必要はありません。

## **8. Step 6 — TypeScriptを変更する**

ここまででPostgreSQL側の処理が完成したので、次にNode.js側を変更します。

### `persitstPlaidAccounts.ts`

現在の関数を振り返ると、SELECT、UPSERT、Missing Accountsの計算、UPDATEを担当しています。

今回これらをPostgreSQLに移したので、TypeScript側の責務は大きく減ります。

**Before**

- SELECT
    
- Data Mapping
    
- UPSERT
    
- Missing Account Detection
    
- UPDATE
    
- Error Handling
    

**After**

- Data Mapping
    
- RPC Call
    
- Result Validation
    
- Error Handling
    

関数の実装イメージは以下です。

```
interface PersistPlaidAccountsArgs {
  supabase: SupabaseClient;
  userId: string;
  plaidItemUuid: string;
  accounts: AccountBase[];
  snapshotTime: string;

  // New
  leaseToken: string;
  expectedCursor: string | null;
}
```

既存の引数にLease情報を追加します。

そして、既存の `accounts.map()` を利用してPlaidのデータ構造からRPC用のデータ構造に変換します。

```
const accountsToUpsert = accounts.map((account) => ({
  plaid_account_id: account.account_id,
  name: account.name,
  official_name: account.official_name,
  mask: account.mask,
  type: account.type,
  subtype: account.subtype,
  currency:
    account.balances.iso_currency_code ??
    account.balances.unofficial_currency_code,
  current_balance: account.balances.current,
  available_balance: account.balances.available,
}));
```

最後にRPCを呼び出します。

```
const { data, error } = await supabase
  .rpc("commit_plaid_accounts", {
    p_user_id: userId,
    p_item_id: plaidItemUuid,
    p_lease_token: leaseToken,
    p_expected_cursor: expectedCursor,
    p_accounts: accountsToUpsert,
    p_snapshot_time: snapshotTime,
  })
  .retry(false);

if (error) {
  throw new Error(
    "Failed to confirm account persistence",
    { cause: error },
  );
}

if (typeof data !== "boolean") {
  throw new Error("Invalid account RPC response");
}

return data;
```

これはRPC呼び出しの基本構造を示す例です。本実装では前回のP32-STALEと同様、確定した拒否、通信障害による結果不明、正常なbooleanレスポンスを区別する必要があります。

### **なぜuser_idをJSONから削除したのか？**

以前のTypeScriptでは、各Accountに `user_id` と `plaid_item_id` を含めていました。

しかし、今回のSQLでは次のように値を設定しています。

```
SELECT
  p_user_id,
  p_item_id,
  a.plaid_account_id,
  ...
```

つまり、Accountの所属先はRPCの検証済み引数から決定しています。

JSON内部の任意の値によって、別のUserやItemへ書き込まれる可能性を減らせます。

## **9. Step 7 — Sync Workerを変更する**

対象：

```
src/features/plaid/server/syncPlaidItem.ts
```

現在は以下のようになっています。

```
await persistPlaidAccounts({
  supabase,
  userId,
  plaidItemUuid,
  accounts,
  snapshotTime,
});
```

ここにLease情報を追加します。

```
const applied = await persistPlaidAccounts({
  supabase,
  userId,
  plaidItemUuid,
  accounts,
  snapshotTime,

  // New
  leaseToken: lease.token,
  expectedCursor: lease.cursor,
});
```

そして、Fencingによって拒否された場合には処理を中断します。

```
if (!applied) {
  throw new AccountFenceRejectedError();
}
```

例えば専用のError Classを作成します。

```
export class AccountFenceRejectedError extends Error {
  constructor() {
    super("Account persistence was rejected");
    this.name = "AccountFenceRejectedError";
  }
}
```

Workerのcatchでこれを適切に分類し、既存の `SYNC_SUPERSEDED` 相当の応答へつなげます。

### **なぜfalseを確認する必要があるのか？**

次のコードは誤りです。

```
await persistPlaidAccounts(...);

// RPCがfalseでもここに到達する
await persistSyncResult(...);
```

`false` はJavaScriptにおけるExceptionではありません。

Promiseは正常にresolveされるため、明示的に戻り値を確認しなければ後続の処理が実行されます。

前回の `recordSyncFailure()` と同じ考え方です。

## **10. Step 8 — Refresh Routeを変更する**

個人的には、今回の実装で最も設計判断が必要な部分だと思います。

SQLは前回の応用ですが、ここでは複数の処理経路の責務を整理する必要があります。

### **現在**

```
const response = await plaidClient.accountsGet(request);

await persistPlaidAccounts({
  // Leaseなし
});

await syncPlaidItem({
  ...args,
  refreshAccount: false,
});
```

### **変更案**

Route側のAccounts取得・保存を削除し、Workerに任せます。

```
const result = await syncPlaidItem({
  supabase: serverSupabase,
  userId: user.id,
  plaidClient,
  plaidItemUuid: plaidItem.id,
  accessToken: accessToken.access_token,

  refreshAccount: true,
});
```

Accounts Refreshでの推奨フロー例。Leaseを取得した状態で両方の更新を実行する。

ここで注意点が2つあります。

**1. Busyの場合のHTTPレスポンス**

以前はAccountsを保存した後にLeaseを取得していたので、busyでも以下の応答を返していました。

```
{
  success: true,
  accountRefreshSucceeded: true,
  transactionSyncStatus: "busy"
}
```

今回の設計ではLeaseを取得できなければAccountsも更新していません。

したがって、例えば以下のように変更する必要があります。

```
return NextResponse.json(
  {
    success: false,
    accountRefreshSucceeded: false,
    transactionSyncStatus: "busy",
  },
  { status: 409 },
);
```

**2. Partial Success**

AccountsのCommitが成功してからTransactionsの同期が失敗した場合、Accountsは正常に更新されています。

この状態も正しくRouteへ伝える必要があります。

そのため、Workerの戻り値やError Classに `accountRefreshSucceeded` などの状態を追加する設計が考えられます。

Accountsを先に取得するか、Transactionsを先に取得するかについても、既存のRefresh操作の意味や新しい口座に関連する取引の処理を考慮して決めます。

## **11. Step 9 — Exchange Routeを確認する**

対象：

```
src/app/api/plaid/exchange/route.ts
```

ここはPlaid Linkを通して銀行口座を接続する経路です。

考えられる処理は以下です。

```
Public Token Exchange
        ↓
Plaid Item / Access Token取得
        ↓
plaid_itemsの登録・特定
        ↓
Lease取得
        ↓
Accounts取得
        ↓
Fenced Accounts Commit
        ↓
Lease解放
```

重要なのは、**Accountsの取得もLease取得後に行うこと**です。

古いスナップショットを取得してから新しいLeaseを獲得し、その古いデータを書き込んでしまうと、Tokenが有効でもデータが古いという問題が残るからです。

また、すでにLeaseを保持している状態で、内部で再び `syncPlaidItem()` を呼び出すと、自分が取得したLeaseによって自分自身がbusyになる可能性があります。

Exchangeの全コードは今回まだ確認できていないため、初回登録と既存Itemの再接続をどのように処理するかは、実装を確認して決める必要があります。

## **12. Step 10 — 自分でテストを設計する**

テストを書くときは、実装したコードの各行をテストしようとするのではなく、**保証したい性質から逆算する**ようにします。

|保証したいこと|テスト方法|
|---|---|
|有効なWorkerは保存できる|正しいTokenでRPCを実行|
|古いWorkerは保存できない|異なるTokenでRPCを実行|
|期限切れWorkerは保存できない|Expiryを過去に設定|
|別ユーザーを更新できない|User IDを変更|
|一部だけ保存されない|後続処理に意図的な制約違反を発生させる|
|Missing Accountsが無効化される|既存口座をSnapshotから除外|
|古い残高に戻らない|独立したDB接続でA・Bの競合を再現|
|RefreshがLeaseを迂回しない|busy時にAccounts保存関数が呼ばれないことを確認|

### **最も重要な競合テスト**

この状態を実PostgreSQLの独立した接続で再現できれば、Fencingの中心的な保証を検証できる。

ローカルMigrationを適用する際は、CLIのヘルプでオプションを確認した上で、明示的にローカルを指定します。

```
npx supabase migration up --help
```

ローカル指定がサポートされていることを確認してから、

```
npx supabase migration up --local
```

その後にテストします。

```
npm test
npx tsc --noEmit
npm run lint
npm run build
git diff --check
```

今回はCodexが作業中なので、これらを今実行する必要はありません。

## **13. 今回学ぶべき技術**

|技術|今回の用途|
|---|---|
|Fencing|正当なWorkerだけに更新を許可|
|Row Lock|所有権検証と書き込みの間の競合防止|
|Atomicity|口座更新の全成功・全失敗|
|JSONB|Node.jsからPostgreSQLへの構造化データ伝達|
|Recordset|JSON配列からSQLの行への変換|
|UPSERT|INSERTとUPDATEの統合|
|`NOT EXISTS`|消失した口座の検出|
|Parent Row Locking|Item単位での書き込み制御|
|Responsibility Separation|Route・Worker・DBの責務分離|

特に、JSONB、UPSERT、`NOT EXISTS`、親行を利用した排他制御は、今後別のバックエンドシステムを開発するときにも非常に役立ちます。

## **14. 理解度チェック — Explain-back**

Codexの実装を確認する前に、以下の問題を自分で考えてみてください。

**Q1. なぜaccountsテーブルを更新するのに、plaid_itemsテーブルをSELECT FOR UPDATEするのでしょうか？**

解答を見る

**Q2. Leaseを取得しているのに、なぜAccounts PersistenceにもFencingが必要なのでしょうか？**

解答を見る

**Q3. UPSERTが成功してからMissing Accountsの無効化が失敗した場合、変更前と変更後では何が違いますか？**

解答を見る

**Q4. なぜAccountsを取得してからLeaseを獲得するのでは駄目なのでしょうか？**

解答を見る

**Q5. AccountsのCommitが成功してTransactionsのCommitが失敗したら、AccountsもRollbackされますか？**

解答を見る

今回、自力で実装する際の最も重要な思考は、次の3つの質問から始めることです。

**誰が書き込みを許可するのか？ どの時点で許可を確認するのか？ どの範囲の変更を一体として確定するのか？**

これを考えることで、Lease、Fencing、Row Lock、Transactionという個別の技術が、一つのシステム設計としてつながってきます。


```sql
CREATE FUNCTION public.commit_plaid_accounts(

p_user_id uuid,

p_item_id uuid,

p_lease_token uuid,

p_expected_cursor text,

p_accounts jsonb,

p_snapshot_time timestamptz

)

RETURNS boolean

LANGUAGE plpgsql

VOLATILE

SECURITY INVOKER

SET search_path = ''

AS $$

DECLARE

v_cursor text;

v_token uuid;

v_expiry timestamptz;

v_item_status text;

v_upserted_count bigint;

BEGIN

  

-- 1. Validate arguments

IF p_user_id IS NULL

OR p_item_id IS NULL

OR p_lease_token IS NULL

OR p_snapshot_time IS NULL

THEN

RAISE EXCEPTION 'Invalid account persistence arguments';

END IF;

  

-- 2. Validate account payload

IF jsonb_typeof(p_accounts) IS DISTINCT FROM 'array' THEN

RAISE EXCEPTION 'Accounts payload must be an array';

END IF;

  

IF jsonb_array_length(p_accounts) = 0 THEN

RAISE EXCEPTION 'Accounts snapshot must not be empty';

END IF;

  

IF EXISTS (

SELECT 1

FROM jsonb_array_elements(p_accounts) AS a(value)

WHERE jsonb_typeof(a.value)

IS DISTINCT FROM 'object'

OR jsonb_typeof(a.value -> 'plaid_account_id')

IS DISTINCT FROM 'string'

OR NULLIF(btrim(a.value ->> 'plaid_account_id'), '') IS NULL

OR jsonb_typeof(a.value -> 'name')

IS DISTINCT FROM 'string'

OR NULLIF(btrim(a.value ->> 'name'), '') IS NULL

OR jsonb_typeof(a.value -> 'type')

IS DISTINCT FROM 'string'

OR NULLIF(btrim(a.value ->> 'type'), '') IS NULL

OR jsonb_typeof(a.value -> 'currency')

IS DISTINCT FROM 'string'

OR NULLIF(btrim(a.value ->> 'currency'), '') IS NULL

) THEN

RAISE EXCEPTION 'Invalid account payload';

END IF;

  

IF EXISTS (

SELECT 1

FROM jsonb_array_elements(p_accounts) AS a(value)

GROUP BY a.value ->> 'plaid_account_id'

HAVING COUNT(*) > 1

) THEN

RAISE EXCEPTION 'Duplicate Plaid account IDs';

END IF;

  

-- 3. Acquire row lock and validate lease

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

  

IF NOT FOUND THEN

RETURN false;

END IF;

  

IF v_token IS DISTINCT FROM p_lease_token

OR v_expiry IS NULL

OR v_expiry <= clock_timestamp()

OR v_cursor IS DISTINCT FROM p_expected_cursor

OR v_item_status = 'revoked'

THEN

RETURN false;

END IF;

  

-- 4. Upsert accounts

INSERT INTO public.accounts AS target (

user_id,

plaid_item_id,

plaid_account_id,

name,

official_name,

mask,

type,

subtype,

currency,

current_balance,

available_balance,

balance_as_of,

is_active

)

SELECT

p_user_id,

p_item_id,

a.plaid_account_id,

a.name,

a.official_name,

a.mask,

a.type,

a.subtype,

a.currency,

a.current_balance,

a.available_balance,

p_snapshot_time,

true

FROM jsonb_to_recordset(p_accounts) AS a(

plaid_account_id text,

name text,

official_name text,

mask text,

type text,

subtype text,

currency text,

current_balance numeric,

available_balance numeric

)

ON CONFLICT (plaid_item_id, plaid_account_id)

DO UPDATE SET

name = EXCLUDED.name,

official_name = EXCLUDED.official_name,

mask = EXCLUDED.mask,

type = EXCLUDED.type,

subtype = EXCLUDED.subtype,

currency = EXCLUDED.currency,

current_balance = EXCLUDED.current_balance,

available_balance = EXCLUDED.available_balance,

balance_as_of = EXCLUDED.balance_as_of,

is_active = true

WHERE target.user_id = p_user_id;

  

GET DIAGNOSTICS v_upserted_count = ROW_COUNT;

  

IF v_upserted_count <> jsonb_array_length(p_accounts) THEN

RAISE EXCEPTION 'Account persistence row count mismatch';

END IF;

  

-- 5. Deactivate missing accounts

UPDATE public.accounts AS a

SET is_active = false

WHERE a.user_id = p_user_id

AND a.plaid_item_id = p_item_id

AND a.plaid_account_id IS NOT NULL

AND a.is_active = true

AND NOT EXISTS (

SELECT 1

FROM jsonb_to_recordset(p_accounts) AS incoming(

plaid_account_id text

)

WHERE incoming.plaid_account_id = a.plaid_account_id

);

RETURN true;

END;

$$;

  

REVOKE ALL ON FUNCTION public.commit_plaid_accounts(

uuid, uuid, uuid, text, jsonb, timestamptz

) FROM PUBLIC, anon, authenticated;

  

GRANT EXECUTE ON FUNCTION public.commit_plaid_accounts(

uuid, uuid, uuid, text, jsonb, timestamptz

) TO service_role;
```


今回はSQLの構文を一つずつ覚えるのではなく、**Node.jsが持っているデータが、どのようにPostgreSQLへ渡され、安全に保存されるのか**という視点で説明します。

最初に全体像を理解し、その後、実際のデータを使ってコードを追いかけましょう。

# **1. そもそも何を実現したいのか**

BankOSはPlaid APIから銀行口座の情報を取得し、自分たちのPostgreSQLに保存しています。

**Plaid API**

銀行口座情報を提供する

HTTP Response / JSON

**BankOS — Node.js**

データ取得・加工・保存要求

Supabase RPC

**PostgreSQL**

データの検証・保存・整合性の保証

しかし、単純に取得したデータを保存するだけでは、以下の問題が発生します。

- 古いデータが最新データを上書きする。
    
- 複数の口座情報の更新が中途半端に終わる。
    
- Plaidから返されなくなった口座がActiveのまま残る。
    

これらを解決するために作ったのが、今回の `commit_plaid_accounts()` です。

# **2. まず、データベースの構造を理解する**

BankOSには `plaid_items` と `accounts` という2つのテーブルがあります。

`plaid_items` は銀行との接続を管理するテーブルです。

`accounts` はその接続を通じて取得できる個別の銀行口座を管理するテーブルです。

重要なのは、**Leaseは個別のAccountではなく、親となるPlaid Itemが管理している**ということです。

つまり、TD Bankとの接続に対して一つのLeaseを取得することで、その接続に所属する複数のAccountsの更新を管理します。

# **3. 変更前の仕組みには何が問題だったのか**

以前の `persistPlaidAccounts()` では、以下の3つの操作を実行していました。

```
// ① 既存のAccountsを取得
await supabase.from("accounts").select(...);

// ② Accountsを登録・更新
await supabase.from("accounts").upsert(...);

// ③ 存在しなくなったAccountsを無効化
await supabase.from("accounts").update(...);
```

一つのJavaScript関数に書かれていますが、PostgreSQLから見ると別々のリクエストです。

②の更新は既に確定しているため、③が失敗しても取り消されない。

Node.jsで `await` を使って順番に実行しても、Atomicityは保証されません。

`await` はPromiseの完了を待つJavaScriptの仕組みであって、Database Transactionを管理する仕組みではないからです。

さらに、以前の処理にはAccountsを書き込む直前のLease検証がありませんでした。

そこで今回、3つのDB操作を一つのRPCにまとめ、その中にFencingを組み込みました。

# **4. 新しい仕組みを実際のデータで追いかける**

例えば、現在のAccountsテーブルが以下の状態だとします。

|Account ID|Name|Balance|Active|
|---|---|---|---|
|A|Checking|$1,000|true|
|B|Savings|$5,000|true|
|C|Credit Card|-$500|true|

Worker AがLeaseを取得して、Plaid APIを呼び出しました。

Plaidから次のデータが返ってきたとします。

```
[
  {
    "plaid_account_id": "A",
    "name": "Checking",
    "type": "depository",
    "currency": "CAD",
    "current_balance": 1500
  },
  {
    "plaid_account_id": "B",
    "name": "Savings",
    "type": "depository",
    "currency": "CAD",
    "current_balance": 6000
  },
  {
    "plaid_account_id": "D",
    "name": "New Savings",
    "type": "depository",
    "currency": "CAD",
    "current_balance": 2000
  }
]
```

変化した内容は以下のとおりです。

|Account|変化|
|---|---|
|A|残高が変わった|
|B|残高が変わった|
|C|Plaidから返されなくなった|
|D|新しく追加された|

このデータをPostgreSQLに反映したいわけです。

## **STEP 1 — Node.jsからRPCを呼び出す**

今後TypeScript側を実装すると、概念的には以下のような呼び出しになります。

```
await supabase.rpc("commit_plaid_accounts", {
  p_user_id: userId,
  p_item_id: itemId,
  p_lease_token: lease.token,
  p_expected_cursor: lease.cursor,
  p_accounts: accounts,
  p_snapshot_time: snapshotTime,
});
```

ここでNode.jsはSQL Functionそのものを実行しているわけではありません。

Node.js

Supabase JavaScript SDK

HTTP POST /rest/v1/rpc/commit_plaid_accounts

PostgREST

Database Transaction・SQL実行

PostgreSQL  
**commit****_****plaid****_****accounts()**

Supabase SDKが引数をJSONに変換してHTTP Requestを送ります。

PostgRESTがリクエストを受け取り、PostgreSQLに接続して、該当するFunctionをTransaction内で実行します。

ここからはPostgreSQLの世界です。

## **STEP 2 — 引数とPayloadを検証する**

あなたが書いた以下の部分です。

```
IF jsonb_typeof(p_accounts) IS DISTINCT FROM 'array' THEN
  RAISE EXCEPTION 'Accounts payload must be an array';
END IF;

IF jsonb_array_length(p_accounts) = 0 THEN
  RAISE EXCEPTION 'Accounts snapshot must not be empty';
END IF;
```

これは単純に、受け取ったデータを信用する前に検証しています。

続いて、

```
FROM jsonb_array_elements(p_accounts) AS a(value)
```

この部分で、JSON配列の各要素をSQLの行として取り出します。

p_accounts（JSON配列）

[  
{"plaid_account_id": "A", ...},  
{"plaid_account_id": "B", ...},  
{"plaid_account_id": "D", ...}  
]

`jsonb_array_elements()`

|Row|a.value|
|---|---|
|1|{"plaid_account_id":"A", ...}|
|2|{"plaid_account_id":"B", ...}|
|3|{"plaid_account_id":"D", ...}|

これによって、各Accountの必須フィールドを検証したり、重複したAccount IDを検索したりできるようになります。

この段階ではまだデータベースに何も書き込んでいません。

# **5. STEP 3 — Row LockとFencing**

今回最も重要な部分です。

## **Leaseだけではなぜ不十分なのか？**

Leaseは、Workerに一定時間の処理権限を与える仕組みです。

しかし、有効期限が切れたからといって、実行中のNode.jsの処理が自動的に停止するわけではありません。

**Fencingの動作シミュレーション**

なしあり

# **10:08**

5/5

**Worker A**

取得済みの残高

# **$1,000**

`token_A`

書き込み拒否

**Worker B**

取得済みの残高

# **$1,500**

token_B

保存成功

**PostgreSQL**

plaid_items

sync_lock_token

**token_B**

expires_at

10:11

accounts.current_balance

# **$1,500**

Worker Aが遅れて古い残高$1,000を保存しようとする。

Token不一致を検出。最新の$1,500が維持される。

前へ

次へ

これを防ぐために、書き込み時点でも所有権を検証する必要があります。

あなたが書いた以下のSQLがそれを担当します。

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

このSQLは2つの仕事をしています。

1. 現在のDatabase上のLease情報を変数に格納する。
    
2. 対象となる `plaid_items` の行をロックする。
    

Worker Aが呼び出した場合、メモリ上には次の情報が存在します。

**Functionの引数**

Worker Aが渡した情報

p_lease_token

## **token_A**

**Functionのローカル変数**

現在のDBから取得した情報

v_token

## **token_B**

そして以下の条件を実行します。

```
IF v_token IS DISTINCT FROM p_lease_token
   OR v_expiry IS NULL
   OR v_expiry <= clock_timestamp()
   OR v_cursor IS DISTINCT FROM p_expected_cursor
   OR v_item_status = 'revoked'
THEN
  RETURN false;
END IF;
```

今回は `token_B` と `token_A` が一致しないので、即座に `RETURN false` が実行されます。

Functionが終了するため、それより下に書かれているUPSERTもUPDATEも実行されません。

これがFencingの正体です。

## **では、なぜFOR UPDATEも必要なのか？**

Fencingの条件を確認するだけでは、まだ問題があります。

**所有権の確認と、実際の書き込みは別の操作だからです。**

**FOR UPDATEがない場合**

Token検証は成功していたのに、古いデータが書き込まれる。

**FOR UPDATEがある場合**

所有権の検証と書き込みの間に、Lease Tokenを変更されない。

Worker BがLeaseを取得する際は、既存の `aquireSyncLease()` によって `plaid_items` に対するUPDATEが実行されます。

しかし、Worker AのRPCがその行をロックしている場合、Worker BのUPDATEはTransactionの終了まで待機します。

これによって所有権の検証から書き込みまでの間に、別のWorkerがLease Tokenを書き換えることを防いでいます。

|技術|担当する仕事|
|---|---|
|Lease|一定期間の処理権限を与える|
|Fencing|書き込もうとしているWorkerが正当な所有者か検証する|
|Row Lock|検証から書き込みまでの間に所有権が変化することを防ぐ|

3つは似ていますが、それぞれ異なる問題を解決しています。

# **6. STEP 4 — UPSERTの内部動作**

Fencingに成功したので、ようやくAccountsを書き込みます。

この部分は、一見すると長く複雑なSQLですが、3段階に分解すると理解できます。

## **① JSON配列をテーブル形式に変換する**

```
FROM jsonb_to_recordset(p_accounts) AS a(
  plaid_account_id text,
  name text,
  current_balance numeric
)
```

説明のため、カラムを3つに省略しています。

JSONB

[  
{"plaid_account_id":"A","name":"Checking","current_balance":1500},  
{"plaid_account_id":"B","name":"Savings","current_balance":6000},  
{"plaid_account_id":"D","name":"New Savings","current_balance":2000}  
]

`jsonb_to_recordset()`

SQLで扱える行とカラム

|plaid_account_id|name|current_balance|
|---|---|---|
|A|Checking|1500|
|B|Savings|6000|
|D|New Savings|2000|

`jsonb_to_recordset()` 自体はAccountsテーブルに保存していません。

単にJSON配列をSQLで扱える行の集合に変換しているだけです。

## **② 変換したデータをINSERTする**

```
INSERT INTO public.accounts (
  user_id,
  plaid_item_id,
  plaid_account_id,
  name,
  current_balance
)
SELECT
  p_user_id,
  p_item_id,
  a.plaid_account_id,
  a.name,
  a.current_balance
FROM jsonb_to_recordset(p_accounts) AS a(...);
```

ここで注目してほしいのは `INSERT INTO ... SELECT` です。

通常、INSERTは以下のように書きます。

```
INSERT INTO accounts (name, current_balance)
VALUES ('Checking', 1500);
```

しかし、今回は複数の行があるので、SELECTの結果を直接INSERTする方法を使っています。

つまり、JavaScriptで次のようにループする必要がありません。

```
for (const account of accounts) {
  await insertAccount(account);
}
```

PostgreSQL内で一括処理できます。

## **③ 既存のAccountだった場合はUPDATEする**

ここで問題が発生します。

現在Accountsテーブルには、すでにAccount AとAccount Bが存在しています。

そのままINSERTすると、一意制約に違反します。

```
UNIQUE (plaid_item_id, plaid_account_id)
```

そこで以下を使います。

```
ON CONFLICT (plaid_item_id, plaid_account_id)
DO UPDATE SET
  name = EXCLUDED.name,
  current_balance = EXCLUDED.current_balance,
  is_active = true
```

### **PostgreSQLはどう判断するのか？**

**UPSERT Simulator**

Account AAccount BAccount D

既存DBレコード

**target**

# **$1,000**

INSERTしようとしたレコード

**EXCLUDED**

# **$****1,500**

**Unique Indexによる競合検出**

検索キー：item_001 + A

競合あり

実行される処理

**DO UPDATE**  
current_balance = EXCLUDED.current_balance

保存結果

# **$****1,500**

既存のAccount UUIDを維持する

`EXCLUDED` は、競合によって通常のINSERTができなかった、**今回挿入しようとした新しい行の値**を参照するための特別な名前です。

したがって、

```
current_balance = EXCLUDED.current_balance
```

は、既存の行の残高を新しく受け取った残高で更新するという意味です。

# **7. STEP 5 — ROW_COUNTを検証する**

UPSERTが終わった直後に、この処理があります。

```
GET DIAGNOSTICS v_upserted_count = ROW_COUNT;

IF v_upserted_count <> jsonb_array_length(p_accounts) THEN
  RAISE EXCEPTION 'Account persistence row count mismatch';
END IF;
```

今回3件のAccountを受け取ったので、3件のAccountが保存されるべきです。

しかしUPSERTの最後には、

```
WHERE target.user_id = p_user_id;
```

という条件があります。

万が一この条件によって更新がスキップされた場合、SQL自体はエラーにならないことがあります。

Account A

UPDATE成功

Account B

UPDATEスキップ

Account D

INSERT成功

期待した件数

# **3**

実際の更新件数

# **2**

**RAISE EXCEPTION → Rollback**

一部だけ保存されたことを検出して、すべての更新を取り消します。

現在の複合外部キー制約のもとでは、所有者不一致によるこの競合は通常起きませんが、防御的な実装として追加しています。

# **8. STEP 6 — Missing Accountsを無効化する**

ここまででA、B、Dの口座情報が保存されました。

しかし、Account Cはどうなっているでしょうか？

まだDBには存在しています。

Plaidから取得した口座一覧に存在しないので、Inactiveに変更したいです。

```
UPDATE public.accounts AS a
SET is_active = false
WHERE a.user_id = p_user_id
  AND a.plaid_item_id = p_item_id
  AND a.plaid_account_id IS NOT NULL
  AND a.is_active = true
  AND NOT EXISTS (
    SELECT 1
    FROM jsonb_to_recordset(p_accounts) AS incoming(
      plaid_account_id text
    )
    WHERE incoming.plaid_account_id = a.plaid_account_id
  );
```

## **NOT EXISTSとは何か？**

これはJavaScriptの以下の処理と似ています。

```
const missingAccounts = existingAccounts.filter(
  (account) =>
    !incomingAccounts.some(
      (incoming) =>
        incoming.plaid_account_id === account.plaid_account_id
    )
);
```

DBに存在するAccountごとに、今回の取得結果に同じAccount IDがあるか調べます。

**Missing Accounts Simulator**

Plaidから返されたAccountsを選択してください。

A

B

C

D

|   |   |   |
|---|---|---|
|Account|NOT EXISTS|結果|
|A|false|Active|
|B|false|Active|
|C|true|Inactive|
|D|false|Active|

リセット

Account Cに対して内部のSELECTを考えると、

```
SELECT 1
FROM incoming
WHERE plaid_account_id = 'C';
```

Cは存在しないので、結果は0行です。

したがって、

```
NOT EXISTS (...)
```

はtrueになります。

UPDATEのWHERE条件を満たすので、Account Cの `is_active` がfalseになります。

DELETEしないのは、過去のTransactionsとの関連や履歴を保持するためです。

なお、この処理は取得結果が完全な口座スナップショットであることが前提です。

# **9. STEP 7 — Atomicityはどのように実現されるのか**

ここまでに、以下の2つの書き込みを行いました。

```
INSERT INTO accounts ...
ON CONFLICT ... DO UPDATE ...;

UPDATE accounts
SET is_active = false
WHERE ...;
```

今回はこれらが同じDatabase Transactionに属しています。

**Atomicity Simulator**

正常終了途中で失敗

Transaction開始前

|Account|Balance|Active|
|---|---|---|
|A|$1,000|true|
|B|$5,000|true|
|C|-$500|true|

**Database Transaction**

UPSERT Accounts

A・Bを更新、Dを追加

SQL実行成功（まだ未Commit）

Deactivate Missing Accounts

CをInactiveにする

SQL実行成功

### **COMMIT**

Transaction終了後に確定したデータ

|   |   |   |
|---|---|---|
|Account|Balance|Active|
|A|$1,500|true|
|B|$6,000|true|
|C|$-500|false|
|D|$2,000|true|

すべての更新が一体として確定しました。

## **PostgreSQL内部では何が起きているのか**

PostgreSQLはMVCC（Multi-Version Concurrency Control）という仕組みを使用しています。

UPDATEを実行すると、基本的には新しいバージョンの行が作られ、その変更を行ったTransactionの情報が管理されます。

TransactionがまだCommitされていなければ、通常、別のTransactionからその変更は確定済みデータとして見えません。

概念的なPostgreSQLの行バージョン管理

**旧Row Version**

# **$1,000**

確定済み

**新Row Version**

# **$1,500**

Transaction T2による変更

T2 COMMIT

新しいSnapshotでは$1,500が見える。

T2 ABORT

$1,500は無効な変更として扱われる。

Rollbackは、単純に逆方向のUPDATE文を自動実行する仕組みではありません。

Transactionの状態と行バージョンの可視性を管理することによって、失敗した変更を有効なデータとして扱わないようにしています。不要になった行バージョンは後にVACUUMによって回収されます。

今回、PostgreSQLがこの仕組みを管理してくれているため、Node.js側で個別に変更を取り消すコードを書く必要がありません。

# **10. 前回渡したテストコードは何をしているのか**

テストも同じ仕組みを利用しています。

```
BEGIN;

DO $$
DECLARE
  -- テスト用の変数
BEGIN
  -- テスト用データの作成
  -- RPC呼び出し
  -- 結果の検証
END;
$$;

ROLLBACK;
```

外側の `BEGIN` でDatabase Transactionを開始しています。

その中でテスト専用のUser、Plaid Item、Accountsを作成し、RPCを呼び出します。

期待する結果と実際の結果が違っていた場合には `RAISE EXCEPTION` を発生させます。

最後にROLLBACKすることで、テスト用に作成・変更したDBデータを確定させずに終了します。

### **v_beforeとv_afterの意味**

```
SELECT jsonb_agg(to_jsonb(a) ORDER BY a.id)
INTO v_before
FROM public.accounts AS a
WHERE a.plaid_item_id = v_item;
```

これはAccountsの現在の状態をJSONとして変数に保存しています。

**v****_****before**

[  
{"id":"A","balance":1500},  
{"id":"B","balance":2500}  
]

不正なLeaseを使ってRPCを呼び出す

本来は書き込みが拒否されるはず

**v****_****after**

[  
{"id":"A","balance":1500},  
{"id":"B","balance":2500}  
]

v_before = v_after

PASS — データが変更されていない

テストで重要なのは、RPCがfalseを返したかどうかだけではなく、実際にデータが変更されていないことを確認することです。

ただし、前回のテストコードは基本的な動作検証です。独立した複数のDB接続による競合テストや、更新途中で意図的に失敗させるAtomicityテストは別途必要です。

# **11. 今回の仕組みの全体像**

**Node.js Worker**

Lease取得

Plaid Accounts API

**PostgreSQL RPC — 1 Transaction**

**1****.** **Argument / Payload Validation**

正しいデータか？

**2****.** **SELECT FOR UPDATE**

所有権を検証するための行をロック

**3****.** **Fencing**

現在も正当な所有者か？

**4****.** **UPSERT**

新規口座の追加・既存口座の更新

**5****.** **ROW_COUNT**

全件保存されたか？

**6****.** **NOT EXISTS + UPDATE**

Missing Accountsを無効化

**7****.** **RETURN true**

Function正常終了

**COMMIT**

PostgreSQLのRow Lock解放

Node.jsへ結果返却

後続のTransaction同期・最終的なLease解放

現時点で作成したのはPostgreSQL側のRPCです。Node.js側との接続はこれから実装します。また、Accountsの更新自体はAtomicになりますが、AccountsとTransactionsの同期全体が一つのAtomic Transactionになるわけではありません。

# **12. 本質的に理解してほしいこと**

今回使用した技術を、解決している問題と結びつけて覚えてください。

|技術|解決する問題|
|---|---|
|Lease|複数Workerによる同時処理|
|Fencing|期限切れWorkerによる書き込み|
|Row Lock|所有権検証後の競合|
|JSONB|外部システムからの構造化データの受け渡し|
|UPSERT|新規登録と既存更新の統合|
|NOT EXISTS|スナップショット間の差分検出|
|Atomicity|中途半端なデータ更新|
|MVCC|Transaction間のデータ可視性の管理|
|GRANT / REVOKE|不正なRPC実行|

## **Explain-back**

まずは以下の3問を、コードを見ずに自分の言葉で説明してみてください。

**Q****1****.** **なぜLeaseを取得しているのに、書き込み直前にFencingを行う必要があるのか？**

解答を確認する

**Q****2****.** **なぜFencingだけでは不十分で、SELECT FOR UPDATEも必要なのか？**

解答を確認する

**Q****3****.** **なぜTypeScriptで3つのSQLを順番に実行するのではなく、一つのRPCにまとめたのか？**

解答を確認する

特にQ2が重要です。

今回の設計の核心は、単にTokenを比較することではありません。

**所有権の確認と、所有権に基づくデータ更新を、他のWorkerに割り込まれない一つのDatabase Transactionとして実行することです。**