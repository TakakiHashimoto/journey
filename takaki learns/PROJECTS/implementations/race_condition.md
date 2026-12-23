
今回は2つのレクエストが同時に来た時に、2つ同時にアクションが起こると不整合が生まれることを防ぐため、databaseのrowをロックして、同時書き込みを防ぐ。

懸念されるパターンは、例えば、映画のシート予約をしたく、席が一つ残っている。
そこにレクエストAとレクエストBが届く。

処理の内容は、
- 席のアベイラビリティを確認する。
- 席が空いてたら、席を-1する。
- 予約を作成。

Aがまず、残数を確認し、残り席1を確認
同時にBも残り席１を確認
この時点で残り席１しかない席に２つのリクエストが来ているけど、どちらも、残り席があると思っている

結果として、二人が同じ席を予約してしまう辞退になる。

### 防ぐ方法
防ぐ方法は、leaseでの仮予約とかがあるが、今回は
DBのrowをロックして、Aが処理を開始していたらBはそれを終わるまで待機するという構造。

### 実際にどうやるか

postgresのUPDATEは自動的にロックする。
なので、
```sql
BEGIN; 
SELECT remaining FROM seats WHERE id = 1;
UPDATE seats SET remaining = remaining - 1 WHERE id = 1 AND remaining > 0 RETURNING id;
INSERT INTO reservations (seat_id, name) VALUES (1, 'A') RETURNING id;
```

最初のSELECTの段階では、AもBもremainingは１を読み込む。
次のUPDATEで自動的にロックがかかるので、AがUPDATEしている最中はBは待機するしかない。
Aのほうが最初なので、remaining > 0が成立し、UPDATEが成功する。
その後にreservationにも記録し、成功。

AのUPDATEが終わりコミットしたら、Bが書き込もうとするがAの後なので、
remaining > 0が成り立たず、UPDATEしない

よって、整合性が保たれる

UPDATEとINSERTの間にはupdateされたものを確認して条件分岐する必要がある。でないと
UPDATEしなかったBも普通にINSERT分を実行するので、UPDATEされなかったらを書く
```go
if updatedRows == 0 {
    // ROLLBACKして満席を返す
    return
}

// 更新に成功した場合のみ予約を作成する
```


**KEYはUPDATEの中に全部一つで、WHERE id = 1 AND remainig > 0を入れること。**
- ロック → 同じ行への競合する更新を順番に処理する。
- WHERE条件 → 更新する資格がまだあるかを判定する。

この2つを組み合わせることで、今回の二重予約を防いでいる。



### SELECTでもロックできる

`FOR UPDATE` を使うとロックできる
```sql
BEGIN;

SELECT remaining
FROM seats
WHERE id = 1
FOR UPDATE;
```




### leaseの仕組み
一時的に仮予約的な状態にする。

例えば、本来の映画館の席予約システムでは、
1. 席を選ぶ
2. 個人情報を入力
3. クレジットカード情報
4. 決済
5. 認証
6. 予約確定

のように時間のかかるもの。

その間に他の人に取られたらたまったもんじゃないので、仮に取り押さえておく

### leaseの基本的な考え方

|  id | remaining | held_by | hold_until | hold_version |
| --: | --------: | ------- | ---------- | -----------: |
|   1 |         1 | NULL    | NULL       |            0 |

#### 18:00 — User Aが座席を選択
User Aに10分間のLeaseを与える

|id|remaining|held_by|hold_until|hold_version|
|--:|--:|---|---|--:|
|1|1|A|18:10|1|

この更新をCOMMITします。

**この時点でDBの行ロックは解放されています。**

しかし、User Aには18時10分までの仮予約権があります。

#### 18:03 — User Bが座席を選択
DBにアクセスして確認します。

```
現在時刻       18:03
仮確保期限     18:10
仮確保者       A
```

まだ有効なLeaseが存在しているので、Bは取得できません。

Bに対しては、例えば以下を返します。

```
HTTP/1.1 409 Conflict
```

```
{
    "error": "seat_temporarily_held"
}
```

Bは10分間ロック待ちする必要がありません。

#### 18:10 — User AのLeaseが失効
User Aは決済せずにブラウザを閉じてしまいました。

#### 18:12 — User Bが再度アクセス
```
現在時刻       18:12
仮確保期限     18:10
```

期限が切れているので、User Bが取得できます。

|id|remaining|held_by|hold_until|hold_version|
|--:|--:|---|---|--:|
|1|1|B|18:22|2|


### 実際の実装
```sql
UPDATE seats
SET
    held_by = 'A',
    hold_until = clock_timestamp() + INTERVAL '10 minutes',
    hold_version = hold_version + 1
WHERE id = 1
AND remaining = 1
AND (
    hold_until IS NULL
    OR hold_until <= clock_timestamp()
)
RETURNING id, held_by, hold_until, hold_version;
```

意味は、席が空いていて、IDがマッチしていて、誰にもholdされていないもしくは期限が切れていたら
lease取得 ( = holdして、hold期限設ける)



