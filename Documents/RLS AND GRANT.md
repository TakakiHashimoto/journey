例えばRLSを下記の様に設定
```sql
CREATE POLICY "plaid_items_update_own"
ON public.plaid_items
FOR UPDATE
TO authenticated
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);
```

これは、自分が所持しているrowに対して更新を許可するの意味
ただし、そのrowのどの列を更新するかまでは縛れてない

例えば下記の様に、アプリが管理すべき値までもユーザがRLS通過したから書き換えられる
```sql
UPDATE public.plaid_items
SET sync_lock_token = gen_random_uuid()
WHERE user_id = auth.uid();
```

Supabaseの公開APIにアクセスできる認証済みユーザーは、通常のアプリ画面を経由せずにAPIリクエストを送れる場合がある。
したがって、**Next.js側で変更を禁止するだけでは不十分**で、最終的な保護はDB側でも行う必要がある

BankOSだと下記の様な設定が理想(leaset priviledge)

|データ|ユーザー|信頼されたServer|
| :--- | :---: | ---: |
|自分の取引を読む|SELECT|SELECT|
|Plaid取引金額を変更|禁止|必要な同期処理のみ|
|取引の手動カテゴリを変更|許可する設計を検討|許可|
|同期Cursorを変更|禁止|許可|
|Lease Tokenを変更|禁止|許可|
|自分の予算を編集|許可|必要に応じて|


**Service Role Clientを使うこと自体が、脆弱性を防ぐわけではありません。**

今回の対策は、次の2つを組み合わせることで初めて成立します。

1. **Authenticated Userから危険な書き込み権限を取り消す（REVOKE）**
    
2. **代わりに、認可済みのNext.js ServerがService Role Clientを使って書き込む**
    

ここを理解すると、今回の設計がつながります。

# **1. そもそも現在は何が危険なのか？**

現在のBankOSには次のSQLがあります。

```
GRANT SELECT, INSERT, UPDATE, DELETE
ON public.plaid_items
TO authenticated;
```

そしてRLSは次のようになっています。

```
CREATE POLICY "plaid_items_update_own"
ON public.plaid_items
FOR UPDATE
TO authenticated
USING (user_id = auth.uid())
WITH CHECK (user_id = auth.uid());
```

この2つを組み合わせると、

- `GRANT`：UPDATEしてもよい
    
- `RLS`：ただし自分の行だけ
    

という意味になります。

つまり、自分の`plaid_items`に限って、以下が実行できてしまいます。

```
await supabase
  .from("plaid_items")
  .update({
    transactions_cursor: "FAKE_CURSOR",
    sync_lock_token: null,
  })
  .eq("id", myPlaidItemId);
```

Next.jsのUIでその操作を提供していなくても、ユーザーは自分のJWTを使ってSupabase REST APIを直接呼ぶことができます。

# **2. では、どうやって防ぐのか？**

対策前と対策後を比べます。

現在 — 危険な書き込みも許可される

**Authenticated User**

Supabase User Client

GRANT UPDATE + RLS所有者チェック

**transactions****_****cursorを更新できる**

対策後 — 権限境界を分離する

**User Client**

authenticated

UPDATE拒否

DB権限がない

**Next.js Server**

Service Role Client

UPDATE許可

認証・認可確認後

## **STEP A — Authenticated Userの権限を取り消す**

例えば、将来的なMigrationで次のようにします。

```
REVOKE INSERT, UPDATE, DELETE
ON public.plaid_items
FROM authenticated;
```

これによって、通常の`authenticated`ロールは`plaid_items`を更新する権限を失います（他のロール経由の権限がない前提）。

ここが重要です。

**RLSで自分の行だと証明できても、そもそもUPDATE権限がなければ更新は拒否されます。**

PostgreSQLでは、両方の条件を満たさなければなりません。

```
GRANTが操作を許可している？
    ↓ YES
RLSが対象行を許可している？
    ↓ YES
UPDATE実行可能
```

STEP Aだけだと、正規のPlaid同期処理まで失敗する可能性があります。

そこで次の変更が必要になります。

## **STEP B — Service Role Clientで正規の書き込みを行う**

Next.js Serverで次のように処理します。

```
// ① User Clientで認証
const userSupabase = await createClient();
const user = await grabUser(userSupabase);

// ② User Clientで対象リソースの所有権を確認
const { data: plaidItem, error } = await userSupabase
  .from("plaid_items")
  .select("id")
  .eq("id", plaidItemUuid)
  .eq("user_id", user.id)
  .single();

if (error || !plaidItem) {
  throw new Error("Plaid item not found");
}

// ③ 認可が成功したので、Service Role Clientで操作
const adminSupabase = createServerRoleClient();

await adminSupabase
  .from("plaid_items")
  .update({ last_sync_status: "pending" })
  .eq("id", plaidItem.id)
  .eq("user_id", user.id);
```

