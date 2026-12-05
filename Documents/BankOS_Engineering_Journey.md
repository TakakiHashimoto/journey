# BankOS Engineering Journey — 技術コンセプトの学習記録

> **目的：** BankOSを作る過程で遭遇した問題から、ソフトウェアエンジニアリングの原理を再構築できるようにする。機能の一覧ではなく、「なぜ必要か」「何が壊れるか」「どう解決したか」「どこまで保証できるか」を記録する、生涯更新型の技術ノート。
>
> 初版：2026-11-28（会話上の開発記録に基づく）／対象：Expense Tracker → BankOS、初期開発から P32-WEBHOOK Item State Recovery まで。

## このノートの使い方と正確性

- **実装済み**：開発履歴またはソースで確認できる。Productionでの動作確認を意味しない。
- **検証済み**：記録にある特定のテスト・環境で確認した。どの層を検証したかを明記する。
- **進行中**：実装中、未適用Migration、または検証待ち。
- **設計・今後**：学んだ原理や計画であり、実装済みとは主張しない。
- **一般原理／模式コード**：理解のために簡略化した例。実ファイルの全文ではない。コードを変更するときは必ず現在のRepositoryを読む。

本書は取得できた過去の引き継ぎ、検証ログ、GitHubの基準コミット `8201e32` の関連ソースに基づく。初期の全コミット・全チャットを完全に監査したわけではないため、確認できない細部は断定しない。現時点の最新作業ブランチの情報はCodexのレポートで補う。機密情報、実Access Token、実金融データは載せない。

## 目次

