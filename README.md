# Engineering Journey — 技術学習の記録

ソフトウェアがどのような仕組みで動いているのかを、根本原理（First Principles）から理解するための学習記録です。

日常的に使用している技術やツールを単に使えるようになるだけでなく、その内部で何が起きているのか、なぜそのような仕組みや設計になっているのかを理解することを目指しています。

データベースがどのようにデータの整合性を維持しているのか、Linuxがどのようにメモリを管理しているのか、ネットワーク上でパケットがどのように転送されるのか、JavaScriptやUIライブラリがどのように処理を制御しているのかなど、さまざまな技術について学習しています。

このリポジトリには、学習過程で生まれた疑問、調査内容、具体例、技術的な考察や解説をまとめています。AIを活用した学習を通じて作成・整理した内容も含まれています。

なお、これらは現在進行形の学習記録であり、不完全な説明や誤りが含まれている可能性があります。技術の習得を証明するものや完成したプロジェクトの一覧ではなく、理解を深めていく過程そのものを記録することを目的としています。

## 学習ノート一覧

既存のノート名および `takaki learns/` ディレクトリの構成はそのまま維持しています。

簡潔にまとめたノートから、内部の仕組みを掘り下げた詳細なノートまで、さまざまな学習記録を公開しています。

- **[データベースの正しさと整合性](takaki%20learns/Atomicity%20from%20scratch.md)** — トランザクション、WAL、MVCC、ロック、トランザクション分離、障害復旧の仕組み。
- **[ACID特性の実践的な応用](takaki%20learns/ACID%20for%20my%20ExpenseTracker.md)** — 実際のアプリケーション開発における冪等性（Idempotency）、原子性（Atomicity）、並行処理に関する疑問と考察。
- **[Linuxのメモリ管理](takaki%20learns/How%20Memory%20works%20in%20linux.md)** — 仮想メモリ、メモリページ、キャッシュ、スワップ、メモリ使用量の管理方法。
- **[ネットワークの基礎と内部動作](takaki%20learns/NETWORKING%20101.md)** — ルーティング、DNS、TCP、NAT、TLS、HTTPリクエストが通信先に到達するまでの仕組み。
- **[JavaScript Promiseの内部動作](takaki%20learns/Inside%20Promise.md)** — Promiseの状態管理、リアクションジョブ、マイクロタスク、Promiseチェーンの仕組み。
- **[Reactの内部動作](takaki%20learns/How%20React%20works.md)** — JSX、レンダリング、Fiber、状態管理、コンポーネントの同一性を識別する仕組み。
- **[TanStack Queryの内部動作](takaki%20learns/How%20Tanstack%20Query%20works.md)** — キャッシュ、Observer、キャッシュの無効化、リトライ、サーバー状態の管理。
- **[カーソルベースのページネーション](takaki%20learns/CURSOR%20PAGINATION.md)** — カーソルを利用したデータ取得方法についての基礎的な学習ノート。
- **[Cookieの仕組み](takaki%20learns/Cookies.md)** — Cookieを扱う際のブラウザとサーバー、それぞれの役割について。
- **[カレンダーの実装ロジック](takaki%20learns/BASIC%20CALENDER%20LOGIC.md)** — カレンダーのグリッド構造を生成するための実装ロジックに関する学習記録。

## その他の学習ノート

- **[Row-Level Security（RLS）による機密データの保護](takaki%20learns/RLS%20Secret%20Item%20Security.md)** — 特権を必要とするPlaid Itemへのアクセスを、サーバー側の認可境界によって制御するためのセキュリティ設計について。
- **[データベースのスキーマ設計](takaki%20learns/How%20to%20design%20DB%20schema.md)** — データベースのスキーマ設計原則に関する参考資料。

## 関連ドキュメント・技術検証

- **[URLクエリパラメータを利用した予算データの取得](Documents/2026-09-08%20%28Tue%29.md)** — BankOSプロジェクトにおける、対象月の予算データを取得するための設計・実装に関するノート。
- **[セキュリティ検証用ラボの構築](Documents/EXPLORING%20HACKING%20LAB.md)** — セキュリティ技術を学習・検証するためのラボ環境に関する概要。
- **[Linuxのモニタリングツール](Documents/LINUX%20MONITORING%20TOOL.md)** — Linuxのシステムやネットワークの状態を観測する方法。実際の学習環境で取得したコマンド出力のサンプルも含まれています。
- **[Reverse Engineer Anything — ソフトウェアの内部動作を調査する](Documents/REA%20-%20Reverse%20Engineer%20Anything.md)** — 各種解析ツールを使用して、ソフトウェアがどのように動作しているのかを調査するための学習ノート。