このコードは仕組みを示す例であり、現在のBankOSでそのまま追加する実装ではありません。

### **内部で何が違うのか？**

`userSupabase`はユーザーのJWTでDBへアクセスします。PostgreSQLは`authenticated`の権限を使い、RLSを適用します。

`adminSupabase`はサーバーだけが保持するService Role Keyを使ってDBへアクセスします。Service Roleは通常のRLSをバイパスでき、必要な書き込み権限を持っています。

つまり同じPostgreSQLでも、**リクエストで使用するロールによって実行可能な操作が変わる**わけです。

# **3. なぜService Role Clientをブラウザで使わないのか？**

Service Role Keyをブラウザに渡すと、ユーザーがそのキーを取得して、他人のデータも含めてアクセスできる危険があります。

だからService Role KeyはNext.js Serverの環境変数に保存し、ブラウザには渡しません。

ただし、Next.js Server上でService Roleを使っているからといって、自動的に安全になるわけではありません。

例えば、認証済みユーザーから任意の`plaidItemUuid`を受け取り、そのままService Roleで書き換えたら、他人のPlaid Itemまで変更できる可能性があります。

そのため必ず**Authentication（誰なのか）とAuthorization（そのItemを操作してよいのか）**を確認しなければなりません。

# **4. User Clientは何も書き込めなくなるの？**

いいえ。ここも大切です。

**必要な書き込み権限だけを残します。**

|操作|User Client|Service Role|
|---|---|---|
|自分の取引一覧を読む|許可|可能|
|自分の予算を編集|許可|可能|
|取引の手動カテゴリ変更|制限付きで許可する設計|可能|
|Plaid同期Cursor変更|禁止|許可|
|Plaid Lease Token変更|禁止|許可|
|銀行口座残高変更|禁止|許可|

PostgreSQLにはColumn-level Privilegeもあります。

```
GRANT UPDATE (category_id, category_source)
ON public.transactions
TO authenticated;
```

これを適切なテーブル権限・RLSと組み合わせれば、ユーザーに特定列のみのUPDATEを許可できます。ただし、カテゴリIDが本人所有かどうかなどの業務ルールは別途検証する必要があります。

# **5. 今、我々がやっていることの意味**

実は、**現時点ではまだ脆弱性を修正し終わっていません。**

現在は2段階の変更のうち、最初の段階に入るところです。

1. **アプリケーション側を修正する（現在の作業）**
    
    Plaid関連の正規の書き込みを、認証・認可確認後にService Role Clientで実行するよう変更する。
    
2. **PostgreSQL側を制限する（次の作業）**
    
    `authenticated`から危険な権限をREVOKEし、必要な読み取り・限定的な書き込み権限だけを残す。
    
3. **ローカルDBで検証する**
    
    通常ユーザーの不正なUPDATEが拒否され、正規のPlaid同期が成功することを確認する。
    

最も重要なのは、**「Service Role Clientを追加して防御する」のではなく、「User Clientの危険な権限を取り消すために、正規のServer処理をService Roleへ移す」**という順序です。

この違いが理解できれば、今進めているP32-WRITEの設計意図はつかめています。

```markdown
**1. Authentication**
	grabUser(supabase)
**2. Authorization**
	User Clientで所有するPlaid Itemを検索
**3. Privileged Access**
	Service RoleでAccess Tokenを取得
**4. Authorized Operation**
	Service Roleで同期処理を実行
```


## **2. 次はDatabase Permission Migration**

### **Goal**

PostgreSQL自体に、次のルールを強制させます。

- `plaid_items`：ユーザーはSELECTのみ
    
- `accounts`：ユーザーはSELECTのみ
    
- `transactions`：ユーザーはSELECTと特定列のUPDATEのみ
    
- `budgets` / `categories`：既存の権限を維持
    
- Service Role：正規のPlaid同期処理を実行可能

```sql
-- 1. Plaid Items
-- Users can read their own items through RLS,
-- but cannot modify Plaid-managed state.
REVOKE INSERT, UPDATE, DELETE, MAINTAIN
ON TABLE public.plaid_items
FROM authenticated;


-- 2. Accounts
-- Account snapshots are managed by trusted server operations.
REVOKE INSERT, UPDATE, DELETE, MAINTAIN
ON TABLE public.accounts
FROM authenticated;


-- 3. Transactions
-- Remove unrestricted write access.
REVOKE INSERT, UPDATE, DELETE, MAINTAIN
ON TABLE public.transactions
FROM authenticated;


-- 4. Preserve manual category editing
-- Existing Server Action updates these two columns.
GRANT UPDATE (category_id, category_source)
ON TABLE public.transactions
TO authenticated;

```