- [A. 全体設計と開発の変遷](#part-a) — C01–C03
- [B. Web・Frontend・認証](#part-b) — C04–C13
- [C. PostgreSQL・データモデリング・金融データ](#part-c) — C14–C24
- [D. 外部API・データ同期](#part-d) — C25–C32
- [E. Transaction・Concurrency・Fencing](#part-e) — C33–C43
- [F. Account Snapshot・初期化・Pending Reconciliation](#part-f) — C44–C49
- [G. Failure Handling・Webhook・Security](#part-g) — C50–C59
- [H. Subscription Detection・アルゴリズム](#part-h) — C60–C68
- [I. テスト・Migration・運用・開発プロセス](#part-i) — C69–C79
- [J. 知識をつなげる復習と追記テンプレート](#part-j)
- [参照資料と更新履歴](#sources)

<details>
<summary>全79コンセプトの個別索引</summary>

- [C01. System Architecture — システムを境界で分ける](#c01)
- [C02. Separation of Concerns / Layered Architecture — 責務分離](#c02)
- [C03. Invariants / Production Readiness — 「壊れてはいけない条件」から設計する](#c03)
- [C04. HTTP / Request-Response / API Contract](#c04)
- [C05. Next.js App Router / Server Components / Client Components](#c05)
- [C06. Server Actions と Route Handlers — サーバー処理への二つの入口](#c06)
- [C07. React Props / State / Immutable Updates](#c07)
- [C08. TypeScript / Runtime Validation](#c08)
- [C09. UI Finite State Machine / Partial Success](#c09)
- [C10. Async / Promise / Error Propagation](#c10)
- [C11. Double Submit / useRef / 多層防御](#c11)
- [C12. Authentication / Session / Cookies / JWT](#c12)
- [C13. UI Design Tokens / Routing / Safe Redirects](#c13)
- [C14. Relational Data Model / Primary Key / Foreign Key](#c14)
- [C15. Constraints / UNIQUE / CHECK / NOT NULL](#c15)
- [C16. Index / Query Plan / Deterministic Ordering](#c16)
- [C17. SQL Aggregation / RPC / Query Limits](#c17)
- [C18. Pagination / Filtering / Sorting / Search](#c18)
- [C19. RLS / Multi-tenancy / AuthenticationとAuthorization](#c19)
- [C20. GRANT / REVOKE / Column-level Privileges — P32-WRITE](#c20)
- [C21. Ownership Across Relations / Foreign Key ≠ Authorization](#c21)
- [C22. Date vs Timestamp / Time Zone / Half-open Interval](#c22)
- [C23. Financial Sign Convention / Normalization / Field Semantics](#c23)
- [C24. Money Precision / Currency / Minor Units](#c24)
- [C25. Plaid Link / Public Token / Access Token](#c25)
- [C26. Provider Identity vs Local Identity / Adapter Boundary](#c26)
- [C27. Incremental Synchronization — 差分同期](#c27)
- [C28. Cursor / Checkpoint / Cursor-last Invariant](#c28)
- [C29. Multi-page Fetch / has_more / Batch Boundary](#c29)
- [C30. Idempotency / Replay / Delivery Semantics](#c30)
- [C31. UPSERT / Field Ownership / Manual Override](#c31)
- [C32. Soft Delete / Tombstone / Removal Semantics](#c32)
- [C33. Race Condition / Lost Update / Concurrent Workers](#c33)
- [C34. ACID / Atomicity / Transaction / Partial Commit](#c34)
- [C35. RPC / Server-side SQL / Atomic Cursor Advancement](#c35)
- [C36. MVCC / Read Committed / Row-level Lock](#c36)
- [C37. Lease / TTL / Ownership Token](#c37)
- [C38. Why Lease Alone Is Insufficient — 期限切れWorkerの問題](#c38)
- [C39. Fencing / Compare-and-Set / Expected Cursor](#c39)
- [C40. Time Semantics / clock_timestamp() / Lock Wait](#c40)
- [C41. Safe Unlock / finally / Ownership-scoped Cleanup](#c41)
- [C42. Commit Outcome Unknown / Network Ambiguity / Retry Safety](#c42)
- [C43. Stale Failure Recording — P32-STALE](#c43)
- [C44. Snapshot vs Delta / Account Lifecycle](#c44)
- [C45. Fenced Account Persistence / Atomic Snapshot — P32-ACCOUNTS](#c45)
- [C46. Atomic Initialization / Duplicate Connect / Compensation](#c46)
- [C47. Pending-to-Posted Reconciliation — 同じ支払いが別IDになる](#c47)
- [C48. Order-independent Reconciliation / One-shot Metadata Transfer](#c48)
- [C49. Replay Suppression / Immutable Reference / Lock Ordering](#c49)
- [C50. Error Taxonomy / Failure Isolation / HTTP Semantics](#c50)
- [C51. Item State Machine / Sticky Login Required — P32-WEBHOOK](#c51)
- [C52. Recovery Check / State Transition / Lease Invalidation](#c52)
- [C53. Server-only / Secrets / Least Privilege](#c53)
- [C54. RPC ACL / SECURITY INVOKER / search_path / SQL Injection](#c54)
- [C55. CSRF / Origin Check / Trust Boundary](#c55)
- [C56. Webhook Signature / JWT / ES256 / JWK / SHA-256](#c56)
- [C57. Sanitized Structured Logging / Error Boundary](#c57)
- [C58. TOCTOU / Fail Closed / Guarded Update](#c58)
- [C59. Retries / Durable Jobs / Backoff / Webhook Ordering（設計・今後）](#c59)
- [C60. Domain-driven Pipeline / Pure Functions / Dependency Direction](#c60)
- [C61. Data Acquisition / Pagination / Defensive Domain Boundary](#c61)
- [C62. Hash Map / Composite Group Key / Normalization](#c62)
- [C63. Calendar Arithmetic / Month Index / Fixed Day vs Month-end](#c63)
- [C64. Amount Tolerance / Reference-based Comparison](#c64)
- [C65. Bucketing / Sorting / Binary Search / Algorithm Complexity](#c65)
- [C66. Deterministic Selection / Latest Valid Window / Multi-pattern Detection](#c66)
- [C67. Robust Estimation / Median / Confidence as Heuristic](#c67)
- [C68. Recency Estimation / Explicit Clock / Observation vs Reality](#c68)
- [C69. Unit Tests / Mocks / Dependency Injection](#c69)
- [C70. Regression Tests / Contract Tests / Boundary Cases](#c70)
- [C71. Asynchronous Tests / Deferred Promise / Execution Ordering](#c71)
- [C72. Real Database Integration / Transaction Rollback / Concurrency Testing](#c72)
- [C73. HTTP Integration / E2E / Smoke Tests / Verification Levels](#c73)
- [C74. Database Migration / Schema Drift / Reproducibility](#c74)
- [C75. Schema Evolution / Expand–Migrate–Contract / Backward Compatibility](#c75)
- [C76. Environment Isolation / Docker / Local vs Hosted / Seed Guard](#c76)
- [C77. Git / Code Review / Release Gates / Reproducible Evidence](#c77)
- [C78. Build / Deployment / Secret Hygiene / Backup and Restore](#c78)
- [C79. Observability / Reliability Engineering / AWS Operations（今後の工程）](#c79)

</details>

![](Pasted%20image%2020261204200506.png)
<a id="part-a"></a>
## A. 全体設計と開発の変遷

<a id="c01"></a>
### C01. System Architecture — システムを境界で分ける

**何を解決するか・なぜ必要か。** 個人向け金融アプリは、画面を作るだけでは成立しない。銀行側の情報を取得する主体、ユーザーを識別する主体、永続化する主体、表示する主体の責任が異なる。全部をBrowserに置くと、秘密情報の漏洩・検証回避・データ改ざんの危険がある。

**BankOSでの実装。** Next.js App Router / React / TypeScript、Tailwind CSS、Supabase Auth・PostgreSQL・PostgREST、Plaid Sandbox、Luxon、Vercelを組み合わせた。初期はLandingと銀行接続、次にAuth・Accounts・Transactions・Budgets・Dashboard、後からSubscriptionとProduction Hardeningへ進んだ。

```mermaid
flowchart TD
  B[Browser / React] -->|Cookie / HTTPS| N[Next.js server]
  N --> R[Server Components / Server Actions / Route Handlers]
  R -->|User session| A[Supabase Auth / PostgREST]
  R -->|Authorized service role| P[PostgREST RPC]
  A --> D[(PostgreSQL)]
  P --> D
  R -->|Server-side credentials| X[Plaid API]
  X -->|Signed webhook| R
```

Browserはユーザー入力・状態表示、Next.jsはHTTP入口・認可・外部API orchestration、Supabase AuthはIdentity/Session、PostgRESTはHTTPとSQLの橋渡し、PostgreSQLは制約・トランザクション・永続化を担う。Plaidは外部金融データの供給元であり、BankOS DBと同じトランザクションには参加しない。

**設計判断。** 外部サービスを使っても整合性責任は消えない。Supabaseにしたから安全、Next.jsにしたから認証済み、という推論は誤り。各境界に必要な契約を置く。現行はSandbox公開アプリであり、実銀行データの本番運用ではない。

<a id="c02"></a>
### C02. Separation of Concerns / Layered Architecture — 責務分離

**問題。** Route Handlerに認証、Plaid取得、SQL、ログ、UIの都合をすべて書くと、同じ処理をWebhook・手動同期・一括同期で重複実装し、修正漏れが生まれる。

**実装。** `src/app/api/plaid/` は入力・認証・HTTP response、`src/features/plaid/server/syncPlaidItem.ts` は同期の順序制御、`sync.ts` はPlaidページ取得、`db.ts` は正規化とRPC呼び出し、`syncLease.ts` / `unlockRelase.ts`（既存スペル）/ `recordSyncFailure.ts` は各責務を担当。Subscriptionも `domain/`、`server/`、`components/`、`__tests__/` に分けた。

```text
Route (transport) → Worker (orchestration) → Adapter (Plaid / PostgREST)
                                     └── Domain rules
Database → integrity / authorization / atomic persistence
```

**WHY。** 同期Workerを1つにすることで、Webhookとユーザー操作が同じLease・Fencingを通る。Domain関数をI/Oから分ければ、DBを起動せずアルゴリズムを試せる。ただし分離しすぎて一行の処理ごとにファイルを作ると追跡が難しくなる。境界は変更理由とテスト可能性に沿って選ぶ。

<a id="c03"></a>
### C03. Invariants / Production Readiness — 「壊れてはいけない条件」から設計する

**問題。** 正常系で画面が動くことと、障害・悪意・競合に耐えることは異なる。初期の同期は動作していたが、複数HTTP書き込み、期限切れWorkerの書き込み、広いDB権限、Schema Driftが後の監査で課題になった。

**実装の変遷。** Phase 0 Architecture Audit → Phase 1 Security → Phase 2 DB Reproducibility → Phase 3.1 Atomic Sync → Phase 3.2 Sync Hardening。P32-WRITE、STALE、ACCOUNTS、POSTEDはリリース記録あり。WEBHOOKは実装とUnit/Route検証まで、実DB検証待ち。Financial Correctness、Subscription Hardening、AI、AWS運用は別の残工程。

**代表Invariant。** (1) User AがUser Bのデータを読めない／書けない。(2) Cursorは対応する変更が永続化された場合のみ進む。(3) 現在のLease所有者だけが同期結果を確定できる。(4) 手動設定は自動同期で消さない。(5) revokedを古い同期でactiveへ戻さない。(6) HTTP失敗とDB rollbackを混同しない。

テストケースは機能名ではなくこの条件から導出する。Invariantが破れたとき何が起こるか（欠損、重複、誤った残高、権限突破）を説明できることが重要。

<a id="part-b"></a>
## B. Web・Frontend・認証

<a id="c04"></a>
### C04. HTTP / Request-Response / API Contract

**問題。** Browser、Next.js、外部API、DBは別のプロセスであり、変数やメモリを直接共有しない。通信には方法・入力・結果の取り決めが必要。

**HOW。** HTTP Requestはmethod、path、headers、bodyを持つ。Serverは認証・入力検証・処理後にstatusとJSONを返す。POSTの成功と副作用の発生は別問題で、通信が途切れるとServerが処理したか不明なことがある（C42）。

**BankOS。** `/api/plaid/link-token`、`exchange`、`sync-transactions`、`refresh-accounts`、`sync-all`、`update-link-token`、`webhook` のRoute Handlerを作った。既存契約では409が同期競合や再認証要求、Webhookのbusy/skippedが429とRetry-After、未確認失敗が500。Webhookの200は受信処理のackで、必ずしも金融同期成功ではない。`success`、`error`、`plaidItemId`、件数などをUIが解釈する。

**学び。** HTTP statusだけで失敗理由を全て表せない。409の中でも `SYNC_BUSY`、`SYNC_SUPERSEDED`、`ITEM_LOGIN_REQUIRED` は次のユーザー行動が異なる。安定したmachine-readable codeと安全なmessageを分ける。

<a id="c05"></a>
### C05. Next.js App Router / Server Components / Client Components

**問題。** すべてをClientで実行すると初期表示・秘密情報・データアクセスの責任が混ざる。逆にすべてServerではBrowserイベントやインタラクションを直接扱えない。

**HOW。** Server Componentはサーバー側で実行され、Reactの描画結果・RSC payloadがClientに渡る。Client Componentは`'use client'`で境界を指定し、必要なJavaScriptがBrowserへ配信され、状態・イベント・effectを扱える。Server Componentの関数がBrowserでそのまま実行されるわけではない。Client Componentも初期HTML生成に関与し得るため、Browser専用APIの実行時点に注意する。

**BankOS。** 認証付き画面のデータ取得・保護はServer側、Plaid Link、フォーム、Filter、UI状態はClient側に置く構成を取った。秘密情報を必要とする処理は `server-only` のモジュールに分離（C53）。Server→ClientのPropsには表示に必要な情報だけ渡す。

<a id="c06"></a>
### C06. Server Actions と Route Handlers — サーバー処理への二つの入口

**問題。** ClientからDB変更したいとき、管理者KeyをClientへ渡す必要はない。Serverを経由して認証・認可を強制する入口が必要。

**HOW。** Server ActionはReact/Next.jsが提供するServer Function呼び出しの仕組みで、Client操作からネットワーク越しにServerで実行される。Route Handlerは明示的なHTTP endpointで、外部Client・Webhookにも使える。どちらも外部から入力が来るため、呼び出し可能性を認証済みと同一視しない。

**BankOS。** 予算やカテゴリ編集にServer Actions、Plaid Link/exchange/sync/webhookにRoute Handlers。金融書き込みの高権限経路はServer側に限定した。Server Actionを経由していても、同じDB roleに広いUPDATEがあればREST直アクセスで迂回できるため、DB権限も変更した（C20）。

<a id="c07"></a>
### C07. React Props / State / Immutable Updates

**問題。** 画面をDOM命令で直接管理すると状態の組み合わせが増えるほど不整合が発生する。

**HOW。** ReactはstateとpropsからUIを計算する。state更新は次のrenderを要求し、現在のイベント関数が閉じ込めたstate値を即時に書き換えるわけではない。propsは親からの入力、stateはComponentの表示状態。配列・Objectは新しい参照で更新するのが基本。

**BankOS。** 初期Landingで`landingContent`と再利用可能なComponentを分離。`heroData`を含むPropsの形と`heroData.title`へのアクセスを学んだ。銀行接続・再認証・同期ボタンの状態表示はstateで表現し、二重実行防止にはstateだけでなく`useRef`を利用する対策も後から導入した（C11）。

<a id="c08"></a>
### C08. TypeScript / Runtime Validation

**問題。** TypeScriptは開発中に型違反を発見できるが、ネットワークから届いたJSONが実際にその型かは保証しない。

**HOW。** `as PlaidWebhookBody`はコンパイラに型を教えるだけで、実行時のバリデーションを生成しない。未知の値は`unknown`として型・必須フィールド・enum・数値範囲等を検査してから使う。Discriminated Unionは`status`で分岐後に存在するフィールドを絞り込む。

**BankOS。** `SyncPlaidItemResult` は `busy | synced`、WEBHOOK作業版では `login_required` を追加。`synced`だけが件数を持つ。RPCのboolean、HTTP status、itemGetの応答を検査し、不正・不明を成功扱いしない。Webhook payload全体のruntime schema validationはP32-SIGNATUREで残っている。

<a id="c09"></a>
### C09. UI Finite State Machine / Partial Success

**問題。** `loading` / `error` の2つだけでは、銀行接続済みだが取引同期は失敗した、などの異なる状態を表現できない。Retryで最初からやり直すと二重接続の原因になる。

**BankOS。** 初期Connect Bankは概念的に `loading_link_token → ready → opening_plaid → exchanging → syncing → success`。`connect_error`と`sync_error`を分離し、Item作成済みなら同じ`plaidItemUuid`で同期だけ再試行する設計を取った。後のAccount Refreshでは`not_requested / not_completed / succeeded / unconfirmed`を区別し、Accountが更新済みでもTransaction同期の失敗を正しく伝える。

**WHY。** State machineは許される状態遷移を明示する。成功を2値で返すより、ユーザーが次に何をすべきかが分かる。DB Item状態、同期試行の状態、UI状態は別の軸である（C51）。

<a id="c10"></a>
### C10. Async / Promise / Error Propagation

**問題。** 外部API・DBへのI/Oはすぐ終わらない。`await`を忘れたり、後続処理を先に開始すると、未確定データを使ってしまう。

**HOW。** Promiseは将来の結果を表す。`await`はそのasync関数の継続を待たせるが、サーバー全体や他のWorkerを停止しない。`try/catch/finally`では、成功・失敗を分類し、取得済みリソースを解放する。finallyがthrowすると元の結果を覆い隠せるため、Unlock失敗は別途捕捉して安全に記録する。

**BankOS。** `syncPlaidItem()` はLease取得後に外部API、RPCを順にawaitし、catchで失敗記録、finallyで元TokenのUnlockを試行。WEBHOOKのテストではDeferred Promiseを作ってitemGet・failure recordingを意図的に止め、解決する前に金融処理や成功返却が進まないことを確認した。

<a id="c11"></a>
### C11. Double Submit / useRef / 多層防御

**問題。** 連続クリックがReactの次回renderより先に届くと、`isLoading`だけのチェックで2つの処理が開始されることがある。

**HOWと実装。** BankOSの接続UIでは`useRef`を用いた即時の二重送信ガードを導入した記録がある。模式例：`if (running.current) return; running.current = true; try { await work(); } finally { running.current = false; }`。表示用stateは別途更新する。

**限界。** refは1つのComponentインスタンスのメモリであり、別タブ・別端末・Webhook・別Vercelインスタンスには効かない。DBのUnique Constraint、Lease、Fencingが必要になる。UXのガードと整合性のガードを混同しない。

<a id="c12"></a>
### C12. Authentication / Session / Cookies / JWT

**問題。** HTTPは基本的にリクエスト単位。毎回ログイン画面を出さずに同じユーザーであることを確認しなければならない。

**HOW。** Supabase Authは認証結果に基づきSessionを発行する。Access Token（JWT）は署名されたclaimsを持ち、検証後にsubjectからUser Identityが得られる。JWTのBase64URL表現は暗号化ではない。CookieはBrowserが条件に応じてHTTP Requestに添付する仕組み。SSR環境ではリクエストとレスポンスをまたぐSession更新を適切に扱う必要がある。

**BankOS。** Supabase SSR/Auth、CookieによるSession、protected routes、server-side user取得を利用。Next.jsのmiddlewareからproxyへの移行も経験した。Serverは信頼できる認証結果から`user.id`を取得し、Clientが送った`userId`をそのまま権限の根拠にしない。Tokenをログへ出さない。

**限界。** ログインできることは、任意のItemにアクセスできることを意味しない。Authenticationは「誰」、Authorizationは「何を許すか」（C19）。

<a id="c13"></a>
### C13. UI Design Tokens / Routing / Safe Redirects

**問題。** 色や余白を各Componentに直書きすると一貫性がなくなり、ログイン後のredirectが任意URLを受け入れるとOpen Redirectになる。

**BankOS。** Tailwind v4のテーマ・共通utility、Landingのデータオブジェクト、`container-page` / `card` 等の再利用を初期開発で採用。CSS importに存在しないパッケージを指定した際のbuildエラーも経験した。原因はCSSを解析するbuild toolのmodule resolutionであり、画面のロジックではない。Auth redirectについて専用テスト（最終レポートで63件の既存テストを確認）を持つ。

**一般原理。** Redirectはアプリ内の許可されたpathに制限し、scheme-relative URLや外部originへの遷移を拒否する。実装細部は現在のredirect helperを読むこと。UI上の`notFound()`やボタン非表示も、認可の代わりにはならない。

<a id="part-c"></a>
## C. PostgreSQL・データモデリング・金融データ

<a id="c14"></a>
### C14. Relational Data Model / Primary Key / Foreign Key

**問題。** 一つの巨大JSONにユーザー・銀行・口座・取引を保存すると、関係の整合性、更新、検索、権限が複雑になる。

**BankOSのモデル（主要関係の概念図）。**

```text
User ──< Plaid Item ──< Account ──< Transaction
              │                         │
              └── Plaid Item Secret      └── Category
User ──< Budget
```

内部UUIDとPlaidが発行する外部IDは別の名前空間。`plaid_items.id`は内部Item ID、`plaid_items.plaid_item_id`はProvider Item ID。`accounts.plaid_item_id`は内部Itemを参照する。取引には内部`account_id`、Provider取引ID等がある。`plaid_item_secrets`にAccess Tokenを分離した。

**HOW。** Primary Keyは行の識別、Foreign Keyは参照先の存在・削除時の整合性をDBが強制する。JOINは関連付けた行を読み出す。

**限界。** FKが存在しても同じUserとは限らない。例えばUser AのTransactionがUser BのCategoryを指せるかは別の制約・認可問題である（C21）。

<a id="c15"></a>
### C15. Constraints / UNIQUE / CHECK / NOT NULL

**問題。** Applicationが「重複していない」と確認してからINSERTする間に、別リクエストが同じデータをINSERTできる。

**HOW。** UNIQUE制約はDBで競合を調停する。片方が確定すればもう片方は競合となる（通常SQLSTATE `23505`、またはON CONFLICTの処理へ）。CHECKは許可された行の条件、NOT NULLは欠落禁止。CHECKはSQLのUNKNOWN（NULL）で通過し得るのでNULL条件を明示する。

**BankOS。** `accounts`の `(plaid_item_id, plaid_account_id)`、Transaction upsertの `(plaid_item_id, plaid_transaction_id)`、Categoryの `(user_id, kind, name)`、Plaid Item IDの重複防止、Budgetの一意性制約を活用。P32-POSTEDではpending referenceが空白のみ・自己参照・pending行などに不正付与されることをCHECKで拒否した。

**WHY。** Unique Indexを利用したDB制約は、複数プロセスをまたいでも成り立つ。TypeScriptの検証は使いやすいエラーのために有用だが、永続的なInvariantはDBにも置く。

<a id="c16"></a>
### C16. Index / Query Plan / Deterministic Ordering

**問題。** 取引が増えるほど全行走査・全件ソートのコストが大きくなる。

**HOW。** PostgreSQLのB-tree Indexはキーから候補行を絞り込める。複合Indexの列順はWHEREとORDER BYに影響する。Indexを作ると読み取りは速くなり得るが、INSERT/UPDATEの維持コストと容量が増える。Plannerは統計に基づき実行計画を選び、小さいテーブルではSeq Scanが合理的な場合もある。

**BankOS。** 日付契約を`posted_date`へ移す際、`transactions_account_posted_date`、`transactions_user_posted_date`のIndexを使用し、旧`posted_at`のIndexを置換した記録がある。P32-POSTEDでは `(plaid_item_id, plaid_pending_transaction_id)` の部分Indexを追加し、参照がNULLでない行だけ対象にした。重複候補は単純に勝者選択せずSQLで検出。

**検証・残件。** 実データ量に即した`EXPLAIN (ANALYZE, BUFFERS)`、選択性、Paginationと絞り込みに合うIndexはP32-INDEXなどで再評価予定。Indexが存在することだけではPerformanceを証明できない。

<a id="c17"></a>
### C17. SQL Aggregation / RPC / Query Limits

**問題。** APIから全取引を取得してJSで合計すると、APIの最大取得行数、メモリ、転送量によって集計が欠落する。

**実装。** `get_monthly_transaction_summary(start_date date, end_date date)` をPostgreSQL側に置いた。20261112000000のMigrationで再現。実SQLの核心：

```sql
SELECT COALESCE(SUM(t.amount) FILTER (WHERE t.amount > 0), 0) AS income,
       COALESCE(SUM(ABS(t.amount)) FILTER (WHERE t.amount < 0), 0) AS expense,
       COALESCE(SUM(t.amount), 0) AS net
FROM public.transactions AS t
WHERE t.user_id = auth.uid()
  AND t.posted_date >= start_date
  AND t.posted_date < end_date
  AND t.is_removed = false;
```

**HOW。** PostgreSQLが条件に該当する行を処理し、集約結果だけ返す。`SUM`は行がなければNULLになり得るのでCOALESCE。`SECURITY INVOKER`と`auth.uid()`によってセッションの権限とUser Scopeを保つ。

**注意。** このMigrationのSQLにはpending除外や通貨別集約が明記されていない。異通貨を足す、pendingを含めることの是非はPhase 4で定義する。DBへ集約を移しただけで金融意味論まで正しくなるわけではない。

<a id="c18"></a>
### C18. Pagination / Filtering / Sorting / Search

**問題。** 取引を全件描画すると通信・Browserメモリ・render時間が増える。ClientだけでFilterすると取得した一部の行しか検索できない。

**BankOS。** Transaction ListでFilter、Sort、Search、Paginationを実装。Offset方式の範囲指定と`posted_date`・IDによる決定的な順序、範囲エラー（PGRST103）の対処を学んだ。Budgetの月選択もServer/Data Layerで対象期間を指定する設計を進めた。

```sql
-- 模式例（実際の選択列・方向は現在のqueryを確認）
SELECT ... FROM public.transactions
WHERE user_id = ... AND is_removed = false
ORDER BY posted_date DESC, id DESC
LIMIT 20 OFFSET 40;
```

**WHY。** 同じ日付だけでは同順位が多数あるので、IDでtie-breakする。Offsetはページ番号に移動しやすい一方、先頭への新規挿入で次ページに重複/欠損が起こり得る。Keyset Paginationなら最後に読んだ `(posted_date, id)` から再開できるが、任意ページへのジャンプが難しい。現在の方式を置き換え済みとはしない。

<a id="c19"></a>
### C19. RLS / Multi-tenancy / AuthenticationとAuthorization

**問題。** Clientのリクエストに`user_id`を指定できるなら、悪意あるUserが他人のIDに変える可能性がある。

**HOW。** PostgreSQL RLS（Row Level Security）はRoleごとに適用されるpolicyで行の可視性や更新可否を絞る。`USING`は操作対象行、`WITH CHECK`は新しい行の条件を制御する。SupabaseのユーザーJWTのclaimsをPostgRESTがDB request contextへ伝え、`auth.uid()`がそのUser IDを返す。

**BankOS。** Accounts、Plaid Items、Transactions等でRLSを利用し、User A/Bの分離をSQL/RESTテスト。APIは`grabUser`等で信頼できるUserを取得し、Itemのownership確認をしてからService Role経路へ進む。Service Roleは通常RLSをバイパスするため、ServerコードとRPCの`user_id`/`item_id`スコープが重要。

**学び。** RLSは「どの行」に対する認可であって、「どの列を変更してよいか」を単独で保証しない（C20）。

<a id="c20"></a>
### C20. GRANT / REVOKE / Column-level Privileges — P32-WRITE

**問題。** 自分の行だけ更新できるRLSであっても、ユーザーが自分の`transactions_cursor`、`sync_lock_token`、口座残高、取引金額を直接変更できれば金融データと同期Invariantを破壊できる。

**Before。** UIのServer Actionを正しく使う前提で設計し、authenticated roleに広いTable Write権限が残っていた。Browserから直接PostgRESTへ同じJWTでUPDATEすればApplicationの処理を迂回できる。

**After（実Migration）。** 20261124173147で`plaid_items`、`accounts`、`transactions`のauthenticated向けINSERT/UPDATE/DELETE/MAINTAINをREVOKE。Transactionの手動カテゴリ機能のために`GRANT UPDATE (category_id, category_source)`だけを戻した。20261125104652でanonから3テーブルの全権限をREVOKE。金融同期は認証・ownership確認後のserver-only Service Roleに移した。

```sql
REVOKE INSERT, UPDATE, DELETE, MAINTAIN
ON TABLE public.transactions FROM authenticated;
GRANT UPDATE (category_id, category_source)
ON TABLE public.transactions TO authenticated;
```

**HOW。** DBはRoleの権限とRLSの両方を評価する。広いTable-level UPDATEが残るなら、一部列だけREVOKEしても全列に対するTable-level権限を打ち消せない。先にTable UPDATEを外し、必要な列を明示的に戻す。`PUBLIC`やRole membershipによる実効権限も確認する。

**検証。** Hosted anon REST拒否、Local authenticated REST拒否、SQL role検査を実施した履歴あり。カテゴリ関連の直接更新には残課題があり、完全な金融Write Authorizationとは言い切らない（C21）。

<a id="c21"></a>
### C21. Ownership Across Relations / Foreign Key ≠ Authorization

**問題。** 取引の`user_id`がA、`category_id`がBのCategoryを参照すると、行自体のRLSだけでは関連先が同じ所有者とは保証できない。

**BankOS。** P32-CATEGORYとしてCross-User Category Integrityを残している。P32-POSTEDのメタデータ移行では、移す手動カテゴリの所有者をSQLで検証し、`FOR SHARE`でロックする。これはReconciliation内の対策であり、通常の直接Category編集経路すべてを修正したことにはならない。

**設計候補（未実装として扱う）。** `(category_id, user_id)`の複合FK（参照先の対応するUnique Constraintが必要）、または直接書き込みを禁止し認可済みRPCで更新する。Policyだけに依存するか、DB制約で不正な関係そのものを禁止するかが設計判断。Cross-user、NULLの手動カテゴリ、削除競合をテストする。

<a id="c22"></a>
### C22. Date vs Timestamp / Time Zone / Half-open Interval

**問題。** 「2026-02-28の取引」と「ある瞬間の取引」は異なる。日付を勝手にUTC午前0時へ変換すると、Vancouver等の表示で前日になり得る。

**BankOS。** `posted_date`（DATE）を金融取引の正準日付とし、`posted_datetime`、`authorized_datetime`はPlaidが提供する場合だけTIMESTAMPTZで保存、`authorized_date`も別列。旧`posted_at`/`authorized_at`の依存を段階的に移行した。Luxonによる月期間の扱いも学んだ。

```text
DATE           2026-02-28                暦日、タイムゾーン変換しない
TIMESTAMPTZ    2026-03-01T04:00:00Z      世界の特定の瞬間
月条件          2026-02-01 <= posted_date < 2026-03-01
```

**WHY。** `[start, next)`は隣接期間が重複せず、月末の23:59:59.999などの精度問題を避ける。TIMESTAMPTZは元のタイムゾーン名をそのまま保持する型ではない。DATEを仮の時刻へ変換するなら、それは内部計算手段であって本物の取引時刻ではない。

<a id="c23"></a>
### C23. Financial Sign Convention / Normalization / Field Semantics

**問題。** 外部Providerとアプリで支出の符号が逆だと、DashboardやBudgetが反転する。

**実装。** `src/features/plaid/server/db.ts`の`toSyncPayload`で`const amount = -item.amount;`。BankOSでは支出が負、収入が正。例えばPlaidの支出25をBankOSでは-25、入金100を+100に統一。Categoryのkind/nameを`normalizeCategory`で決め、raw categoryも保存する。

**WHY。** Ingestion Boundaryで一度だけ正規化し、全画面が同じ意味を共有する。表示ごとに符号反転すると二重変換の危険がある。支出絶対値合計とnet（符号付き合計）は別。

**残件。** Refund、Transfer、credit card payment等は単純な正負だけで実質収入/支出を判定できない。Phase 4で金融意味論を定義する。

<a id="c24"></a>
### C24. Money Precision / Currency / Minor Units

**問題。** JavaScriptのNumberはIEEE 754倍精度で、多くの10進小数を正確に表せない。例：`0.1 + 0.2 !== 0.3`。またCAD 100とJPY 100は加算しても意味がない。

**BankOS。** DBの金融計算にはnumericを使用。Subscription入力では通貨のminor unitへ変換（CAD/USD ×100、JPY ×1の実装記録）し、負の支出・Safe Integer等を検証。複数通貨はgroup keyで分離した。

**限界。** numericに保存する前にNumberへ変換した値が丸められていれば、numericは元の精度を復元できない。整数minor unitにもSafe Integer上限がある。通貨ごとの小数桁・丸め・為替換算、Dashboard/Budgetの通貨別計算はPhase 4/5で確認する。すべての金額処理が既に正しいとはしない。

<a id="part-d"></a>
## D. 外部API・データ同期

<a id="c25"></a>
### C25. Plaid Link / Public Token / Access Token

**問題。** BankOSが銀行のログイン情報を直接収集・保存する設計は、情報管理の負担と危険が大きい。外部Providerの認証・許可フローとBankOS自身のAuthを分ける必要がある。

**実装と流れ。** Plaid LinkをBrowserで開くためのlink_tokenをServerが作成。ユーザーが接続を完了するとLink callbackでpublic_tokenを受け取る。BrowserはBankOSのexchange endpointへ送り、ServerがPlaidの`itemPublicTokenExchange`を呼び、access_tokenとitem_idを受け取る。access_tokenはServerからの金融API呼び出しに使い、Browserへ戻さない。

```text
Browser          BankOS Server            Plaid
  | POST link-token    |                    |
  |------------------->| linkTokenCreate    |
  |                    |------------------->|
  |<--- link_token ----|<-------------------|
  | Link UI / user consent ---------------->|
  |<-- public_token -----------------------|
  | POST exchange      |                    |
  |------------------->| exchange public    |
  |                    |------------------->|
  |                    |<-- access_token, item_id
  |                    | DB atomic initialization
  |<-- internal Item UUID ------------------|
```

**WHY。** public_tokenは交換用であり、access_tokenとは寿命・用途・公開範囲が異なる。Plaid側の銀行接続状態とBankOSのユーザーSessionも別。BankOSは常に自分のユーザーがそのItemを所有するかを確認する。Update Modeでは既存Itemのaccess_tokenをServerからPlaidに渡して再認証用link_tokenを作る（C52）。

<a id="c26"></a>
### C26. Provider Identity vs Local Identity / Adapter Boundary

**問題。** Plaid IDをそのまま内部の全処理のキーにするとProvider依存が広がり、User Scopeや別Provider追加時の意味が曖昧になる。

**BankOS。** 内部UUID（DB上のItem・Account・Transaction）とPlaid側の`item_id`、`account_id`、`transaction_id`を分ける。`commit_plaid_sync`は内部Item UUID・User IDで対象を絞り、Provider account IDから対応する内部Accountを検索する。対応行が存在しなければ例外で全体をrollbackする。`itemGet`の復旧確認でもDBから取得したProvider Item IDと応答のIDを照合する。

**HOW。** AdapterはProviderの型・符号・日付・カテゴリを内部契約に変換する。Application Domainは内部データの意味を利用する。Providerから来たIDを信頼して他Userの行へ結び付けない。

<a id="c27"></a>
### C27. Incremental Synchronization — 差分同期

**問題。** 全金融履歴を毎回取得・全削除・再保存すると、ネットワークとDB負荷が大きく、ユーザーの手動編集が消え、途中失敗で履歴が欠ける。

**BankOS。** Plaidの `/transactions/sync` から`added`、`modified`、`removed`を受け取り、以前の状態に差分を適用する。

```text
DB at cursor C0: [T1, T2]
Provider changes: added T3, modified T1, removed T2
DB at cursor C1: [T1', T3] （T2はsoft removedとして保持）
```

**WHY。** Delta Syncは変更されたものだけを処理する。外部の現実が変更される以上、取引はINSERT-onlyではない。訂正・取消・pending確定・Provider側の削除が発生する。ProviderとLocalの状態が同じ方向へ収束する（convergence）ことが目標。

**限界。** 差分の順序・再取得・異常時の契約に従う必要がある。全履歴が常に届くとは限らず、最新データがいつProviderで更新されたかも別問題。

<a id="c28"></a>
### C28. Cursor / Checkpoint / Cursor-last Invariant

**問題。** Providerに「どこまで処理したか」を伝えなければ、変更を重複取得するか取り逃す。

**HOW。** CursorはProviderが発行する不透明なtoken。文字列の大小で新旧を比較できない。初回はnullで取得し、その後`next_cursor`を使う。`C0 → C1`は金融データを反映したこととセットで記録するcheckpoint。

**BankOS。** `plaid_items.transactions_cursor`に最後に確定したCursorを保存。`sync.ts`のローカル変数cursorは取得中の進捗、DB cursorは永続化済み進捗。`commit_plaid_sync`にexpected cursorとnext cursorを渡し、全変更の適用後に更新する（C35）。

```text
危険：C0 → DB cursor=C1 → 書込み失敗 → 次回C1から → 取り逃し
安全：C0 → 差分取得 → [DB変更 + cursor=C1]を同時COMMIT
失敗：C0のまま → 次回同じ変更を再取得できる
```

Kafka consumer offset、CDC checkpoint、ログ処理の進捗保存にも同じ考え方がある。ただしBankOSがKafkaやCDCを導入したという意味ではない。

<a id="c29"></a>
### C29. Multi-page Fetch / has_more / Batch Boundary

**問題。** 1回のHTTP応答に全差分が入るとは限らない。途中のページだけ保存して最終cursorを進めると欠損する。

**実装。** `src/features/plaid/server/sync.ts` の `syncTransactions()` は`while (hasMore)`で`client.transactionsSync({ access_token, cursor })`を呼ぶ。`data.next_cursor`を次のrequestに使用し、各ページのadded/modified/removedをconcatして、`has_more === false`で全配列と最終cursorを返す。DBのcursorはこのループで更新しない。

```text
C0 --page1--> C1, has_more=true
C1 --page2--> C2, has_more=false
          ↓
merged change arrays + C2 → one fenced RPC
```

**Trade-off。** 全ページをメモリにまとめることで単純なAtomic Commitが可能になるが、巨大履歴ではメモリ・時間・Lease TTL・RPCサイズが問題になる。途中のmutationによるページ再取得、Providerの再試行契約、最大ページ/timeoutは今後強化対象。専用のページ再スタート処理が完成しているとは主張しない。

<a id="c30"></a>
### C30. Idempotency / Replay / Delivery Semantics

**問題。** Webhookの重複配信、再試行、タイムアウトによって同じProvider変更が複数回来る。毎回INSERTすると取引が重複する。

**HOW。** Idempotencyは同じ操作を複数回適用しても、定義した最終結果が1回適用した場合と同じになる性質。`balance += 10`は一般に非冪等、`balance = 110`は同じsnapshotに対して冪等。`updated_at`等が変わる場合もあるので、何を同一とみなすかを明確にする。

**BankOS。** 安定したProvider IDとUnique ConstraintによるUPSERT、`is_removed = true`のsoft removal、`initialize_plaid_item`のduplicate branch、pending referenceによるreplay抑止を導入。Cursor/Fenceで古いbatchを拒否するので、同じRPC引数の再送が常に成功するわけではない。

**重要。** Exactly-once deliveryを保証しているのではない。重複が起こり得る通信で、DBの変更を再適用に耐えるよう設計する。Idempotency Keyを使った永続的なrequest result ledgerやdurable deduplicationは今後の選択肢。

<a id="c31"></a>
### C31. UPSERT / Field Ownership / Manual Override

**問題。** 同じ取引を修正するたびに全列をProvider由来の値で上書きすると、ユーザーが選んだカテゴリやメモが消える。

**BankOS。** `commit_plaid_sync`はCategoryを `(user_id, kind, name)`、Transactionを `(plaid_item_id, plaid_transaction_id)` でUPSERT。Provider所有の金額、merchant、日付、pending、raw_category等を更新し、手動カテゴリを保持する。

```sql
-- 実SQLの核心（その他の列は省略）
ON CONFLICT (plaid_item_id, plaid_transaction_id)
DO UPDATE SET
  amount = EXCLUDED.amount,
  is_removed = false,
  category_id = CASE
    WHEN t.category_source = 'manual' THEN t.category_id
    ELSE EXCLUDED.category_id
  END,
  category_source = CASE
    WHEN t.category_source = 'manual' THEN 'manual'
    ELSE 'auto'
  END
```

**HOW。** `EXCLUDED`はINSERTしようとした新しい行、`t`は既存行。`category_source`は誰の判断を優先すべきかを記録するprovenance。通常UPSERTでnoteを更新対象に含めない。

**WHY。** DB rowのすべてが同じ情報源に属するわけではない。Source of Truthを列単位で決める。手動カテゴリの関連所有者整合性についてはC21。

<a id="c32"></a>
### C32. Soft Delete / Tombstone / Removal Semantics

**問題。** Providerからremovedが届くたびに物理DELETEすると、履歴、note、関連情報が失われる。古いイベントのreplayで同じ取引が復活することもある。

**BankOS。** `is_removed = true` を使う。通常のTransaction List・集計・Subscriptionでは不要なremoved行を除外する。`commit_plaid_sync`はowner/item/provider IDで対象を絞り、unknown/already removedに対する0行更新を許容。通常のadded/modifiedは行を再度有効にできるため、pending supersessionには追加の明示的参照が必要となった（C47–49）。

**WHY。** 「削除済みである」という情報もデータである。Soft deleteは監査・replay処理に有用だが、保持期間、個人データ削除要請、Index、全QueryでのFilterが課題。永久保存が常に正しいわけではない。

<a id="part-e"></a>
## E. Transaction・Concurrency・Fencing

<a id="c33"></a>
### C33. Race Condition / Lost Update / Concurrent Workers

**問題。** 手動同期とWebhook同期が同時に同じItemへアクセスできる。単一JavaScriptプロセスでもawaitで他処理が進み、Vercelでは別プロセスからも実行される。

```text
時刻  Worker A                         Worker B
 t1   DB cursor = C0 を読む
 t2                                    DB cursor = C0 を読む
 t3   Plaid取得、時間がかかる
 t4                                    Plaid取得、結果を保存
 t5                                    cursor = C2
 t6   古い結果を保存、cursor = C1
```

最終状態は実行の順序次第で異なる。AがBの新しい結果を上書きすればlost update。ここでC1/C2は説明用の名前であり、実cursorを大小比較できるわけではない。

**BankOSでの対策。** Item単位のDB Leaseで同時に通常処理を進めるWorkerを抑制し、DB commit時のFencingで期限切れWorkerを拒否する。さらに関連書き込みとcursor更新をAtomic RPCへまとめた。UIの二重クリック防止だけでは解決できない。

**学び。** Race conditionは単に「同時アクセスがある」ことではなく、正しさが実行タイミングに依存すること。問題を理解するには操作をread / compute / writeへ分解し、interleaving（交互実行）を描く。

<a id="c34"></a>
### C34. ACID / Atomicity / Transaction / Partial Commit

**問題。** 旧実装はCategory、Transaction、Cursor等を複数PostgREST Requestで書いた。各HTTP Requestが個別にcommitすると、途中失敗で一部だけが保存される。

```text
旧方式：
HTTP 1: category INSERT → COMMIT
HTTP 2: transaction UPSERT → COMMIT
HTTP 3: removed UPDATE → ERROR
HTTP 4: cursor UPDATE は未実行
```

Atomicityは同じトランザクション内の変更が全て確定するか全て取り消される性質。Consistencyは制約や業務Invariantを維持すること、Isolationは並行処理間の見え方・競合制御、Durabilityは確定した変更が所定の障害条件下でも残る性質。ACIDを使えば業務ルールが自動的に正しくなるわけではない。

**BankOS。** Phase 3.1で `commit_plaid_sync()` をPostgreSQL Functionとして実装。Category作成、Transaction upsert、removed処理、cursor・成功状態更新を単一RPC request内のDBトランザクションで実行する。例外がrequestの外まで伝播すればDB変更はrollbackされる。

**境界。** PlaidへのHTTP通信、Lease取得・解放、Account Snapshot RPC、Failure Recording RPCは同じTransactionではない。銀行接続から同期のすべてを一つの原子的な処理にしたとは言えない。

<a id="c35"></a>
### C35. RPC / Server-side SQL / Atomic Cursor Advancement

**目的。** TypeScriptから複数SQL処理を一つのDB transactionにまとめ、外部Providerの取得結果と進捗を一貫して確定する。

**実装。** `supabase/migrations/20261113130431_plaid_sync_atomic_commit.sql`。後にP32-POSTEDでFunctionを置換。`src/features/plaid/server/db.ts`の`persistSyncResult()`が正規化したJSON配列を `.rpc("commit_plaid_sync", {...})` で送る。PostgRESTがFunctionをSQL request transaction内で呼び出す。PL/pgSQLのFunctionは通常、自分で独立したCOMMITを発行するものではない。

```text
persistSyncResult(userId, itemUuid, token, C0, C1, added, modified, removed)
  └─ commit_plaid_sync(...)
       1. 引数・JSON形式検証
       2. Item rowをFOR UPDATE
       3. owner / token / expiry / expected cursor / revoked検証
       4. Account解決、Category upsert、Transaction upsert
       5. Soft removal、pending reconciliation
       6. cursor=C1, status=active, last_sync_status=succeeded
       7. 更新行数が1件か確認
  └─ 成功ならDB transaction確定 / 未処理例外ならrollback
```

**WHY。** Cursor-lastだけをApplicationの最後のHTTP Callとして実装しても完全なatomicityはない。最後のSQLと先行変更を同一トランザクションに入れる。入力検証をDB側でも行うことで、TypeScript以外のcallerが存在しても不正データを確定しにくくする。

<a id="c36"></a>
### C36. MVCC / Read Committed / Row-level Lock

**問題。** Transactionを使っただけでは、2つのTransactionが古い状態を読み、同じ行を更新する競合をすべて防げない。

**一般原理。** PostgreSQLはMVCC（Multi-Version Concurrency Control）により行のversionとsnapshotを管理する。既定のRead Committedでは各statementが開始時点で確定済みのデータを基準に読み取る。通常SELECTが見た値は、その後の書込み時まで同じとは限らない。競合するUPDATEやSELECT FOR UPDATEは対象行のロックを待ち、Read Committedでは更新済み行について条件が再評価され得る。

**BankOS。** `commit_plaid_sync`、`commit_plaid_accounts`、`record_plaid_sync_failure` が最初に対象Itemを `SELECT ... FOR UPDATE` し、そのロック下で現在のtoken/cursor/statusを読む。Lease取得も同じItem行へのUPDATEなので競合する。ロックをTransaction終了まで保持し、検証直後の別WorkerによるLease変更を防ぐ。

```text
Session A: BEGIN; SELECT item FOR UPDATE; ...
Session B: UPDATE same item ...;  -- Aが確定/rollbackするまで待機
Session A: COMMIT;
Session B: 最新の行に基づいてWHERE条件を評価して続行
```

**限界。** 行ロックは行の存在しない範囲を一般的に保護するわけではない。新規INSERT競合にはUnique Constraint等が必要。Serializableはより強い隔離だがabort/retry設計が必要で、BankOSの既定がSerializableになったわけではない。

<a id="c37"></a>
### C37. Lease / TTL / Ownership Token

**問題。** 外部APIをawaitしている間ずっとDB row lock/transactionを保持すると、ConnectionとLockを長時間占有する。一方、単なるboolean lockではWorkerのクラッシュ時に永久にロックが残る。

**BankOS。** `plaid_items.sync_lock_token`（UUID）と`sync_lock_expires_at`（TIMESTAMPTZ）を導入。`aquireSyncLease()`（実際の既存スペル）は`crypto.randomUUID()`でTokenを作り、アプリ時刻から5分の有効期限を計算。所有者とItemを絞り、期限NULLまたは期限切れの行だけUPDATEする。`RETURNING`相当の`.select(...).maybeSingle()`で取得結果とcursorを得る。

```sql
-- 模式SQL。実装はSupabase query builderで条件を組み立てる。
UPDATE public.plaid_items
SET sync_lock_token = :new_token, sync_lock_expires_at = :expires
WHERE id = :item_id AND user_id = :user_id
  AND status <> 'revoked' -- P32-WEBHOOK作業版で追加
  AND (sync_lock_expires_at IS NULL OR sync_lock_expires_at < :now)
RETURNING transactions_cursor, status, last_sync_error, plaid_item_id;
```

**HOW。** 二つのWorkerが同じ行をUPDATEしようとするとDBのロックで直列化される。先行者が有効期限を更新すれば、後行者は条件を満たさず0行になる。0行は取得失敗（現行Workerではbusy扱い）。例外はDB障害として区別する。

**WHY TTL。** Workerがクラッシュしてfinallyが実行されなくても、期限後に新しいWorkerが回復できる。5分は固定の設計値であり、全処理がその時間以内に必ず完了する保証ではない。Heartbeat/Renewal、DB時刻による取得、原因別結果は改善候補。

<a id="c38"></a>
### C38. Why Lease Alone Is Insufficient — 期限切れWorkerの問題

**問題。** Leaseの期限はWorkerを停止させない。Worker Aがまだ動作していても時間が経てばBが次のLeaseを取得できる。

```text
A: Lease token=A, TTL=5min を取得 ── 外部API待ち ────────── 古い結果を持って戻る
                                  期限切れ
B:                                Lease token=B取得 → 新しい結果を保存
```

Aは「自分は以前Leaseを取得した」という事実を持つが、「今も書いてよい」ことは保証されない。単なるlock/TTLだけではAの古い書込みを拒否できない。

**BankOSで学んだこと。** LeaseはWorker実行を抑制するための期限付き所有権。Fencingは保護対象のResourceが書込み時に所有権を再検証する仕組み。二つは別の責任を持つ。

<a id="c39"></a>
### C39. Fencing / Compare-and-Set / Expected Cursor

**解決。** Workerが書き込む際に、取得したtoken・cursorをDBへ渡し、DBが現在の値と照合する。正しいFenceを持つ者だけに変更を許可する。

```sql
-- 実際のRPCの主要な検証（commit_plaid_accountsの形）
SELECT i.transactions_cursor, i.sync_lock_token,
       i.sync_lock_expires_at, i.status
INTO v_cursor, v_token, v_expiry, v_item_status
FROM public.plaid_items AS i
WHERE i.id = p_item_id AND i.user_id = p_user_id
FOR UPDATE;

IF v_token IS DISTINCT FROM p_lease_token
   OR v_expiry IS NULL
   OR v_expiry <= clock_timestamp()
   OR v_cursor IS DISTINCT FROM p_expected_cursor
   OR v_item_status = 'revoked'
THEN
  RETURN false;
END IF;
```

**実行例。** Aが持つtokenはA、DBはB。`v_token IS DISTINCT FROM p_lease_token`がtrueになり、Aは変更を行わず拒否される。仮にtoken一致でも期限切れなら拒否、cursorが異なれば異なる出発点の結果を適用しない。

**WHY `IS DISTINCT FROM`。** `NULL = NULL` はSQLでtrueではなくUNKNOWN。初期CursorがNULLの時にも同じ値として扱う必要があるため、NULL-safeな比較を使用する。

**用語の精密さ。** BankOSのUUIDは所有権tokenで、増加する数値ではない。同じPostgreSQLで現在tokenと一致するかを原子的に検証するため、ここでFencingとして働く。別の分散Storageへ送る場合に使うmonotonic fencing tokenと同じ性質をUUID単体が持つわけではない。Compare-and-Setに近い考え方だが、複数列・row lockで強制している。

<a id="c40"></a>
### C40. Time Semantics / clock_timestamp() / Lock Wait

**問題。** SQL Transaction開始時に期限内でも、行ロックを待っている間にLeaseが失効する可能性がある。

**HOW。** PostgreSQLの`now()`/`transaction_timestamp()`は現在Transactionの開始時刻で固定される。`clock_timestamp()`は呼び出した時点の実時間を返す。待機後の期限検査に開始時刻を使うと、現在は期限切れなのに有効と判定する危険がある。

```text
10:00:00 BのTransaction開始（expiry=10:00:05）
10:00:01 BがFOR UPDATEで待機
10:00:07 AがLockを解放
10:00:07 Bが検証：now()は10:00:00、clock_timestamp()は10:00:07
```

**BankOS。** fenced RPCでは`SELECT ... FOR UPDATE`後に`v_expiry <= clock_timestamp()`を確認。アプリのLease取得時刻はJSのDateなのでDBとのClock Skewは残り得る。ロック下での有効性検査以降に期限が過ぎても、同じItem行への新規Lease取得は当該Transaction終了まで待つ。これは期限前に外部APIを終了させる仕組みではない。

**検証。** 独立したSessionで本当にロック待機したことを確認し、期限後に解放して拒否されるか試す。WEBHOOKの最新Migrationについてはこれから実DB検証。

<a id="c41"></a>
### C41. Safe Unlock / finally / Ownership-scoped Cleanup

**問題。** Aが期限切れになりBがLeaseを取得したあと、Aのfinallyが単に`sync_lock_token = NULL`とするとBのLeaseを解除してしまう。

**BankOS。** `unlockLease()`はItem ID、User IDに加えて元のtokenでUPDATEを絞る。

```sql
UPDATE public.plaid_items
SET sync_lock_token = NULL, sync_lock_expires_at = NULL
WHERE id = :item AND user_id = :user AND sync_lock_token = :original_token;
```

BのtokenはAと一致しないので0行となる。`syncPlaidItem`は取得済みLeaseに対してfinallyでこの解放を試み、失敗しても元の同期結果を覆さないようにcatchする。

**WHY。** 解放にも所有権が必要。Lease取得、成功更新、失敗更新、解放のうち一箇所でもFenceを外すと全体の保証が弱くなる。クラッシュなどfinallyが実行されない場合はTTLが回復手段になる。

<a id="c42"></a>
### C42. Commit Outcome Unknown / Network Ambiguity / Retry Safety

**問題。** RPCがタイムアウトしたとき、DBはrollbackしたのか、それともcommitしてからresponseだけ失われたのか、Clientからは区別できないことがある。

```text
ケース1: Worker → DB [ERROR / ROLLBACK] → error response
ケース2: Worker → DB [COMMIT成功] → × response lost
ケース3: Worker → × request lost → DB未実行
```

ケース2と3は同じ通信例外に見える可能性がある。ケース2で「同期失敗」を別の無条件UPDATEで記録すると、成功状態を上書きしてしまう。cursorが変わらない成功もあり、cursor一致だけでrollbackを判定できない。

**BankOS。** `db.ts`の`SyncCommitUnconfirmedError`、Account側の`AccountCommitUnconfirmedError`、`rpcCommitOutcome.ts`の`isConfirmedCommitRejection`を導入。レビュー済みのSQLSTATEとHTTP status mappingのみを確定したDB拒否と扱い、通信失敗・未知コード・壊れた応答・Gateway等はunknownとして扱う。`commit_plaid_sync`のRPCでは `.retry(false)` を明示する。再送したRPCが古いcursorで拒否されても、最初のRPCがrollbackした証拠にはならないからである。

**Worker。** unknown commitを通常のfailure recordingに流さず`SyncFailureError(..., "failed", ...)`として伝播。UIは結果が未確定であることを伝え、再確認や安全な同期へ誘導する設計を取る。金融データを推測で削除しない。

**一般原理。** 分散システムで「処理が失敗した」と「結果を観測できなかった」を分ける。真の結果確認にはoperation IDとdurable result ledger等が有用（今後の設計であり現行実装ではない）。

<a id="c43"></a>
### C43. Stale Failure Recording — P32-STALE

**問題。** 成功commitにFenceがあっても、catchで実行する`recordSyncFailure`がuser/item条件だけなら古いWorkerが新しい正常状態をfailed/errorへ戻せる。

```text
A: Lease A取得 → APIで失敗
B: Aの期限切れ後にLease B取得 → 同期成功
A: catchから遅れてlast_sync_error=ITEM_LOGIN_REQUIREDを書込む
結果: 正常なItemが誤って再認証要求になる
```

**実装。** 20261125180944 `fence_plaid_sync_failure.sql`で `record_plaid_sync_failure(p_user_id, p_item_id, p_lease_token, p_expected_cursor, p_error_code, p_requires_update)` を導入。ItemをFOR UPDATEし、token・expiry・expected cursor・revokedを検証。正当な場合に`last_sync_status='failed'`、`last_sync_error`、必要なら`status='error'`を更新する。戻り値booleanで更新成立を表す。

**Workerの分類。** `recorded`（DBで書込み成立）、`skipped`（Fence拒否）、`failed`（記録不明・失敗）。`SyncFailureError`はoriginalErrorとrecordingStatus、Account Refresh Statusを運ぶ。skippedのとき古いログインエラーをユーザーに確定的に通知しない。unknown commitを別に扱うのもC42と同じ理由。

**検証。** 過去に期限切れA→B成功→A拒否、post-commit例外安全などの検証を実施。P32-WEBHOOKではこのFunctionをさらに変更し、ログイン要求状態のsticky化を行う（C51）。

<a id="part-f"></a>
## F. Account Snapshot・初期化・Pending Reconciliation

<a id="c44"></a>
### C44. Snapshot vs Delta / Account Lifecycle

**問題。** Transaction APIは差分を返すが、Account APIはある時点の口座一覧・残高を返す。両者の更新意味論は異なる。

**BankOS。** `fetchPlaidAccounts`でPlaidのAccount情報を取得し、`persistPlaidAccounts`でsnapshotを反映。現れた口座をUPSERTし`is_active=true`、今回の一覧に含まれない同一ItemのProvider口座を`is_active=false`にする。`balance_as_of`にsnapshot時刻を保持する。

**WHY。** 口座を物理DELETEすると取引との関係・履歴を失う。missing accountを単に無視すればもう利用できない口座をactiveと表示する。snapshotとして完全な一覧が得られたことが前提であり、空配列や失敗応答を「全口座消滅」と解釈してはいけない。

<a id="c45"></a>
### C45. Fenced Account Persistence / Atomic Snapshot — P32-ACCOUNTS

**問題。** Transaction commitのFenceだけを強化しても、Account Refreshが別の無条件UPSERTなら、AがBの新しい残高を上書きできる。upsertとmissing口座のdeactivationを別Requestにすると部分更新も起こる。

**実装。** 20261126121701 `fence_plaid_accounts.sql`で`commit_plaid_accounts(uuid, uuid, uuid, text, jsonb, timestamptz)`を導入。`syncPlaidItem`が同じLease Tokenと取得時cursorを渡す。RPCの実処理：

1. 引数・非空JSON arrayを検証し、各口座のID・name・type・currency等を確認。
2. Provider account IDの重複をGROUP BY/HAVINGで拒否。
3. Item行をFOR UPDATEし、owner、token、expiry、cursor、revokedを検証。
4. `jsonb_to_recordset`でJSON配列をSQL行集合へ変換し、口座をbulk UPSERT。
5. `GET DIAGNOSTICS ... ROW_COUNT`で入力件数と実更新件数を照合。
6. 同じUser/Itemの、一覧に存在しない既存Provider口座を`NOT EXISTS`条件でinactive化。
7. trueを返す。Fence不成立ならfalse、SQL例外ならrollback。

**HOW。** 口座のUPSERTとinactive化は1つのDB Transaction。途中で例外が起きれば前半の更新も確定しない。`WHERE target.user_id = p_user_id`と件数照合で競合・異常な所有関係を無視して成功扱いしない。

**限界。** snapshot RPCとtransaction RPCは独立。Accountが成功した後に取引が失敗することはあり、UIもそれを伝える。`balance_as_of`はBankOSの取得時点の記録であり、銀行の全ての残高の実時刻を保証するものではない。

<a id="c46"></a>
### C46. Atomic Initialization / Duplicate Connect / Compensation

**問題。** 最初の銀行接続時、Item行の作成→secret保存→account保存を独立HTTP Requestで行うと、途中失敗でItemだけ存在する壊れた接続が残る。初期実装では補償削除で回復を試みたが、補償自身が失敗することもある。

**実装の進化。** 20261126154256 `initialize_plaid_item.sql`。外部のpublic_token交換・account fetchをServerが終えた後、DB初期化を1つのRPCへまとめた。

```text
initialize_plaid_item(...)
 ├─ Item INSERT + initial UUID lease (5 min)
 │   ON CONFLICT (plaid_item_id) DO NOTHING RETURNING id
 ├─ duplicateの場合: 同一user、非revoked、secret/口座の存在を確認
 │   正常な既存接続なら {status: already_connected}
 │   その他は例外
 ├─ plaid_item_secrets INSERT
 ├─ commit_plaid_accounts(... initial token, expected cursor NULL ...)
 ├─ initial leaseをtoken付きUPDATEで解放
 └─ {status: created, item_id: internal_uuid}
```

**WHY。** Function内から別Functionを呼んでも独立commitにはならない。呼び出し元のTransactionの一部なので口座保存やLease解放が失敗すれば、Item/secretもrollbackされる。Unique Constraintで並行する初期化をDBが調停し、既存接続を壊さない。

**限界。** Plaid側のItem作成はDB Transactionの外。BankOS DBがrollbackしてもPlaid側の操作を自動的に取り消せない。応答不明時に推測で既存ItemをDELETEしない。外部システムをまたぐ補償・reconciliationは別問題（Sagaに関連する一般原理）。

<a id="c47"></a>
### C47. Pending-to-Posted Reconciliation — 同じ支払いが別IDになる

**問題。** カード決済などは保留（pending）から確定（posted）になる際に、Provider取引IDが変わる場合がある。同じ支払いを二つの独立取引として表示すると二重計上、pending行を単に削除するとユーザー編集情報が失われる。

```text
P: provider_id=pending-123, pending=true, amount=-20, manual category=Food
Q: provider_id=posted-789,  pending=false, amount=-22,
   pending_transaction_id=pending-123
```

**BankOS。** P32-POSTED、20261128145051 `reconcile_plaid_posted_transactions.sql`。`db.ts`のpayloadに`pending_transaction_id`を含め、DBに`plaid_pending_transaction_id`と`plaid_pending_reconciled_at`を追加。Providerが明示した参照だけを使い、日付・merchant・金額の類似度による曖昧な推測は行わない。関連付けは同じowner/item/accountか、元がpendingで先がpostedかを検査する。

**WHY。** 金額やmerchantが似ていても別々の支払いは存在する。誤った結合は独立した支払いを隠すため、関係を確定できないものは推測で消さない。後からpendingが届く場合は参照を保存して待つ。参照のない過去データのbackfillは未実装。

<a id="c48"></a>
### C48. Order-independent Reconciliation / One-shot Metadata Transfer

**問題。** added、modified、removedの順序やbatchが異なると、先にpendingを見つけられない、または同じnoteを繰り返しコピーしてユーザーが消した内容を復元してしまう。

**実装（実SQLの動作）。** `commit_plaid_sync`を置き換え、touchされたProvider ID・incoming reference・既存のreferenceから`v_keys`を構築。関連TransactionをUUID順にFOR UPDATEし、addedとmodifiedを処理、removedをsoft removeした後、関係をreconcileする。

- 複数posted行が同じpendingを参照する場合（removed successorを含む）は例外でbatchをrollback。
- 元pendingがまだ存在しない場合は処理を保留。
- 既存のreferenceは`COALESCE`で維持し、変更された不整合referenceを拒否。
- postedの`category_source`がmanualでなければpendingのmanual categoryを引き継ぐ。Categoryが非NULLなら同じ所有者をFOR SHAREで検証。
- noteは今回新規挿入したsuccessorのNULL noteにのみコピーする。既存NULL/空文字はユーザーが意図的に消した可能性がある。
- 初回reconcile時に`plaid_pending_reconciled_at`を記録し、その後はメタデータ移行を繰り返さない。

**例。** 初回移行後、ユーザーがpostedのnoteを消す。Plaidが後日同じ変更を再送してもmarkerが存在するためnoteの復元は起きない。Field ownership（C31）とone-shot effectの組み合わせ。

<a id="c49"></a>
### C49. Replay Suppression / Immutable Reference / Lock Ordering

**問題。** pendingを一度soft removeしても、古いaddedが再送されると通常のUPSERTで`is_removed=false`になる。posted自体がremovedになった後であっても、pendingを復活させるべきとは限らない。

**BankOS。** persisted successor referenceをtombstoneとして扱う。`v_keys`に関連IDを含めることで、古いpendingの再出現にも対応する。Reconciliationの最後に関係が確認できたpendingを再びremovedにする。successorがremovedでも参照を維持する。Generic soft removalと明示的なsupersessionを区別する。

**Lock ordering。** 同じItemのProvider書込みはItem lockで直列化される。さらにmanual metadataを読む前に関連TransactionをUUID順にロックする。複数行を一貫した順序で取るとAがX→Y、BがY→Xを待つ循環を減らせる。ただし異なる処理全体のlock順序が一致しなければdeadlockは完全には消えない。

**検証状況。** P32-POSTEDリリース時の全体513件PASS、Hosted確認19/19、Production smoke test報告あり。実Plaidが生成するPending-to-Posted E2Eは未検証。曖昧な関係でfail closedすることで処理が止まる可能性もあり、将来はdurable retry/調査導線が必要。

<a id="part-g"></a>
## G. Failure Handling・Webhook・Security

<a id="c50"></a>
### C50. Error Taxonomy / Failure Isolation / HTTP Semantics

**問題。** すべてのErrorを500と返して再試行させると、再認証が必要な場合も、競合中も、結果不明でも同じ扱いになる。一括同期で1件失敗しただけで全Itemを中断すると他の正常口座が更新されない。

**BankOS。** `SyncFailureError`でoriginalError、recordingStatus、accountRefreshStatusを保持し、各Routeは結果を変換する。`sync-all`はItemごとに結果を集計して次のItemへ進む。エラー優先順位は`SYNC_FAILED > ITEM_LOGIN_REQUIRED > SYNC_SUPERSEDED`、busy件数と成功件数も区別する。完全な成功と部分成功を混同しない。

| 結果 | 代表的な扱い | WHY |
|---|---|---|
| busy | ユーザーAPI 409 / Webhook 429 | 競合中、あとで試す |
| superseded | ユーザーAPI 409 / Webhook 429 | 古いWorkerの結果を確定できない |
| login required（記録済み） | ユーザーAPI 409 / Webhook 200 ack | 人の再認証が必要 |
| DB/通信失敗・未確認 | 500等 | 成功と断言できない |
| unknown/revoked Item webhook | 200 ignored | 既知の対象なし、または処理禁止 |

**検証。** Unit/Routeテストで既存Response Contract、failure recordingの重複禁止、account refresh outcome、集計優先順位を確認。P32-ISOLATION全体の完了とは区別する。

<a id="c51"></a>
### C51. Item State Machine / Sticky Login Required — P32-WEBHOOK

**問題。** `last_sync_error`を毎回最新のErrorで上書きすると、再認証が必要なItemが一時的なtimeoutで`SYNC_FAILED`になり、UIが再認証導線を出せなくなる。`status`と`last_sync_error`を組み合わせて復旧要否を判断する現行UIでは重要。

**三つの軸。** `plaid_items.status`（active/error/revoked）は接続状態、`last_sync_status`（never_synced/failed/succeeded）は同期履歴、`last_sync_error`は失敗理由。接続が復旧してもまだ金融同期していない場合は、接続activeとlast sync failedが同時に成立し得る。

```mermaid
stateDiagram-v2
  [*] --> active
  active --> error: ITEM_LOGIN_REQUIRED
  error --> error: 一時的失敗・未復旧
  error --> active: LOGIN_REPAIRED または確認後の同期commit
  active --> revoked: USER_PERMISSION_REVOKED
  error --> revoked: USER_PERMISSION_REVOKED
```

**新規Migration（進行中）。** 20261128201742 `preserve_plaid_login_required_state.sql`で`record_plaid_sync_failure`を`CREATE OR REPLACE`。

```sql
last_sync_error = CASE
  WHEN i.status = 'error' AND i.last_sync_error = 'ITEM_LOGIN_REQUIRED'
  THEN i.last_sync_error
  ELSE p_error_code
END
```

既存Fence・ACLを維持し、通常の一時的失敗でlogin markerを消さない。例：error / ITEM_LOGIN_REQUIRED → timeout → error / ITEM_LOGIN_REQUIRED。成功RPCはactive / succeeded / NULLへ戻す。

**Trade-off。** sticky errorを保持すると、DBのlast_sync_errorが最新の技術的失敗理由を常に表すわけではない。将来connection_errorとlast attempt errorを別列にする設計が考えられる。現時点は最小のSchema変更を選んだ。新Migrationは専用DB検証待ちで、通常Local/Hostedに適用していない。

<a id="c52"></a>
### C52. Recovery Check / State Transition / Lease Invalidation

**問題。** error ItemをLease取得不可にすると、Plaid Linkでユーザーが再認証した後も同期できず復旧不能になる。逆に状態を確かめず成功commitでactiveへ戻すと、まだ認証が必要なItemを正常と誤認する。古いWorkerが再認証後にlogin errorを書き込むことも防ぎたい。

**BankOSの最新作業版。** `syncLease.ts`は取得したItemのstatus/last_sync_error/provider Item IDを返す。`syncPlaidItem.ts`はloginRequiredのときだけPlaid `itemGet()`を呼び、次を確認する。

```ts
// 実装を短く示した模式コード
if (lease.loginRequired) {
  const response = await plaidClient.itemGet({ access_token: accessToken });
  const item = response?.data?.item;
  if (!item || typeof item.item_id !== "string" || item.item_id !== lease.providerItemId)
    throw new Error("Invalid recovery response");
  if (item.error?.error_code === "ITEM_LOGIN_REQUIRED")
    throw new ItemStillRequiresLoginError();
  if (item.error !== null) throw new Error("Recovery unconfirmed");
}
```

通常Itemは余分なAPI callをしない。復旧が確認できた場合だけAccount/Transaction取得へ進む。HTTP成功でitem内にlogin errorがある場合、内部の専用Errorを使い、fenced failure recordingがtrueを返して初めて`{status:"login_required"}`を返す。false/例外はskipped/failed扱い。HTTP-levelのPlaid login errorは従来の分類経路。

**Webhook state transition。** `recordItemError`のERROR、USER_PERMISSION_REVOKED、LOGIN_REPAIREDの条件付きUPDATEにtoken/expiryのNULL化を含める。LOGIN_REPAIREDはerror + ITEM_LOGIN_REQUIREDの場合だけactiveへ。revokedを再活性化しない。状態変更とLease無効化を同じUPDATEにするので、古いWorkerは元tokenでcommitできなくなる。Update Link Token Routeも観測したrevokedをsecret取得前に拒否する。

**限界。** Provider確認と後のDB commitは同一原子操作ではない。古いLOGIN_REPAIREDの順不同配信、WebHookのlookupと別処理間の競合、revoked/missing/busyの0行判定、Update Link発行のTOCTOU、無効化で止めた同期のdurable retryは残課題。577件のMock系検証はPASS、実DB/HTTP/Plaid E2E待ち。

<a id="c53"></a>
### C53. Server-only / Secrets / Least Privilege

**問題。** Plaid access_token、client secret、Supabase service_role等がBrowser bundleに入ると、利用者が管理者操作・金融API操作を行える危険がある。

**BankOS。** Plaid Serverモジュール、Service Role Client等に`import "server-only"`を置き、Client Componentへの誤importをbuildで防ぐ。秘密情報はServerの環境変数と`plaid_item_secrets`に置き、必要なServer処理だけが取得する。`NEXT_PUBLIC_`とServer専用envの境界を学んだ。Ownershipを確認してから高権限Clientを作成/使用するRoute設計へ移行。

**HOW。** Server-onlyはNext.jsのmodule boundaryを守る仕組みで、暗号化や認可そのものではない。Serverがsecretをresponse/logに含めたら漏洩する。Access TokenのDB保存分離はアクセス範囲を縮小するが、アプリケーションレベル暗号化を実装したことを意味しない。

**検証。** Server boundary tests、Build時bundle検査、credential leakage test、Git公開範囲の整理、過去のkey rotationの記録。実鍵はドキュメントへ書かない。最小権限は「必要な操作に必要な主体・列・環境だけを許可する」こと。

<a id="c54"></a>
### C54. RPC ACL / SECURITY INVOKER / search_path / SQL Injection

**問題。** PostgreSQL Functionはデフォルト権限の設定によって広いroleから呼べる場合がある。RLSを bypassする機能や危険なSQLを公開したらApplicationの認可を迂回できる。

**BankOS。** 金融書き込みRPCは`SECURITY INVOKER`、`VOLATILE`、`SET search_path = ''`を採用し、`public.table`等を明示する。`REVOKE ALL ... FROM PUBLIC, anon, authenticated`と`GRANT EXECUTE ... TO service_role`で実行主体を限定。

```sql
REVOKE ALL ON FUNCTION public.record_plaid_sync_failure(
  uuid, uuid, uuid, text, text, boolean
) FROM PUBLIC, anon, authenticated;
GRANT EXECUTE ON FUNCTION public.record_plaid_sync_failure(
  uuid, uuid, uuid, text, text, boolean
) TO service_role;
```

**WHY。** INVOKERは呼出Roleの権限で実行。DEFINERは所有者権限で動作し、必要な場合に使うが権限昇格の危険がある。`search_path`を固定しschema修飾することで意図しない同名object参照を避ける。VOLATILEは副作用を持つFunctionの正しい宣言で、単独でatomicityを提供しない。

**一般原理。** SQL文字列を入力値で連結せず、RPCのtyped parameterとquery builderを用いる。EXECUTE権限とtable権限は別なので、実際のroleで呼べるか・他人の行にアクセスできないか検証する。

<a id="c55"></a>
### C55. CSRF / Origin Check / Trust Boundary

**問題。** Browserは条件を満たすとCookieを送るため、攻撃者サイトからユーザーの認証を利用した操作が試みられる。CORSは主としてBrowserからのresponse読み取り等を制限する仕組みで、すべてのcross-origin送信を防ぐ認可機構ではない。

**BankOS。** Phase 1でSame-origin/Origin validationを導入した記録。通常のユーザー書き込み経路ではOriginを検証し、Cookie/認証/ownershipと組み合わせる。Webhookは外部machineから来るためユーザーCookieとsame-originを前提にせず、別の署名検証を用いる（C56）。

**一般原理。** SameSite Cookie、Origin/Referer、CSRF tokenはそれぞれ役割が異なる。Server Actionsやframeworkの既定対策だけに依存せず、実際にrouteの外部呼び出しで何が強制されるか確認する。個々のOrigin例外やProxy環境の設定はソースを確認すること。

<a id="c56"></a>
### C56. Webhook Signature / JWT / ES256 / JWK / SHA-256

**問題。** `/api/plaid/webhook`は外部から到達できる。bodyの`item_id`やwebhook_codeを信じてDBを書き換えると、偽イベントで口座を壊される。

**実装。** `src/app/api/plaid/webhook/verifyWebhooks.ts`（8201e32の実ソース）。まずrawBodyと`Plaid-Verification` headerを取得し、JWT headerをdecodeして`alg === ES256`と`kid`を要求。Plaidの`webhookVerificationKeyGet`で公開鍵JWKを取得、`jose.importJWK`、`jwtVerify`で署名と`maxTokenAge: "5 min"`を検証。payloadの`request_body_sha256`とraw bodyのSHA-256を比較。`timingSafeEqual`を同じ長さのBuffer同士に用いる。不一致・例外・headerなしはfalse。

```text
Plaid: private keyでJWT署名（body hashをpayloadに含める）
BankOS: kid→Plaid公開鍵→署名検証→受信raw bodyのhashと照合
                                ↓ valid の場合のみイベント処理
```

**WHY。** Decodeは署名検証ではない。SHA-256だけなら攻撃者も計算できるが、署名済みJWT内のhashと照合することでbodyと信頼できる署名を結び付ける。JSONをparseして再serializeすると空白等のbyte表現が変わるため、受信raw bodyを使用する。HTTPSは通信路保護、Webhook署名はメッセージの送信者・完全性確認であり別の層。

**残件。** 現ソースはprocess内MapにJWKをcacheする。key expiry/rotation、hashの厳密なhex形式・長さ、future iat、payload schema、replay/重複/順序逆転等はP32-SIGNATUREの確認対象。署名が有効でもイベントが最新とは限らない。

<a id="c57"></a>
### C57. Sanitized Structured Logging / Error Boundary

**問題。** `console.error(error)`でAxios/Plaidのerror objectを丸ごと出すと、Request Header、access_token、raw金融データ、DBの詳細がログに含まれ得る。逆に何も記録しなければ障害調査できない。

**実装。** `src/features/plaid/server/errors.ts`の`getPlaidError`と`logPlaidError`はレビュー済みのoperation名、error code、必要なHTTP statusをallowlistで抽出。例外は`cause`として内部に保持しても、生のpayloadを外に出さない。`withPlaidErrorBoundary`が予期せぬ例外を安全なHTTP responseへ変換。Recoveryで`check_item_status`をoperationに追加。

```json
{"event":"plaid_operation_failed","operation":"check_item_status","code":"ETIMEDOUT"}
```

**WHY。** Blacklistで危険な文字列を一つずつ消すと新しいフィールドを見落とす。Allowlistなら意図的に許可した情報だけが出る。構造化ログは検索・集計にも適する。ログ出力自身がthrowして本来の結果を隠さないこともテストした。

**検証。** Synthetic secret sentinelをProvider/DB errorへ混ぜ、logs/responseに出ないことを確認。静的scanも実施したが、未知の全秘密の非露出を数学的に保証するものではない。

<a id="c58"></a>
### C58. TOCTOU / Fail Closed / Guarded Update

**問題。** Time Of Check to Time Of Use：確認時の状態と利用時の状態が違う。例：ItemがactiveとSELECTした後、別Webhookがrevokedにする。その後の無条件UPDATEでactiveへ戻してしまう。

**BankOS。** State transitionに`.eq("status", "error").eq("last_sync_error", "ITEM_LOGIN_REQUIRED")`、revocation/error書込みに`.neq("status", "revoked")`を含め、DB更新時に条件を強制。lookupのDB errorと対象0行を`.maybeSingle()`で区別し、異常を黙って成功扱いしない。RPCはロック下のFenceで防ぐ。不正itemGet responseは復旧を確認できないとして金融取得を中止。

**WHY。** checkとwriteを1statement/transactionへ近づける。Fail closedは状態や認可が不明な場合に危険な操作を許可しない方針。ただし利用可能性が低下し得るので明確な再試行・調査導線が必要。

**限界。** Update Link TokenのrevokedガードはSELECT時点であり、外部Plaidへのtoken発行との間にrevocationが起きるTOCTOUは残る。別システムをまたぐすべての競合を一つのSQLで防げるわけではない。

<a id="c59"></a>
### C59. Retries / Durable Jobs / Backoff / Webhook Ordering（設計・今後）

**問題。** Webhookを受けた瞬間に長い同期処理を実行すると、Workerクラッシュやruntime timeoutで仕事を失う可能性がある。HTTP 429で再試行を期待しても、再試行回数・期限・順序は外部Providerに依存する。

**実装済み部分。** 同期競合時のbusy responseとWebhook 429/Retry-After、safe replay、fencing、結果不明の分類を導入。再認証が必要と確定した場合はWebhook 200 ackを返す。これは永続ジョブ登録を意味しない。

**今後の設計。** P32-RETRYでdurable job queue、retry policy、backoff/jitter、attempt count、next_attempt_at、dedup key、dead-letter/調査状態等を検討する。イベントを安全に永続化してからackし、Workerが再取得できる設計が典型。retry可能な一時障害、永続的な入力エラー、ユーザー介入、commit unknownを分ける。

**順序問題。** 古いERRORが新しいLOGIN_REPAIREDの後に到着しても署名は正当な場合がある。時刻だけで安易に順序を決めず、Providerの保証、イベントID/世代、現状態確認によるreconciliationを検討する。BankOSでこの仕組みが完成したとはしない。

<a id="part-h"></a>
## H. Subscription Detection・アルゴリズム

<a id="c60"></a>
### C60. Domain-driven Pipeline / Pure Functions / Dependency Direction

**問題。** Subscriptionを検知するためのDB query、データ型変換、日付・金額ルール、UIが一つのComponentに混ざると、アルゴリズムの正しさを単独で検証しにくい。

**BankOS。** `src/features/subscriptions/` に独立した機能領域を作り、次のパイプラインを実装した。

```text
PostgreSQL / Supabase
  ↓ getSubscriptionTransactions()     I/O・認証・ページ取得
  ↓ toTransactionInput()              境界で型と金額を正規化
  ↓ detectSubscriptions()             Domain orchestration
     ├─ groupTransactions()
     ├─ findRecurringTriples()
     │   └─ findRecurringTriple()
     │       ├─ detectMonthlyPattern()
     │       └─ isAmountStable()
     └─ evaluateSubscriptionRecency()
  ↓ SubscriptionCandidate[]
  ↓ SubscriptionDashboard             表示
```

**HOW。** Pure functionは、同じ入力に同じ出力を返し、外部I/Oや時刻読み取りなどの観測可能な副作用を避ける。`evaluateSubscriptionRecency`に現在の日付を引数で渡すのは、関数内で`new Date()`によって現在を暗黙に取得するとテスト結果が日によって変わるから。Domain層がSupabaseやReactに依存しなければ、別UIやAPIに移植しやすい。

**実装状況。** Subscription MVPは実装済み。公開Productionでは開発用guardで404にしていると報告された時点があり、最新の公開状態をこの文書では再確認していない。実装済みと一般公開を分ける。

<a id="c61"></a>
### C61. Data Acquisition / Pagination / Defensive Domain Boundary

**問題。** DBの行数制限で直近の取引しか取れないと、3か月連続のパターンを見逃す。逆に無関係な行を全件取ると計算コストが増える。

**実装（実ソース）。** `server/getSubscriptionTransactions.ts` はsession clientで`auth.getUser()`し、`user_id`、`pending=false`、`is_removed=false`、`amount<0`、`posted_date >= fromDate`を条件に取得。Accountとの複合FKによるrelationからcurrencyを取得する。500件ずつ `.range(offset, offset + PAGE_SIZE - 1)` を繰り返し、`posted_date DESC, id DESC`の順序を指定。0件または500件未満で終了し、query errorは途中結果で成功せずthrowする。

**WHY。** DB側Filterで不要な転送を削減し、Domainでもpending/removed/負の金額などを再確認する。DBのschema typeとDomainの意味は異なるので変換境界を置く。

**限界。** Offsetを複数requestで取得する間に同期が入り、データが変わると重複/欠損する可能性がある。同一snapshot、Keyset、集計期間の固定、入力ID dedupなどは今後のhardening。`toTransactionInput`の通貨変換の細部は過去記録に基づき、最新の正確なファイル位置は再確認が必要。

<a id="c62"></a>
### C62. Hash Map / Composite Group Key / Normalization

**問題。** 同じ商店の取引であっても、口座・通貨が違えば同じ契約と判断できない。異なるmerchantを混ぜて3回の支払いを作るとfalse positiveになる。

**実装。** `groupTransactions.ts`は除外条件を満たさない取引を取り除き、merchantNameを`trim().toLowerCase()`で正規化する。空merchantは除外。`JSON.stringify([accountId, normalizedMerchant, currency])`をkeyに`Map<string, TransactionInput[]>`を作る。

```text
T1: Account A, " Netflix ", CAD → [A, netflix, CAD]
T2: Account A, "NETFLIX",   CAD → [A, netflix, CAD]
T3: Account B, "Netflix",   CAD → [B, netflix, CAD]
T4: Account A, "Netflix",   USD → [A, netflix, USD]
```

**HOW。** Mapでグループを探すため、全取引を互いに比較する必要はない。通常の実装では平均的に効率よいkey lookupを利用できる。JSON配列で複合keyを表すと単純なdelimiter結合より衝突を避けやすい。

**限界。** 同じmerchantでも複数サービスがある。merchant表記揺れ、別Accountへ支払方法変更、通貨変化などは単純な正規化で同一扱いできない。推測を増やせばrecallが上がる一方false positiveも増える。

<a id="c63"></a>
### C63. Calendar Arithmetic / Month Index / Fixed Day vs Month-end

**問題。** 「毎月」を30日おきとして扱うと、2月・31日・年跨ぎで失敗する。

**BankOS。** `detectMonthlyPattern.ts` と `findRecurringTriple.ts` は `YYYY-MM-DD` をyear/month/dayに分け、`monthIndex = year * 12 + (month - 1)`で月を連続整数へ写像する。`monthIndex+1`, `+2`のbucketがあるか確認。各月の末日を`new Date(Date.UTC(year, month, 0)).getUTCDate()`で算出し、day範囲を検証する。

```text
2026-12 → 2026×12+11
2027-01 → 2027×12+0 = 前月+1

Fixed day: Aug 15, Sep 15, Oct 15
Month-end: Jan 31, Feb 28, Mar 31
Missing month: Jan 15, Mar 15, Apr 15 → 連続3か月ではない
```

**HOW。** `Date.UTC(year, month, 0)`のmonthは0始まり、day=0は指定月の前月末を表す。この用途では元のmonthが1始まりなので対象月の末日になる。UTCは暦日計算が実行環境のlocal timezoneに左右されないための内部表現。月bucketは同じ日付に複数取引があることも扱う。

**残件。** 月によって1〜数日の揺れがある支払い、営業日シフト、毎週/年次などはMVPの検知ルールと別。Recencyでの未来予測のclampと検知時の固定日ルールを混同しない。

<a id="c64"></a>
### C64. Amount Tolerance / Reference-based Comparison

**問題。** 同じ契約でも小額の料金差がある。完全一致だけだと見逃し、許容差を無制限にすると違う購入もまとめてしまう。

**実装。** `isAmountStable()` は先頭の支払い（選んだtripleの最初の月）をreferenceとし、`tolerance = Math.abs(firstPayment) * 0.05`。全取引が負の支出で、`abs(amountMinor - firstPayment) <= tolerance`を満たすか判定する。

```text
reference = -1000 minor units → tolerance = 50
-950 ～ -1050 は許容範囲（境界含む）
-949 / -1051 は範囲外
```

**WHY。** 先頭を基準にするため、隣接差だけを許して少しずつ金額が離れていくdriftを防ぐ。全ペアが互いに5%以内であることとは異なる。-950と-1050は同じreferenceに対して通っても、互いには5%以内ではない。

**Trade-off。** 5%は学習・MVPのheuristic。大幅値上げ、為替で変わる支払い、同価格の独立購入への対応は残課題。金額比較の前に通貨を分離し、整数minor unitsの有効性を確認する。

<a id="c65"></a>
### C65. Bucketing / Sorting / Binary Search / Algorithm Complexity

**問題。** 同じmerchantの各月に複数支払いがあると、全取引から3つを選ぶ素朴な探索は組み合わせ爆発する。各月の件数をa,b,cとすると、ある月windowでa×b×cの比較が必要になり得る。

**実装。** `findRecurringTriple()`は有効な負のSafe Integer支出をmonth→dayへbucket化。各日bucket内をamount昇順、同額はID順にsort。3か月連続の対応日bucketが存在する場合だけ比較する。最初の月の候補ごとに、他の月で金額下限以上となる最初の位置をBinary Search（lower bound）で求める。上限以内なら候補として使用し、最後に`detectMonthlyPattern`と`isAmountStable`で確認。

```ts
// findAmountMatchの模式版：整列済みの負の金額を対象とする
let left = 0;
let right = transactions.length;
while (left < right) {
  const mid = Math.floor((left + right) / 2);
  if (transactions[mid].amountMinor < minAmount) left = mid + 1;
  else right = mid;
}
const candidate = transactions[left];
return candidate && candidate.amountMinor <= maxAmount ? candidate : null;
```

**実行例。** `[-1600,-1050,-1000,-980,-400]`、reference=-1000、下限=-1050、上限=-950。探索は最初に-1000を見て左側へ、次に-1050等を見て範囲を絞る。最終的に-1050の位置を得る。候補が上限を超えれば、その右側の値も大きいので該当なし。

**計算量。** 1bucketのlower boundはO(log n)、ある月windowの最初の月にa件あれば概ねO(a(log b + log c))の候補探索に加え検証コスト。全体にはbucket構築、sorting、複数window/日付、multi-patternでの再探索が加わるため、全体を単純にO(log n)とは言えない。

<a id="c66"></a>
### C66. Deterministic Selection / Latest Valid Window / Multi-pattern Detection

**問題。** 最初に発見した3件を返すと入力順によって古いパターンを選んでしまい、同じmerchantの複数契約を一件にしてしまうことがある。

**BankOSの実装。** `findRecurringTriple`は月indexを降順に探索し、有効な3か月windowのうち新しいものを優先する。同じwindowでは月末を先に、次に固定日を日付降順に探索。各bucketのamount/ID順を固定して再現可能な選択を行う。`findRecurringTriples`は月末と日付ごとにgroupを作り、tripleを繰り返し検出する。

**Consumed IDs。** 発見した3件だけでなく、同じ日付groupにある同じ料金帯の有効取引を消費済みIDとしてSetに記録する。長期間継続する契約を別の3か月windowとして複数候補化しにくくするため。月末と固定日groupに重複する取引もconsumed setで制御する。最終結果は最終支払日降順、IDでtie-break。

**WHY。** 同じ入力に対して同じ候補が得られるとテスト、デバッグ、UIの安定性が向上する。SetはIDの所属検査に適する。ただしgreedyな消費はグローバルに最適な契約分割ではなく、同日・同料金帯の別契約を一つと扱う限界がある。Duplicate Input IDへの全面的な防御は今後確認する。

<a id="c67"></a>
### C67. Robust Estimation / Median / Confidence as Heuristic

**問題。** 最後の支払金額が微妙に異なる場合、どの金額を代表額とするか。検出結果が「本物の契約」と確定したように表示するのも危険。

**実装。** `detectSubscriptions.ts` は選択された3件の金額の絶対値を昇順sortし、中央要素 `[1]` を`estimatedAmountMinor`とする。merchantName、currency、accountId、cadence="monthly"、lastPaymentDate、transactionIds、confidence=0.7を候補に含める。

例：950、1000、1040なら代表額は1000。中央値（median）は極端な1値の影響を平均より受けにくい。ただし選択された3件の代表にすぎず、将来料金の保証ではない。

**WHY。** transactionIdsを返すと判断根拠を追跡できる。固定confidence 0.7は統計的に校正された70%の確率ではない。候補と契約の確定を区別し、ユーザー確認・異常ケースに備える。

<a id="c68"></a>
### C68. Recency Estimation / Explicit Clock / Observation vs Reality

**問題。** 8月・9月・10月の同じ請求があっても、11月以降そのSubscriptionが現在有効とは限らない。同期が遅れているだけか、解約したか、決済に失敗したかは取引履歴だけでは確定できない。

**実装。** `evaluateSubscriptionRecency(recurringTriple, asOfDate, graceDays=5)`。厳密なUTC暦日形式・実在日・3件・連続月・未来取引なしを検証し、不正なら`unknown`。固定日か月末パターンを確認する。最後の観測日を基準に次回・次々回を算出し、月末をclampする。両方とも元の基準日を使うため、2月の短縮が3月以降の固定日をずらさない。

```text
最終観測：2026-10-15
次回期待：2026-11-15、次々回：2026-12-15
猶予5日
11/14 → recent
11/15〜11/20 → grace_period
11/21〜12/20 → payment_not_observed
12/21以降 → long_unobserved
```

実際のコードは次回期待日を最後の観測日の翌月の期待日のまま返す（過去であっても）。`unknown`は不正な日付、3件でない、未来日、連続月でない等。

**WHY。** 観測できないことは存在しない証拠ではない。契約のactive/canceledや決済失敗の断定を避ける。asOfDateを外から注入することでテスト可能性を高めた。過去に実DBの合成Netflixデータ（3か月分）から候補1件検出を確認した記録があるが、false positives・同期遅延・契約確定を含む本番品質評価は今後。

<a id="part-i"></a>
## I. テスト・Migration・運用・開発プロセス

<a id="c69"></a>
### C69. Unit Tests / Mocks / Dependency Injection

**問題。** Plaid APIとHosted DBに接続しなければテストできない設計では、実行が遅く、外部サービス・認証情報・実データに依存し、危険な副作用も起こる。

**BankOS。** Vitestを導入。`syncPlaidItem`の引数として`supabase`と`plaidClient`を受け取り、外部依存を置き換えられる。`vi.hoisted`/`vi.mock`でmodule mock、`vi.fn()`で関数mock、`mockResolvedValue`/`mockRejectedValue`で結果を制御。Subscriptionはpure functionを直接呼んでテスト。

**HOW。** Mockは依存が実際に行う処理を代替する。例えば`recordSyncFailure`をfalseにして、Workerが`recordingStatus: "skipped"`を返すかを調べる。DBが本当にfalseを返すことは証明しない。Spyは呼び出し回数・引数・順序を観測する。

**WHY。** Unit testは特定のロジック・分岐・責務を高速に検証する。Mockを多用して全てを成功するよう設定すると、実システムの不整合を見逃す。依存の契約、failure、malformed responseまでテストする。

<a id="c70"></a>
### C70. Regression Tests / Contract Tests / Boundary Cases

**問題。** ある不具合を修正しても、既存の機能を壊すことがある。テスト数が増えても実装の重要な分岐を通らなければ保証は増えない。

**BankOS。** Recoveryでは既存521件のうち5件が古い期待値により失敗。LeaseのSELECT/return、LOGIN_REPAIREDのUPDATE payloadを新契約に合わせて修正し、既存ケースを保持。Codexが56件を追加し、全577件・対象308件がPASSした。追加内訳：Worker33、Route18、Lease4、Migration source1。

**設計。** HTTP 409のJSON全体、対象User/Item、revoked除外、Lease token、呼び出し回数などの厳密なAssertionを保持する。固定日/月末・±5%の境界、NULL cursor、expired token、unknown item、重複ID、不正なProvider応答も扱う。

**学び。** 失敗は即Application Bugを意味しない。仕様変更でtestが古くなった場合もある。逆にassertionを緩くして緑色にすると正しくない実装を隠す。ExpectedとActualを比較し、どちらが契約に違反しているか判断する。

<a id="c71"></a>
### C71. Asynchronous Tests / Deferred Promise / Execution Ordering

**問題。** `itemGet()`が金融APIより先に呼ばれたことだけ確認しても、その完了を待ったかは分からない。`await`を忘れた実装でも呼出順序だけならPASSする可能性がある。

**BankOS。** Recovery専用Worker TestでPromiseのresolve関数を外部へ保持し、Recovery Checkを意図的にpendingにした。Workerがその段階へ到達したことを別Promiseで待つ。その時点で`sync`、`fetch`、`accounts`、`commit`が未呼出であることを検査し、resolve後に同期成功を確認。

```ts
// 模式例（テストの仕組み）
let finish!: (value: boolean) => void;
let entered!: () => void;
const started = new Promise<void>(resolve => { entered = resolve; });
mockRecord.mockImplementation(() => {
  entered();
  return new Promise<boolean>(resolve => { finish = resolve; });
});
const pending = worker();
await started;
expect(mockUnlock).not.toHaveBeenCalled();
finish(true);
await expect(pending).resolves.toEqual({ status: "login_required" });
```

**WHY。** 任意のsleepではなく状態到達を明示的に同期する。非同期のhappens-before関係をテストできる。ただしJSのMock PromiseはPostgreSQLのrow lockを再現しているわけではない（C72）。

<a id="c72"></a>
### C72. Real Database Integration / Transaction Rollback / Concurrency Testing

**問題。** MockはSQLの型、constraint、role、row lock、MVCC、実際のrollbackを検証しない。例えばSQL側のtoken guardが消えてもMockがfalseを返せばWorker TestはPASSする。

**BankOS。** `supabase/tests/atomic_sync_integration.sql`等でAtomic SyncのSQL Integration、過去のStale Worker、Account snapshotの競合検証を行った。Phase 3.1の記録では11/11 SQL Integration PASS、P32-ACCOUNTSの記録では独立接続によるPostgreSQL concurrency 9/9 PASS。最新Recoveryに関してはDB01–DB16の検証指示を作成済みだが、実行結果はまだ受領していない。

**正しい競合検証の手順。** Session Aで対象行をロック／変更し未COMMIT状態を保つ。Session BでRPCを呼び、`pg_stat_activity`や`pg_blocking_pids()`で実際の待機を確認。Aをcommit/rollbackし、Bの結果と最終行を比較。Timeoutを設定して無限待機を避け、Synthetic Fixtureを隔離・cleanupする。

**期待結果の例。** 期限切れA、B取得→A拒否。LOGIN_REPAIREDでtoken無効化→Aの失敗記録がfalse。AのUnlockでBが解除されない。Migrationのsticky markerが一時障害でも残る。Role別実効ACLをSuperuser以外のcontextで確認する。

**WHY。** 単一connectionで順番にSQLを実行するだけでは実ロック競合を検証したことにならない。実際に競合する順序と観測値を証拠として残す。

<a id="c73"></a>
### C73. HTTP Integration / E2E / Smoke Tests / Verification Levels

**問題。** SQLが動いてもPostgRESTの権限・status mapping・auth cookie・Routeの入力処理が壊れているかもしれない。Mock Route TestがPASSしても本物のHTTP接続は別。

| 層 | 証明すること | 証明しないこと |
|---|---|---|
| Static / Typecheck / Lint | 型・構文・規約 | 業務ルール・実際の通信 |
| Unit / Mock Worker | 分岐・順序・契約 | 実DBのロックや権限 |
| Direct SQL Integration | DB関数・制約・rollback | HTTP transportや実Auth |
| Multi-session SQL | 実ロック・競合・待機 | Providerの挙動 |
| Real HTTP / PostgREST | HTTP経路・実効Role・serialization | 実銀行イベント全体 |
| Plaid Sandbox E2E | Provider SandboxからUI/DBまで | 実銀行・長期運用 |
| Production smoke | 対象releaseの基本動作 | 全分岐・長期正常性 |

**BankOS。** P32-WRITEでSQL/RESTのrole拒否を試し、P32-ACCOUNTSでHTTP検証の実績、P32-POSTEDでHosted 19件とProduction smokeの記録がある。最新Recoveryは577件PASSのUnit/Route/Sourceまで。専用DB→通常Local→HTTP→Sandbox→Build→Hosted/Releaseの順に進む。

**WHY。** 各テストが答える問いを分ける。Productionを試験場にしない。Sandboxでも実API呼出しは許可と環境隔離を確認してから。

<a id="c74"></a>
### C74. Database Migration / Schema Drift / Reproducibility

**問題。** Hosted Supabase Dashboard上で直接schemaを変更しても、GitにMigrationが残らないと別環境を再現できない。実際にLease列・monthly summary RPCがMigrationに不足していた時期があった。

**BankOS。** Supabase CLIとDockerでLocal PostgreSQLを構築し、既存schemaのbaselineとMigrationで必要な列/RPCを再現した。過去にClean Migration Replay、RLS、金融計算、Rollback等を検証。HostedとLocalのMigration履歴やFunction definitionも比較した。

**HOW。** Migrationはschemaをversion NからN+1へ変える手順。履歴を守るため適用済みMigrationを上書きせず、新しいMigrationで変更する。既存SignatureのFunctionを置き換えるには`CREATE OR REPLACE FUNCTION`（戻り値型等を変えられない場合もある）。今回作業中のsticky marker migrationでは`CREATE FUNCTION`のままだと既存Functionとの衝突が起きるため修正した。

**注意。** SQLを直接psqlで実行したことと、CLIのMigration historyへ正しく記録されたことは別。履歴が一致しても手動変更によるdriftはあり得る。Function定義、column type、制約、Index、権限、checksumを確認する。

<a id="c75"></a>
### C75. Schema Evolution / Expand–Migrate–Contract / Backward Compatibility

**問題。** Column名や型を一度に変更すると古いApplicationが新Schemaで動かなくなる。逆方向も同様。Vercelの旧instanceが残る間やrollback時に互換性が必要。

**BankOS。** 取引日付の`posted_at`から`posted_date`への移行では、reader/RPC、Index、writer、generated typeの依存を段階的に確認した。古いColumnの破壊的削除は最後にする方針。P32-POSTEDのRPCは古いclientがpending referenceを送らない場合も既存referenceを保持する設計を含む。

**一般原理。** Expand（新Column等を追加）→必要なデータ移行・reader/writerの変更→互換性検証→Contract（旧Column削除）。新しいRPCに依存するApplicationを先にdeployするとFunction not foundで失敗する。Migration先行時にも旧Applicationが壊れないか確認する。

**残件。** 本番rollback手順・互換期間の正式な運用ルール、全schema再現性の最終証明はPhase 7以降。Migrationのdown SQLがあるだけで安全なrollbackになるとは限らない。既に書き込んだ新データの意味も考慮する。

<a id="c76"></a>
### C76. Environment Isolation / Docker / Local vs Hosted / Seed Guard

**問題。** 検証用のdestructive操作がHosted/Productionへ向くと、実データを壊す。`NODE_ENV`だけを見てDB接続先を確認しないのも危険。

**BankOS。** 通常のLocal Application DBとは別のMigration Test DBを使う。DockerのLocal PostgreSQLでschema再現・Synthetic Fixtureを検証し、Hosted用envを使わない。P32-WRITEでは破壊的なWeb Seed route/actionを削除した記録がある。Subscriptionのdev-only公開guardも別の目的で存在した。

**WHY。** Docker Containerはプロセスやネットワーク等を隔離する仕組みで、名前だけで接続先の安全性を保証しない。Database Host/Project/DB identity、用途、volume、既存データ、実Roleを確認してから操作する。Environmentファイルをログに出さない。

**安全運用。** 専用DBのmigration検証を先に実施し、通常Local・Hostedに勝手に適用しない。`supabase db reset`等の破壊的コマンドを使う前に接続先と許可を確認する。テスト用データは一意な識別子とcleanupで隔離する。

<a id="c77"></a>
### C77. Git / Code Review / Release Gates / Reproducible Evidence

**問題。** 何を修正したか・どこまで検証したか・どのcommitが本番にあるかを区別しないと、未適用Migrationを再適用したり、未検証コードをリリースしたりする。

**BankOS。** Feature branch単位にP32-WRITE、STALE、ACCOUNTS、POSTED、WEBHOOKを進めた。`git status --short --branch`、HEAD、diff、test結果、Migration history、PR、merge commit、Vercel状態、smokeを追跡。基準HEADと未コミット差分を明確にした。P32-POSTEDの基準Production merge commitは`8201e32`。最新WEBHOOK branchは`fix/p32-webhook-handling`、同じHEADに未コミット変更が存在するというレポート。

**学び。** Gitのtracked/ignored/untrackedは別。`.gitignore`は既存追跡ファイルを過去履歴から消さない。trackedからignoredへ移した運用文書をBranch変更前に保全する必要があることを実際に経験した。過去のファイル復元が未コミットの原本と完全一致する保証はない。非公開の進捗・証拠はprivate repositoryへ分離した。

**Verification loop。** inspect → reproduce → root cause → minimal fix → targeted tests → full tests → typecheck/lint/diff → DB/HTTP等の該当gate → review → authorized release。大量ログはファイルに保存し、各コマンドのexit codeと全体exit codeを分ける。`git diff`にuntracked fileが含まれないため新規Migrationの全文も検査する。

<a id="c78"></a>
### C78. Build / Deployment / Secret Hygiene / Backup and Restore

**問題。** Local devが動くこと、Production buildが成功すること、実Deploymentの環境変数とDBが対応していることは別。障害時に復元できるかも別。

**BankOS。** VercelへSandboxアプリをdeploy。`npm test`、`npm run typecheck`、`npm run lint`、Production build、bundle secret scan、Hosted schema/ACL確認、ブラウザsmokeを段階的に実施した記録がある。P32-WRITE前後にはHostedのroles/schema/data logical backupとSHA-256検証を実施したが、restore testは未実施と報告された。Collation mismatch warningも維持管理課題として記録した。

**WHY。** Buildはproduction modeでのmodule graph、TypeScript/CSS/module resolution、Server/Client境界等を確認するが、実際のDBアクセスは別。Hashが一致してもバックアップから復元できることは保証しない。復元した隔離環境でschema・権限・データ整合性・アプリ動作を試す必要がある。

**安全性。** env、Service Role Key、Plaid access_token、backup、実金融情報をGitへ入れない。既に漏洩した鍵を削除するだけでは無効化できないためrotateする。Productionログも機密情報を含まないよう設計する。

<a id="c79"></a>
### C79. Observability / Reliability Engineering / AWS Operations（今後の工程）

**問題。** 実運用ではバグの有無だけではなく、障害発生を検知し、影響範囲を特定し、安全に復旧できる必要がある。

**学習済みの土台。** Structured logging、stage名、error classification、再現可能なMigration、実DBの競合検証、backup・release evidence。これらはObservabilityとReliabilityの入り口。過去Productionログの`GET /`のUser not foundは原因未確定であり、後で調査する課題。

**設計・今後。** Phase 7でproduction readinessを判定した後、AWS/TerraformによるInfrastructure as Code、CI/CD、Metrics/Logging/Tracing、Alerting、SLO、Runbook、Incident Response、backup restoreを進める。現在はAWS migration完了ではない。Applicationは自分が責任を持って完成させ、その後3人でインフラ設計・構築・デプロイ・監視・運用を行う方針。残り2名にアプリコード実装を前提としない。6〜12か月の学習目的運用を計画している。

**考え方。** 例えば「同期が遅い」という事象を、Provider latency、Lease wait/拒否、DB query time、queue delay、失敗率、retry count、last successful sync ageに分解する。測定してから最適化する。CPU/メモリだけでは金融同期の正しさは観測できない。実データ利用はPlaidの対象地域・資格・契約、安全性、適法性を確認するまで行わない。

---

<a id="part-j"></a>
## J. 知識をつなげる復習と追記テンプレート

### J1. 一つの同期処理からすべての原理をつなげる

```mermaid
sequenceDiagram
    participant U as Browser / Plaid Webhook
    participant R as Next.js Route
    participant W as syncPlaidItem
    participant D as PostgreSQL / PostgREST
    participant P as Plaid API
    U->>R: sync request / event
    Note over R: Auth+ownership または署名検証
    R->>W: authorized Item
    W->>D: conditional lease UPDATE
    D-->>W: token, cursor, state
    opt login_required state (WEBHOOK作業版)
      W->>P: itemGet
      P-->>W: Item identity, error
    end
    W->>P: transactions/sync, all pages
    P-->>W: added / modified / removed / next cursor
    opt account refresh
      W->>P: accounts/get
      P-->>W: account snapshot
      W->>D: fenced commit_plaid_accounts
    end
    W->>D: commit_plaid_sync(token, expected cursor, next cursor, payload)
    Note over D: Row lock → Fence → Atomic writes → Commit
    D-->>W: response (can be lost)
    alt confirmed success
      W->>D: token-scoped unlock
      W-->>R: synced
    else failure or unconfirmed
      Note over W: Classify; skip normal failure write if commit unknown
      opt eligible for failure recording
        W->>D: fenced record_plaid_sync_failure
      end
      W->>D: token-scoped unlock
      W-->>R: error outcome
    end
    R-->>U: stable, sanitized HTTP response
```

この図は概念図である。`refreshAccountsFirst`がtrueの場合はAccount Fetch/CommitがTransaction Fetchより先になる。Recovery Checkで停止した場合は金融APIを一切呼ばない。Leaseが取得できなければWorkerは先へ進まない。

この一連の処理は、HTTP、認証、認可、async、外部API、データ正規化、incremental sync、idempotency、atomicity、MVCC、row lock、lease、fencing、failure taxonomy、loggingの全てを接続している。

### J2. 実際のRaceを紙に書いてみる

**シナリオ：** Itemはerror / ITEM_LOGIN_REQUIRED、cursor=C0。AがLease Aを取得してitemGetを開始。ユーザーが再認証しLOGIN_REPAIREDが届く。Webhookがactiveへ遷移しLeaseをNULL化。BがLease Bを取得し、C1へ同期成功。その後Aの古いitemGetがlogin errorを返す。

| 時点 | DB状態 | Aが保持する状態 | Bが保持する状態 |
|---|---|---|---|
| t0 | error / C0 / NULL | なし | なし |
| t1 | error / C0 / A | A, C0 | なし |
| t2 | active / C0 / NULL | A, C0 | なし |
| t3 | active / C0 / B | A, C0 | B, C0 |
| t4 | active / C1 / B（または解放後NULL） | A, C0 | B, C0 |
| t5 | active / C1 / BまたはNULL | Aのfailure recordingがfalse | 最新状態維持 |

この結果は設計上の期待値。最新WEBHOOK Migrationでの実PostgreSQLによる再現はまだ次工程。重要なのは、Aの外部API応答が古いことをTypeScriptの時刻比較で推測するのではなく、DBが現在のtoken/cursorを強制する点である。

### J3. Explain-back 問題集

まず答えを見ずに紙に図やSQLを書いて説明する。説明できなければ該当C番号を読み返す。

| 問い | 復習先 |
|---|---|
| なぜRLSを導入したのに金融列のUPDATE権限を外す必要があったか？ | C19–21 |
| `SECURITY INVOKER`でもService Roleに限定する理由は？ | C53–54 |
| Foreign Keyは同じUserの関連行を保証するか？ | C14, C21 |
| DATEとTIMESTAMPTZの違いとhalf-open intervalの利点は？ | C22 |
| JSの金額加算とDB numericの境界に残る問題は？ | C23–24 |
| public_tokenとaccess_token、内部UUIDとPlaid IDは何が異なるか？ | C25–26 |
| Cursorを最初に保存したらどのような欠損が起きるか？ | C27–29 |
| UPSERTがあればExactly-onceになるか？ | C30–32 |
| AとBのRace Conditionを時系列で再現できるか？ | C33 |
| 旧複数Requestのcursor-lastと新Atomic RPCの違いは？ | C34–35 |
| なぜSELECT FOR UPDATEしてからFenceを確認するのか？ | C36, C39 |
| 5分LeaseがあればなぜStale Workerがまだ危険なのか？ | C37–39 |
| UUID tokenとmonotonic fencing tokenは何が異なるか？ | C39 |
| なぜnow()ではなくclock_timestamp()を使うのか？ | C40 |
| finallyで無条件Unlockしたら何が起こるか？ | C41 |
| HTTP response lostとrollbackを区別できるか？ | C42 |
| なぜ成功commitだけでなくFailure RecordingにもFenceが必要か？ | C43 |
| Account upsertとinactive化をなぜ同じRPCにしたのか？ | C44–45 |
| 外部PlaidとDB初期化は本当に一つのTransactionか？ | C46 |
| Pending/Postedを金額だけで結合すると何が危険か？ | C47–49 |
| noteのコピーをone-shotにする必要は？ | C48 |
| Login Requiredをstickyにした設計の欠点は？ | C51 |
| error ItemにLeaseを許可する理由は？ | C52 |
| 署名検証・body hash・HTTPSの責任は何が異なるか？ | C56 |
| 正しい署名でも古いWebhookが危険なのはなぜか？ | C58–59 |
| なぜSubscriptionの3か月を30日周期で扱わないか？ | C63 |
| Binary Searchのlower boundと全探索の計算量は？ | C65 |
| 固定confidence 0.7は契約確率70%か？ | C67–68 |
| 577件のMock testがPASSしても何が未証明か？ | C69–73 |
| Migration履歴一致・checksum一致・restore成功は何が異なるか？ | C74–78 |

### J4. すぐに参照したい実装ファイル

| 調べたいもの | 関連ソース |
|---|---|
| 差分取得・ページング | `src/features/plaid/server/sync.ts` |
| 同期全体の制御 | `src/features/plaid/server/syncPlaidItem.ts` |
| Lease取得・解放 | `src/features/plaid/server/syncLease.ts`, `unlockRelase.ts` |
| 金融payload・Atomic RPC | `src/features/plaid/server/db.ts` |
| Account snapshot | `src/features/plaid/server/accounts.ts`, `persitstPlaidAccounts.ts`（既存スペル） |
| Failure記録 | `src/features/plaid/server/recordSyncFailure.ts`, `recordItemError.ts` |
| 例外分類 | `src/features/plaid/server/syncFailureError.ts`, `rpcCommitOutcome.ts`, `errors.ts` |
| HTTP・再認証 | `src/app/api/plaid/{sync-transactions,sync-all,refresh-accounts,update-link-token,exchange,webhook}/route.ts` |
| Webhook署名 | `src/app/api/plaid/webhook/verifyWebhooks.ts` |
| Subscription | `src/features/subscriptions/domain/`, `server/`, `components/`, `__tests__/` |
| Regression | `tests/plaid-*.test.ts`, `tests/webhook-verification.test.ts`, `tests/server-boundaries.test.ts`, `tests/auth-redirect.test.ts` |
| Atomic SQL integration | `supabase/tests/atomic_sync_integration.sql` |
| Schema・RPC | `supabase/migrations/` |

### J5. 今後の追記方法（Living Document）

次に学ぶコンセプトにはC80以降のIDを割り当てる。既存コンセプトを深く理解したら既存の章へ追記し、実装の変遷を残す。単に解決コードを貼るのではなく、失敗するinterleavingや入力例、設計上の不変条件を記録する。

以下をコピーして追加する。

```markdown
### C80. Concept Name — 日本語の短い説明

- 学習日：YYYY-MM-DD
- 状態：実装済み / 検証済み / 進行中 / 設計・今後
- 関連Task / Branch / Commit：
- 関連ファイル：

**What / Goal.** 何を実現したいか。

**Why / Problem.** 何が壊れたのか。再現例と期待値・実際の値。

**How / Mechanism.** ライブラリ、Runtime、DB、OS等の責務を分ける。
実行順序、データの流れ、内部状態の変化を具体例で説明。

**BankOS Implementation.** Before → After。実コード・SQL・設計契約。

**Design / Trade-offs.** なぜこの方法か。代替案と欠点。

**Verification.** 何をどの環境で検証したか。実際の証拠と未検証部分。

**Remaining Risks.** 何を保証できないか。

**Explain-back.** 自分の言葉で説明するための問い。
```

### J6. 現時点の未完了項目と学びの接続先

| 今後のTask / Phase | さらに学ぶ概念 |
|---|---|
| P32-WEBHOOK実DB・HTTP・Sandbox | Row lock、state machine、実効権限、境界の検証 |
| P32-SIGNATURE | Strict runtime schema、key lifecycle、replay protection、ordering |
| P32-RETRY | Durable jobs、backoff、jitter、delivery semantics、queue worker recovery |
| P32-CATEGORY | Composite FK、authorization、data ownership |
| P32-CONCURRENT / ISOLATION / HTTP | 並行実行の実証、failure isolation、integration contract |
| P32-INDEX / HOSTED | Query plan、負荷測定、schema drift、migration compatibility |
| Phase 4 Financial Correctness | Decimal、通貨、refund/transfer、pending/posted、集計整合性 |
| Phase 5 Subscription hardening | precision/recall、dedup、時間モデル、性能、E2E |
| Phase 6 AI Insights | 正確な入力、出力検証、cache、privacy（未実装） |
| Phase 7 Production readiness | Security、release gate、backup restore、runbook |
| Phase 8–11 AWS / CI/CD / Observability / Incident | IaC、networking、IAM、deployment strategy、SLO、recovery |

---

<a id="sources"></a>
## 参照資料と更新履歴

### 参照した開発資料

- BankOS初期開発・2026年1月〜9月の引き継ぎ、Auth/SSR、date migration、技術面接用のarchitecture defenseの会話記録。これらの初期実装の細部は過去記録に基づくため、現行コードの完全監査とは区別した。
- `Pasted text(20261112-072056).txt` — Phase 0〜3、構成、機能、ロードマップ。
- `Pasted text(20261121-084135).txt` / `Pasted text(20261121-134505).txt` — Reproducibility、Atomic Sync、SQL Integrationの進捗。
- `Pasted text(20261122-134533).txt` / `Pasted text(20261122-134751).txt` — Subscription MVP、設計、テスト、未完了項目。
- `Pasted text(20261125-095527).txt` / `Pasted text(20261125-161444).txt` — P32-WRITE、セキュリティ、Hosted、backup、roadmap。
- `Pasted text(20261128-200711).txt` — P32-POSTED release・Migration history・WEBHOOKの引き継ぎ。
- `p32-item-recovery-verification.txt` — Recoveryの初期Diffと5件のテスト失敗。
- `p32-item-recovery-codex-verification.txt` — 最新のWorking Tree差分、Recovery検証結果、577件PASS、残存Risk。実DB未検証と明記されたレポート。
- GitHub Repository `TakakiHashimoto/expense_tracker`、基準commit `8201e32` の関連実ソース：`sync.ts`, `db.ts`, `syncLease.ts`, `rpcCommitOutcome.ts`, `syncPlaidItem.ts`, `verifyWebhooks.ts`, `getSubscriptionTransactions.ts`, `groupTransactions.ts`, `findRecurringTriple.ts`, `findRecurringTriples.ts`, `detectMonthlyPattern.ts`, `isAmountStable.ts`, `detectSubscriptions.ts`, `evaluateSubscriptionRecency.ts`、主要Migration。未コミットのWEBHOOK変更は上記レポートに基づく。

### Migration一覧（学習時点の記録）

| Version | 内容 |
|---|---|
| 20260903011843 | remote_schema baseline |
| 20261112000000 | Lease列・monthly summary RPCの再現 |
| 20261113130431 | Atomic sync RPC |
| 20261124173147 | authenticatedの金融書き込み制限 |
| 20261125104652 | anonの金融アクセス制限 |
| 20261125180944 | Fenced failure recording |
| 20261126121701 | Fenced atomic account snapshot |
| 20261126154256 | Atomic Item initialization |
| 20261128145051 | Pending-to-Posted reconciliation |
| 20261128201742 | Sticky Login Required（作業中・通常Local/Hosted未適用） |

最初の9件はP32-POSTED release時点でLocal/Hostedに適用済みという記録。10件目は最新Codex報告時点ではSource ReviewとMock testsまで。専用DB検証結果は未受領。将来この表を更新するときは適用対象環境・確認日も記載する。

### 変更履歴

| 日付 | 内容 | 検証状態 |
|---|---|---|
| 2026-11-28 | 初版 C01–C79。初期開発、金融同期、P32 Hardening、Subscription、検証・運用を統合 | 既存資料・関連ソースの照合。最新Recoveryは577件のUnit/Route/Source PASSまで |

### この記録の中心にある学び

正しく動くソフトウェアは、正常系のコードを積み上げるだけでは作れない。**情報の所有者を定義し、変更できる主体を限定し、確定する境界を設け、競合と失敗時にも守るべき条件を設計し、それを適切な層で検証すること**が必要である。

BankOSで学んだLease、Fencing、Atomicity、Idempotencyは特定の金融アプリだけの技術ではない。予約システム、決済、Job Queue、分散Worker、データパイプライン、外部サービスとの連携でも同じ種類の問題が現れる。今後は名称を覚えるだけでなく、問題から必要な仕組みを自力で導き出せるよう、このノートを更新していく。