## 学習記録の閲覧と今後の更新

各MarkdownファイルはGitHub上で直接閲覧できます。また、リポジトリをローカルに取得し、ObsidianのVaultとして開くことも可能です。

既存のノートには、学習時に使用した具体例や参考資料へのリンクも残しています。今後も新しい技術を学び、既存の知識を見直しながら、継続的に内容を追加・更新していきます。

この公開リポジトリには、個人の学習ノートの中から公開対象として選択したものを掲載しています。個人的なVault設定や学習に関係のない個人文書はローカル環境で管理し、公開対象のノートのみをObsidianからGitを通じて同期しています。

[同期テスト](SYNC-TEST.md)には、機密情報を含まない同期環境の動作確認を記録しています。



# Engineering Journey

My ongoing learning notes on how software works, from first principles.

I am building an understanding of the mechanisms behind everyday tools: how
databases keep changes consistent, how Linux manages memory, how packets travel,
and how JavaScript and UI libraries coordinate work.

These are working study notes, questions, examples, and explanations collected
along the way, including material developed through AI-assisted study. They may
be incomplete or contain mistakes; this repository documents learning in progress,
not mastery or a list of completed projects.

## Explore the notes

The original note names and the `takaki learns/` folder are preserved.
Start with any topic below; shorter notes sit alongside longer explorations.

- **[Database correctness](takaki%20learns/Atomicity%20from%20scratch.md)** — Transactions, WAL, MVCC, locks, isolation, and recovery.
- **[Applying ACID](takaki%20learns/ACID%20for%20my%20ExpenseTracker.md)** — Questions about idempotency, atomicity, and concurrency.
- **[Linux memory](takaki%20learns/How%20Memory%20works%20in%20linux.md)** — Virtual memory, pages, cache, swap, and memory accounting.
- **[Networking](takaki%20learns/NETWORKING%20101.md)** — Routing, DNS, TCP, NAT, TLS, and the path of an HTTP request.
- **[JavaScript promises](takaki%20learns/Inside%20Promise.md)** — Promise state, reaction jobs, microtasks, and chaining.
- **[React](takaki%20learns/How%20React%20works.md)** — JSX, rendering, Fiber, state, and component identity.
- **[TanStack Query](takaki%20learns/How%20Tanstack%20Query%20works.md)** — Caching, observers, invalidation, retries, and server state.
- **[Cursor pagination](takaki%20learns/CURSOR%20PAGINATION.md)** — A short outline of cursor-based fetching.
- **[Cookies](takaki%20learns/Cookies.md)** — A brief note on browser and server responsibilities.
- **[Calendar logic](takaki%20learns/BASIC%20CALENDER%20LOGIC.md)** — Working notes on building a calendar grid.


## More study notes

- **[Row-level security for secret items](takaki%20learns/RLS%20Secret%20Item%20Security.md)** — Notes on keeping privileged Plaid item access behind a server-side authorization boundary.
- **[Database schema design](takaki%20learns/How%20to%20design%20DB%20schema.md)** — A reference link for schema-design principles.

## Related documents

- **[Budget fetching with URL query parameters](Documents/2026-09-08%20%28Tue%29.md)** — Notes on selecting a budget month in the BankOS project.
- **[Exploring a hacking lab](Documents/EXPLORING%20HACKING%20LAB.md)** — A short lab outline.
- **[Linux monitoring tool](Documents/LINUX%20MONITORING%20TOOL.md)** — Linux system and network observations, including the machine-specific sample output preserved from the original note.
- **[Reverse Engineer Anything](Documents/REA%20-%20Reverse%20Engineer%20Anything.md)** — A learning note on using analysis tools to investigate software behavior.

## Reading and contributing to the journey

Browse the Markdown files directly on GitHub, or open a local copy as an Obsidian
vault. Existing note contents are preserved, including examples and source links.
Topics will grow as I study and revise my understanding.

The public collection contains selected learning notes. Personal vault settings
and unrelated personal documents are kept locally. Updates to approved notes are
synchronized from Obsidian through Git.

[Synchronization test](SYNC-TEST.md) records the non-sensitive setup check.
