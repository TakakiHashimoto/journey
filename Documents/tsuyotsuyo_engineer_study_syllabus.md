# ツヨツヨエンジニア — 15科目・単元別シラバス / Reference Syllabus v1.0

更新: 2026-11-13  |  正規カリキュラム: **Backend First Stage 0–19 は変更しない**

> これは既存canonical curriculumを置換するものではなく、学習範囲を一覧化した**補助資料**です。
> 既存のtopic/checkpoint/project IDs、進捗、NeetCode毎日3問、Engineer Growth Platform、EXAMトラックを変更しません。
> 数えられる単元数には上限を設けていますが、「ITの全知識」の網羅や100点＝万能の保証ではありません。ITは継続的に変化します。
> 照合対象: 2026-11-12 v2 Extensionの全文、既存canonicalの利用可能な抜粋、My Curriculum Managerインポート指示。2,494行の最新版canonical全文と実アプリDBは未確認。

## 使い方

1. **Stage 0〜19が学習順序の正本**。本書の科目番号は履修順序ではありません。
2. 各単元で「主要範囲」を説明し、「独力でできること」を実装・予測・デバッグ・比較・適用して確認します。
3. Excelの「全単元」シートで進捗を記録できます。初期進捗は未判定であり、実際のユーザー進捗を推定していません。
4. 追加は「差分候補」で照合後にのみ。主線の順序や既存のstable IDを変更しないでください。
5. AIを使って学んだ内容とNO_AI_EXAMの独力証拠を混同しません。

## 集計

- 15必修・専門科目: **329単元**
- 5つの視野拡張領域: **29単元**
- 重複追加を避けるための照合候補: **12項目**

## 既存 Backend First の履修順序

- **Stage 0** Go Fundamentals (Just in Time): Goの文法・標準ライブラリで最小APIを書けるようになる
- **Stage 1** Backend From Scratch in Go: フレームワークの抽象化を自分で組み立てる
- **Stage 2** Engineer Growth Platform V1: 動く製品で設計・永続化・認証をつなぐ
- **Stage 3** Data Representation: データの実体とエンコーディングを理解
- **Stage 4** C & Memory: メモリ管理・ABI・ポインタの基礎を理解
- **Stage 5** Linux & Operating Systems: プロセス・システムコール・I/Oを追う
- **Stage 6** Networking: ネットワークで実際に起きることを説明
- **Stage 7** Database Engineering & Internals: SQLとDB内部・整合性・復旧を理解
- **Stage 8** Go Runtime & Concurrency: Goの並行実行・GC・失敗時挙動を理解
- **Stage 9** Software Design & Backend Architecture: 変更に耐えるモジュールと境界を設計
- **Stage 10** API Engineering: 一貫した安全なAPI契約を設計
- **Stage 11** Security: 脅威に基づいた設計と検証
- **Stage 12** Testing & Software Quality: テスト・静的解析・継続的品質を実装
- **Stage 13** Cache / Queue / Workers / ETL: 非同期・ジョブ・データ処理を運用
- **Stage 14** Distributed Systems: 部分故障・冪等性・整合性を扱う
- **Stage 15** Cloud / Infrastructure / IaC / CI/CD: インフラを再現可能かつ安全に運用
- **Stage 16** Observability / SRE / Reliability: SLI/SLO・監視・インシデント復旧を実践
- **Stage 17** System Design: 性能・費用・信頼性の判断を説明
- **Stage 18** Production-Scale Engineer Growth Platform: 既存サービスを実運用レベルに進化
- **Stage 19** Advanced Specialization: Platform/SRE優先→AI/ML Systems将来

## 科目別・単元別シラバス

### 01. プログラミング・Go / Programming / Go

**既存Stage対応:** 0,1,8  |  **優先度:** 必修  |  **単元数:** 24

#### SYL-01-01 — プログラム実行の全体像

- **学習範囲:** ソース/コンパイル/リンク/バイナリ/プロセス
- **到達目標 / 実技試験:** 独力で：Goの小プログラムをビルドし実行ファイルまで説明

#### SYL-01-02 — Goの開発環境

- **学習範囲:** go mod/go build/go run/go test/GOPATH/GOROOT
- **到達目標 / 実技試験:** 独力で：依存を含む新規モジュールをCLIで構築

#### SYL-01-03 — 値と型

- **学習範囲:** 基本型/型変換/ゼロ値/定数/型推論
- **到達目標 / 実技試験:** 独力で：不正変換やオーバーフローを予測しテスト

#### SYL-01-04 — 制御構文とスコープ

- **学習範囲:** if/for/switch/defer/シャドーイング
- **到達目標 / 実技試験:** 独力で：制御フローと変数寿命をトレース

#### SYL-01-05 — 関数と値の受け渡し

- **学習範囲:** 多値返却/名前付き戻り値/クロージャ/引数評価
- **到達目標 / 実技試験:** 独力で：呼び出し順とキャプチャを説明

#### SYL-01-06 — ポインタとエスケープ

- **学習範囲:** アドレス/参照/値コピー/escape analysis
- **到達目標 / 実技試験:** 独力で：Goのメモリ挙動を実験し比較

#### SYL-01-07 — 配列とスライス

- **学習範囲:** len/cap/基底配列/append/copy/共有
- **到達目標 / 実技試験:** 独力で：スライスの別名参照と再割当を実験

#### SYL-01-08 — マップとハッシュ

- **学習範囲:** map操作/順序保証なし/zero value/比較可能性
- **到達目標 / 実技試験:** 独力で：辞書型の誤使用ケースをテスト

#### SYL-01-09 — 文字列とUnicode

- **学習範囲:** UTF-8/byte/rune/正規化/長さ
- **到達目標 / 実技試験:** 独力で：多言語テキストを正しく処理

#### SYL-01-10 — 構造体とメソッド

- **学習範囲:** メソッド集合/ポインタレシーバ/埋め込み
- **到達目標 / 実技試験:** 独力で：受信者の使い分けを実装

#### SYL-01-11 — インターフェース

- **学習範囲:** 暗黙の実装/動的型/nil interface/依存逆転
- **到達目標 / 実技試験:** 独力で：最小インターフェースに置換してテスト

#### SYL-01-12 — Genericsと型制約

- **学習範囲:** 型パラメータ/constraints/型推論/コスト
- **到達目標 / 実技試験:** 独力で：型安全な汎用コンテナを実装

#### SYL-01-13 — エラー設計

- **学習範囲:** errors.Is/As/wrapping/sentinel/独自型
- **到達目標 / 実技試験:** 独力で：原因を失わないエラー連鎖を設計

#### SYL-01-14 — リソース管理

- **学習範囲:** defer/Close/所有権/リーク/ファイル
- **到達目標 / 実技試験:** 独力で：失敗経路でCloseされることをテスト

#### SYL-01-15 — 標準ライブラリ探索

- **学習範囲:** io/bytes/strings/time/context/net/http
- **到達目標 / 実技試験:** 独力で：外部フレームワークなしで課題実装

#### SYL-01-16 — テスト基礎

- **学習範囲:** table-driven tests/subtests/fixtures
- **到達目標 / 実技試験:** 独力で：境界値と正常・異常系をカバー

#### SYL-01-17 — Fuzz・Benchmark

- **学習範囲:** fuzz/bench/coverage/pprof
- **到達目標 / 実技試験:** 独力で：不変条件の破壊と計測を再現

#### SYL-01-18 — 並行処理入門

- **学習範囲:** goroutine/channel/select/waitgroup
- **到達目標 / 実技試験:** 独力で：ジョブ並列化と終了制御を実装

#### SYL-01-19 — 同期とレース

- **学習範囲:** mutex/RWMutex/atomic/race detector
- **到達目標 / 実技試験:** 独力で：データ競合を再現し修正

#### SYL-01-20 — キャンセル

- **学習範囲:** context/cancel/deadline/伝播
- **到達目標 / 実技試験:** 独力で：HTTP切断が下流処理に伝播することを実験

#### SYL-01-21 — メモリ管理とGC

- **学習範囲:** heap/stack/GC/allocations/escape
- **到達目標 / 実技試験:** 独力で：pprofで割当を特定し削減

#### SYL-01-22 — ランタイムとスケジューラ

- **学習範囲:** G/M/P/safepoints/work stealing
- **到達目標 / 実技試験:** 独力で：並行処理の実行を観測し説明

#### SYL-01-23 — 境界とAPI設計

- **学習範囲:** パッケージ境界/公開API/互換性/依存
- **到達目標 / 実技試験:** 独力で：既存モジュールを安全に再構成

#### SYL-01-24 — Goプロダクション品質

- **学習範囲:** 設定/ログ/シャットダウン/プロファイル
- **到達目標 / 実技試験:** 独力で：小サービスを失敗含めて運用

### 02. データ構造・アルゴリズム / Algorithms & Data Structures

**既存Stage対応:** 並行DSA  |  **優先度:** 必修  |  **単元数:** 25

#### SYL-02-01 — 漸近計算量

- **学習範囲:** Big-O/Ω/Θ/最悪/平均/償却
- **到達目標 / 実技試験:** 独力で：複数実装の時間空間を評価

#### SYL-02-02 — 正しさの証明

- **学習範囲:** ループ不変条件/帰納法/反例
- **到達目標 / 実技試験:** 独力で：探索アルゴリズムの不変条件を記述

#### SYL-02-03 — 配列・文字列

- **学習範囲:** 走査/二分探索/回転/部分配列
- **到達目標 / 実技試験:** 独力で：境界値を含めて独力実装

#### SYL-02-04 — ハッシュ集合と辞書

- **学習範囲:** 衝突/負荷率/期待計算量
- **到達目標 / 実技試験:** 独力で：頻度集計と衝突の説明

#### SYL-02-05 — Two Pointers

- **学習範囲:** 整列配列/左右ポインタ/区間縮小
- **到達目標 / 実技試験:** 独力で：終了条件を説明して実装

#### SYL-02-06 — Sliding Window

- **学習範囲:** 固定長/可変長/頻度カウント
- **到達目標 / 実技試験:** 独力で：最小・最大区間問題を解く

#### SYL-02-07 — Prefix Sum / Difference

- **学習範囲:** 累積和/区間和/差分配列
- **到達目標 / 実技試験:** 独力で：多数の区間クエリを効率化

#### SYL-02-08 — スタック・キュー・Deque

- **学習範囲:** LIFO/FIFO/単調スタック/単調キュー
- **到達目標 / 実技試験:** 独力で：典型問題を配列で実装

#### SYL-02-09 — Linked List

- **学習範囲:** 単方向/双方向/反転/サイクル
- **到達目標 / 実技試験:** 独力で：参照変更を紙で追って実装

#### SYL-02-10 — 再帰とバックトラック

- **学習範囲:** 状態空間/枝刈り/復元/探索木
- **到達目標 / 実技試験:** 独力で：探索順と状態復元を説明

#### SYL-02-11 — 木の走査

- **学習範囲:** DFS/BFS/前中後順/再帰と反復
- **到達目標 / 実技試験:** 独力で：手書きとコードで走査結果を一致

#### SYL-02-12 — BSTと平衡木

- **学習範囲:** 不変条件/AVL・RBの概念/順序統計
- **到達目標 / 実技試験:** 独力で：基本操作を実装し最悪ケース説明

#### SYL-02-13 — Heap / Priority Queue

- **学習範囲:** binary heap/heapify/top-k
- **到達目標 / 実技試験:** 独力で：ヒープを自作して操作を検証

#### SYL-02-14 — Trieと文字列索引

- **学習範囲:** prefix tree/検索/メモリコスト
- **到達目標 / 実技試験:** 独力で：プレフィックス検索を実装

#### SYL-02-15 — グラフ表現

- **学習範囲:** 隣接リスト/行列/有向・無向/重み
- **到達目標 / 実技試験:** 独力で：ユースケースに合う表現を比較

#### SYL-02-16 — グラフ探索

- **学習範囲:** BFS/DFS/訪問状態/連結成分
- **到達目標 / 実技試験:** 独力で：最短辺数と到達可能性を計算

#### SYL-02-17 — 最短経路

- **学習範囲:** Dijkstra/Bellman-Ford/負辺
- **到達目標 / 実技試験:** 独力で：入力条件に応じて方式選択

#### SYL-02-18 — トポロジカルソート

- **学習範囲:** DAG/Kahn/依存関係/サイクル
- **到達目標 / 実技試験:** 独力で：ジョブ依存順を求める

#### SYL-02-19 — Union-Find / MST

- **学習範囲:** path compression/union by rank/Kruskal
- **到達目標 / 実技試験:** 独力で：連結性と最小全域木を実装

#### SYL-02-20 — 動的計画法

- **学習範囲:** 状態定義/遷移/メモ化/表
- **到達目標 / 実技試験:** 独力で：最適部分構造を導出して実装

#### SYL-02-21 — Greedyと証明

- **学習範囲:** 交換論法/局所最適/反例
- **到達目標 / 実技試験:** 独力で：Greedyの適用可否を証明

#### SYL-02-22 — 探索技法

- **学習範囲:** 二分探索/境界探索/二分探索on answer
- **到達目標 / 実技試験:** 独力で：単調性の証明を伴って解く

#### SYL-02-23 — 文字列照合

- **学習範囲:** KMP/Z法/Rabin-Karp/rolling hash
- **到達目標 / 実技試験:** 独力で：文字列照合を実装・比較

#### SYL-02-24 — 高度DS

- **学習範囲:** Fenwick/Segment Tree/interval queries
- **到達目標 / 実技試験:** 独力で：更新とクエリの計算量を計測

#### SYL-02-25 — アルゴリズム選定

- **学習範囲:** 制約/入力規模/性能/可読性
- **到達目標 / 実技試験:** 独力で：同じ問題を2手法で比較

### 03. 数学・論理・確率統計 / Mathematics & Logic

**既存Stage対応:** 並行基礎,19  |  **優先度:** 基礎必修/専門で拡張  |  **単元数:** 20

#### SYL-03-01 — 命題論理

- **学習範囲:** 論理式/含意/真理値表/De Morgan
- **到達目標 / 実技試験:** 独力で：仕様を論理式で表現し検証

#### SYL-03-02 — 述語論理と量化

- **学習範囲:** ∀/∃/反例/前提と結論
- **到達目標 / 実技試験:** 独力で：要件の曖昧さを形式化

#### SYL-03-03 — 集合・関係・関数

- **学習範囲:** 集合演算/同値関係/写像/部分順序
- **到達目標 / 実技試験:** 独力で：DBモデルとAPI仕様に適用

#### SYL-03-04 — 証明技法

- **学習範囲:** 直接/背理/帰納/構成的証明
- **到達目標 / 実技試験:** 独力で：アルゴリズムの正しさを証明

#### SYL-03-05 — 組合せ論

- **学習範囲:** 順列/組合せ/包除/鳩の巣
- **到達目標 / 実技試験:** 独力で：状態数とケース数を算出

#### SYL-03-06 — 漸化式

- **学習範囲:** 再帰関係/マスター定理/成長率
- **到達目標 / 実技試験:** 独力で：分割統治の計算量を求める

#### SYL-03-07 — グラフ理論

- **学習範囲:** 有向グラフ/連結/木/マッチング
- **到達目標 / 実技試験:** 独力で：システム依存関係を数学的に扱う

#### SYL-03-08 — 整数論と剰余

- **学習範囲:** mod/素数/互除法/合同
- **到達目標 / 実技試験:** 独力で：ハッシュや暗号の基礎を説明

#### SYL-03-09 — 離散確率

- **学習範囲:** 確率変数/条件付き確率/Bayes/独立性
- **到達目標 / 実技試験:** 独力で：障害確率の前提を明記して計算

#### SYL-03-10 — 統計推定

- **学習範囲:** 母集団/標本/平均/分散/区間推定
- **到達目標 / 実技試験:** 独力で：計測の不確実性を示す

#### SYL-03-11 — 仮説検定

- **学習範囲:** p値/効果量/多重検定/検出力
- **到達目標 / 実技試験:** 独力で：A/Bテストの結論を検討

#### SYL-03-12 — 確率分布

- **学習範囲:** Bernoulli/Binomial/Poisson/Normal
- **到達目標 / 実技試験:** 独力で：リクエスト到着等をモデル化

#### SYL-03-13 — 線形代数

- **学習範囲:** ベクトル/行列/線形変換/内積
- **到達目標 / 実技試験:** 独力で：計算を手実装し次元を説明

#### SYL-03-14 — 行列演算

- **学習範囲:** 逆行列/固有値/SVD/数値安定性
- **到達目標 / 実技試験:** 独力で：行列処理の意味と制約を説明

#### SYL-03-15 — 微分積分

- **学習範囲:** 微分/偏微分/連鎖律/勾配
- **到達目標 / 実技試験:** 独力で：簡単な損失関数を微分

#### SYL-03-16 — 最適化

- **学習範囲:** 勾配降下/凸性/学習率/制約
- **到達目標 / 実技試験:** 独力で：小さな最適化問題を実装

#### SYL-03-17 — 情報理論

- **学習範囲:** エントロピー/情報量/圧縮/相互情報
- **到達目標 / 実技試験:** 独力で：符号化と情報量の関係を説明

#### SYL-03-18 — 待ち行列理論

- **学習範囲:** Little's Law/到着率/サービス率/飽和
- **到達目標 / 実技試験:** 独力で：バックログと待機時間を推定

#### SYL-03-19 — 数値計算

- **学習範囲:** 浮動小数点/丸め/誤差伝播/安定性
- **到達目標 / 実技試験:** 独力で：誤差を再現し防止策を説明

#### SYL-03-20 — 形式手法入門

- **学習範囲:** 不変条件/状態遷移/前後条件/モデル検査
- **到達目標 / 実技試験:** 独力で：状態機械の安全性を検証

### 04. コンピュータ構成・C・メモリ / Computer Architecture & C

**既存Stage対応:** 3,4  |  **優先度:** 必修  |  **単元数:** 18

#### SYL-04-01 — 数の表現

- **学習範囲:** 2進/16進/符号付き整数/補数/オーバーフロー
- **到達目標 / 実技試験:** 独力で：表現と演算結果を説明

#### SYL-04-02 — ビット演算

- **学習範囲:** mask/shift/bitfield/endian
- **到達目標 / 実技試験:** 独力で：バイナリ形式を自作パース

#### SYL-04-03 — 文字コード

- **学習範囲:** ASCII/Unicode/UTF-8/正規化
- **到達目標 / 実技試験:** 独力で：文字列のバイト列を解析

#### SYL-04-04 — 浮動小数点

- **学習範囲:** IEEE 754/NaN/丸め/桁落ち
- **到達目標 / 実技試験:** 独力で：実数と浮動小数の差を実験

#### SYL-04-05 — 論理回路

- **学習範囲:** ゲート/加算器/組合せ/順序回路
- **到達目標 / 実技試験:** 独力で：簡易ALUの動作を説明

#### SYL-04-06 — CPU命令セット

- **学習範囲:** register/ISA/assembly/ABI
- **到達目標 / 実技試験:** 独力で：簡単なCを逆アセンブル

#### SYL-04-07 — コンパイルとリンク

- **学習範囲:** preprocess/compiler/assembler/linker/ELF
- **到達目標 / 実技試験:** 独力で：生成物とシンボルを調査

#### SYL-04-08 — Cのポインタ

- **学習範囲:** 配列/ポインタ算術/有効領域/UB
- **到達目標 / 実技試験:** 独力で：境界破壊を検出し修正

#### SYL-04-09 — スタック・ヒープ

- **学習範囲:** stack frame/heap/静的領域/寿命
- **到達目標 / 実技試験:** 独力で：呼出しとメモリ配置を図示

#### SYL-04-10 — メモリ割当

- **学習範囲:** malloc/free/allocator/断片化
- **到達目標 / 実技試験:** 独力で：簡易アロケータを実装

#### SYL-04-11 — メモリ安全性

- **学習範囲:** UAF/二重解放/BOF/初期化忘れ
- **到達目標 / 実技試験:** 独力で：ASan/Valgrindで検出

#### SYL-04-12 — キャッシュ階層

- **学習範囲:** L1-L3/locality/cache line/false sharing
- **到達目標 / 実技試験:** 独力で：アクセスパターンを計測

#### SYL-04-13 — パイプライン

- **学習範囲:** 分岐予測/アウトオブオーダー/ハザード
- **到達目標 / 実技試験:** 独力で：CPU性能への影響を説明

#### SYL-04-14 — 仮想記憶とMMU

- **学習範囲:** ページテーブル/TLB/page fault
- **到達目標 / 実技試験:** 独力で：仮想→物理変換を説明

#### SYL-04-15 — 割り込みとDMA

- **学習範囲:** interrupt/trap/DMA/device controller
- **到達目標 / 実技試験:** 独力で：I/O通知経路を追う

#### SYL-04-16 — メモリモデル

- **学習範囲:** atomic/fences/可視性/ordering
- **到達目標 / 実技試験:** 独力で：並行コードの順序保証を説明

#### SYL-04-17 — ディスク/SSD

- **学習範囲:** HDD/SSD/ページ/永続化/書込増幅
- **到達目標 / 実技試験:** 独力で：ストレージ特性とDBを接続

#### SYL-04-18 — 性能測定

- **学習範囲:** perf/cache misses/branch misses/benchmark
- **到達目標 / 実技試験:** 独力で：推測でなく測定値で説明

### 05. OS・Linux / Operating Systems & Linux

**既存Stage対応:** 5,8  |  **優先度:** 必修  |  **単元数:** 20

#### SYL-05-01 — OSの役割

- **学習範囲:** 特権分離/カーネル空間/ユーザー空間/ABI
- **到達目標 / 実技試験:** 独力で：syscallを経由する処理を追跡

#### SYL-05-02 — プロセスの生成と終了

- **学習範囲:** fork/exec/wait/exit/状態遷移
- **到達目標 / 実技試験:** 独力で：親子関係を観測

#### SYL-05-03 — スレッド

- **学習範囲:** user/kernel threads/共有メモリ/コンテキスト切替
- **到達目標 / 実技試験:** 独力で：競合と同期を説明

#### SYL-05-04 — スケジューリング

- **学習範囲:** CPU-bound/I/O-bound/優先度/公平性
- **到達目標 / 実技試験:** 独力で：負荷別に実行状態を観測

#### SYL-05-05 — 仮想メモリ

- **学習範囲:** address space/page table/TLB/COW
- **到達目標 / 実技試験:** 独力で：プロセス分離を実験

#### SYL-05-06 — ページングとメモリ圧力

- **学習範囲:** swap/OOM/page fault/cgroup limit
- **到達目標 / 実技試験:** 独力で：メモリ圧力を検知

#### SYL-05-07 — ファイルシステム

- **学習範囲:** inode/dentry/path/filesystem mount
- **到達目標 / 実技試験:** 独力で：ファイルとディレクトリの構造を説明

#### SYL-05-08 — 永続化とI/O

- **学習範囲:** page cache/writeback/fsync/direct I/O
- **到達目標 / 実技試験:** 独力で：保存保証の違いを実験

#### SYL-05-09 — FD・パイプ・シグナル

- **学習範囲:** FD/pipe/dup/close/SIGTERM/SIGKILL
- **到達目標 / 実技試験:** 独力で：IPCと終了処理を実装

#### SYL-05-10 — 権限とユーザー

- **学習範囲:** UID/GID/permission/ACL/capabilities
- **到達目標 / 実技試験:** 独力で：最小権限でサービスを実行

#### SYL-05-11 — Namespaces

- **学習範囲:** pid/net/mount/user/uts
- **到達目標 / 実技試験:** 独力で：隔離される資源を実験

#### SYL-05-12 — Cgroups

- **学習範囲:** CPU/memory/pids/I/O limits
- **到達目標 / 実技試験:** 独力で：資源制限の挙動を観測

#### SYL-05-13 — Linux Networking

- **学習範囲:** socket/epoll/nonblocking/accept backlog
- **到達目標 / 実技試験:** 独力で：多数接続のイベント処理を実装

#### SYL-05-14 — 同期原語

- **学習範囲:** mutex/semaphore/futex/deadlock
- **到達目標 / 実技試験:** 独力で：デッドロックを再現

#### SYL-05-15 — syscall追跡

- **学習範囲:** strace/lsof/ss/procfs
- **到達目標 / 実技試験:** 独力で：意図と実行システムコールを照合

#### SYL-05-16 — パフォーマンス診断

- **学習範囲:** top/pidstat/iostat/perf/pressure metrics
- **到達目標 / 実技試験:** 独力で：CPU/メモリ/I/Oの病巣を切り分け

#### SYL-05-17 — サービス管理

- **学習範囲:** systemd/unit/journal/起動依存
- **到達目標 / 実技試験:** 独力で：サービス自動起動と障害復旧を構成

#### SYL-05-18 — シェルと自動化

- **学習範囲:** bash/パイプ/終了コード/trap
- **到達目標 / 実技試験:** 独力で：失敗に強い保守スクリプトを作成

#### SYL-05-19 — Container内部

- **学習範囲:** chroot/namespace/cgroup/seccomp/rootless
- **到達目標 / 実技試験:** 独力で：コンテナとVMの差を説明

#### SYL-05-20 — OSセキュリティ

- **学習範囲:** ASLR/NX/seccomp/AppArmor/SELinux概念
- **到達目標 / 実技試験:** 独力で：防御層と限界を説明

### 06. ネットワーク / Networking & Internet

**既存Stage対応:** 6  |  **優先度:** 必修  |  **単元数:** 20

#### SYL-06-01 — ネットワークの全体像

- **学習範囲:** 階層モデル/カプセル化/フレーム/パケット
- **到達目標 / 実技試験:** 独力で：HTTP要求を各層でトレース

#### SYL-06-02 — 物理・データリンク

- **学習範囲:** ビット転送/Ethernet/MAC/MTU/FCS
- **到達目標 / 実技試験:** 独力で：Ethernetフレームを説明

#### SYL-06-03 — L2スイッチング

- **学習範囲:** MAC学習/VLAN/ARP/ブロードキャスト
- **到達目標 / 実技試験:** 独力で：同一サブネット通信を追跡

#### SYL-06-04 — IPv4/IPv6

- **学習範囲:** CIDR/subnetting/ルーティング/ICMP/ND
- **到達目標 / 実技試験:** 独力で：パケット経路を特定

#### SYL-06-05 — NATとファイアウォール

- **学習範囲:** SNAT/DNAT/conntrack/ACL
- **到達目標 / 実技試験:** 独力で：通信可能性を検証

#### SYL-06-06 — TCP接続確立

- **学習範囲:** 3-way handshake/sequence/ack/MSS
- **到達目標 / 実技試験:** 独力で：pcapから状態遷移を説明

#### SYL-06-07 — TCP信頼性

- **学習範囲:** retransmission/RTT/flow control/congestion control
- **到達目標 / 実技試験:** 独力で：ロス時の挙動を計測

#### SYL-06-08 — TCP終了と状態

- **学習範囲:** FIN/RST/TIME_WAIT/half-open
- **到達目標 / 実技試験:** 独力で：socket状態の原因を分析

#### SYL-06-09 — UDP・QUIC

- **学習範囲:** datagram/再送の責任/QUIC streams/HTTP3
- **到達目標 / 実技試験:** 独力で：TCPとQUICの選択を説明

#### SYL-06-10 — DNS

- **学習範囲:** authoritative/recursive/TTL/cache/CNAME/negative cache
- **到達目標 / 実技試験:** 独力で：名前解決チェーンを追う

#### SYL-06-11 — HTTP/1.1

- **学習範囲:** request/response/headers/connection reuse/chunking
- **到達目標 / 実技試験:** 独力で：HTTPパーサを試作

#### SYL-06-12 — HTTP/2・HTTP/3

- **学習範囲:** multiplexing/stream/flow control/head-of-line
- **到達目標 / 実技試験:** 独力で：プロトコルの違いを比較

#### SYL-06-13 — TLS/PKI

- **学習範囲:** handshake/certificate/CA/SNI/ALPN
- **到達目標 / 実技試験:** 独力で：TLS接続を観察し失敗原因を特定

#### SYL-06-14 — Proxy/Load Balancer

- **学習範囲:** reverse proxy/L4/L7/health check
- **到達目標 / 実技試験:** 独力で：構成して接続・転送を追跡

#### SYL-06-15 — WebSocket・SSE

- **学習範囲:** upgrade/長期接続/push/backpressure
- **到達目標 / 実技試験:** 独力で：通知ストリームを実装

#### SYL-06-16 — CDNとキャッシュ

- **学習範囲:** edge/cache-control/ETag/invalidation
- **到達目標 / 実技試験:** 独力で：キャッシュ経路を検証

#### SYL-06-17 — モバイル・不安定回線

- **学習範囲:** loss/jitter/roaming/再接続
- **到達目標 / 実技試験:** 独力で：高遅延・切断環境を再現

#### SYL-06-18 — ネットワーク診断

- **学習範囲:** tcpdump/Wireshark/dig/traceroute/ss/curl
- **到達目標 / 実技試験:** 独力で：通信障害を層別に切り分け

#### SYL-06-19 — Timeout/Retry

- **学習範囲:** connect/read/idle timeout/backoff/jitter
- **到達目標 / 実技試験:** 独力で：再試行増幅を再現

#### SYL-06-20 — ゼロトラスト/境界

- **学習範囲:** mTLS/VPN/service identity/network policy
- **到達目標 / 実技試験:** 独力で：認証とネットワーク制限を比較

### 07. データベース・ストレージ / Databases & Storage

**既存Stage対応:** 7  |  **優先度:** 必修  |  **単元数:** 22

#### SYL-07-01 — 関係モデル

- **学習範囲:** relation/tuple/key/functional dependency
- **到達目標 / 実技試験:** 独力で：要件を表へ写像

#### SYL-07-02 — SQLの基礎

- **学習範囲:** DDL/DML/filter/join/group
- **到達目標 / 実技試験:** 独力で：業務集計クエリを実装

#### SYL-07-03 — 集合とSQL意味論

- **学習範囲:** NULL/3値論理/袋集合/集合演算
- **到達目標 / 実技試験:** 独力で：直感との違いを実験

#### SYL-07-04 — スキーマと正規化

- **学習範囲:** 1NF-BCNF/参照整合性/制約
- **到達目標 / 実技試験:** 独力で：冗長性と整合性を比較

#### SYL-07-05 — Postgres型

- **学習範囲:** numeric/timestamp/jsonb/uuid/enum
- **到達目標 / 実技試験:** 独力で：型選択のリスクを説明

#### SYL-07-06 — インデックス基本

- **学習範囲:** B-tree/複合/unique/selectivity
- **到達目標 / 実技試験:** 独力で：実行計画との関係を説明

#### SYL-07-07 — 多様なインデックス

- **学習範囲:** GIN/GiST/BRIN/部分・式インデックス
- **到達目標 / 実技試験:** 独力で：用途別ベンチマークを実施

#### SYL-07-08 — クエリプランナ

- **学習範囲:** EXPLAIN/統計/コストモデル/scan/join
- **到達目標 / 実技試験:** 独力で：遅いSQLを実測で改善

#### SYL-07-09 — トランザクション

- **学習範囲:** ACID/COMMIT/ROLLBACK/境界
- **到達目標 / 実技試験:** 独力で：複数更新を原子的に実装

#### SYL-07-10 — 分離レベル

- **学習範囲:** Read Committed/Repeatable Read/Serializable/anomaly
- **到達目標 / 実技試験:** 独力で：異常を再現しレベル比較

#### SYL-07-11 — MVCC

- **学習範囲:** snapshot/tuple version/vacuum/bloat
- **到達目標 / 実技試験:** 独力で：読み書きが競合する仕組みを説明

#### SYL-07-12 — ロックと競合

- **学習範囲:** row/table/advisory/deadlock/lock wait
- **到達目標 / 実技試験:** 独力で：deadlockを検出・解消

#### SYL-07-13 — 永続化

- **学習範囲:** WAL/checkpoint/fsync/crash recovery
- **到達目標 / 実技試験:** 独力で：クラッシュ後の整合性を検証

#### SYL-07-14 — ストレージ内部

- **学習範囲:** heap pages/TOAST/buffer cache
- **到達目標 / 実技試験:** 独力で：サイズとI/Oの原因を説明

#### SYL-07-15 — 接続とプール

- **学習範囲:** connection lifecycle/pool saturation/pooling modes
- **到達目標 / 実技試験:** 独力で：プール枯渇を再現

#### SYL-07-16 — スキーママイグレーション

- **学習範囲:** versioning/expand-contract/backfill/rollback
- **到達目標 / 実技試験:** 独力で：稼働中を想定して移行を検証

#### SYL-07-17 — バックアップ復旧

- **学習範囲:** logical/physical backup/PITR/RPO/RTO
- **到達目標 / 実技試験:** 独力で：別環境復元と検証

#### SYL-07-18 — レプリケーション

- **学習範囲:** physical/logical replication/lag/failover
- **到達目標 / 実技試験:** 独力で：ラグと不整合リスクを分析

#### SYL-07-19 — パーティショニング

- **学習範囲:** range/list/hash/hot partition
- **到達目標 / 実技試験:** 独力で：データ規模に応じた方式比較

#### SYL-07-20 — データモデル選択

- **学習範囲:** RDB/Key-value/Document/Search/Time-series
- **到達目標 / 実技試験:** 独力で：要件から採用理由を述べる

#### SYL-07-21 — データ保護

- **学習範囲:** RLS/role/credential/audit/encryption
- **到達目標 / 実技試験:** 独力で：テナント隔離テストを実施

#### SYL-07-22 — 運用監視

- **学習範囲:** slow query/pg_stat/locks/autovacuum
- **到達目標 / 実技試験:** 独力で：DB障害の調査手順を作る

### 08. バックエンド開発 / Backend Engineering

**既存Stage対応:** 1,2,10,13  |  **優先度:** 最優先  |  **単元数:** 24

#### SYL-08-01 — HTTPサーバーをゼロから

- **学習範囲:** TCP accept/request parser/response encoding
- **到達目標 / 実技試験:** 独力で：net/http前のミニサーバーを構築

#### SYL-08-02 — Go net/http

- **学習範囲:** Handler/middleware/server lifecycle
- **到達目標 / 実技試験:** 独力で：最小APIを標準ライブラリで作る

#### SYL-08-03 — ルーティングとmiddleware

- **学習範囲:** path/method/chain/順序
- **到達目標 / 実技試験:** 独力で：自前routerとmiddlewareを実装

#### SYL-08-04 — API contract

- **学習範囲:** resource/operation/schema/error model
- **到達目標 / 実技試験:** 独力で：OpenAPIで一貫した契約を記述

#### SYL-08-05 — RESTの設計

- **学習範囲:** HTTP semantics/idempotency/status/headers
- **到達目標 / 実技試験:** 独力で：更新系APIの仕様を設計

#### SYL-08-06 — 入力検証

- **学習範囲:** schema validation/境界値/型/サイズ
- **到達目標 / 実技試験:** 独力で：無効入力で不変条件を保持

#### SYL-08-07 — 認証

- **学習範囲:** session/cookie/JWT/OAuth2/OIDC
- **到達目標 / 実技試験:** 独力で：用途別に正しい認証を設計

#### SYL-08-08 — 認可

- **学習範囲:** RBAC/ABAC/BOLA/tenant isolation
- **到達目標 / 実技試験:** 独力で：越権アクセスの拒否テスト

#### SYL-08-09 — 永続化境界

- **学習範囲:** repository/transaction/unit-of-work概念
- **到達目標 / 実技試験:** 独力で：DBとサービスの責任を分離

#### SYL-08-10 — エラー処理

- **学習範囲:** typed error/retryable error/public error
- **到達目標 / 実技試験:** 独力で：原因をログに残し利用者へ安全に返す

#### SYL-08-11 — ConfigとSecret

- **学習範囲:** 環境変数/secret rotation/config validation
- **到達目標 / 実技試験:** 独力で：設定不備で安全に起動失敗

#### SYL-08-12 — バックグラウンド処理

- **学習範囲:** worker/jobs/scheduling/retry/lease
- **到達目標 / 実技試験:** 独力で：再起動や重複実行に耐える

#### SYL-08-13 — 非同期通信

- **学習範囲:** queue/events/pubsub/Webhooks
- **到達目標 / 実技試験:** 独力で：配送保証と重複処理をテスト

#### SYL-08-14 — Cache

- **学習範囲:** TTL/key design/invalidation/stampede
- **到達目標 / 実技試験:** 独力で：キャッシュ破棄時の整合性を検証

#### SYL-08-15 — API形態比較

- **学習範囲:** REST/gRPC/GraphQL/WebSocket
- **到達目標 / 実技試験:** 独力で：要件別に選択を説明

#### SYL-08-16 — レート制御

- **学習範囲:** rate limiting/quotas/concurrency limits
- **到達目標 / 実技試験:** 独力で：過負荷時の劣化を再現

#### SYL-08-17 — バックプレッシャー

- **学習範囲:** bounded queue/load shedding/circuit breaker
- **到達目標 / 実技試験:** 独力で：過負荷を外側に伝播

#### SYL-08-18 — Timeと整合性

- **学習範囲:** UTC/time zones/clock skew/TTL
- **到達目標 / 実技試験:** 独力で：時刻依存の不具合をテスト

#### SYL-08-19 — ページネーション

- **学習範囲:** cursor/offset/sort stability/filters
- **到達目標 / 実技試験:** 独力で：データ追加中の整合性を検証

#### SYL-08-20 — Observability標準実装

- **学習範囲:** structured logs/request ID/metrics/traces
- **到達目標 / 実技試験:** 独力で：障害要因まで追跡

#### SYL-08-21 — Graceful shutdown

- **学習範囲:** signal/context/inflight requests/order
- **到達目標 / 実技試験:** 独力で：再起動中のデータ損失を防止

#### SYL-08-22 — 負荷・性能

- **学習範囲:** latency p95/p99/throughput/pprof
- **到達目標 / 実技試験:** 独力で：最適化前後の測定値を提示

#### SYL-08-23 — 互換性・移行

- **学習範囲:** API versioning/contract tests/deprecation
- **到達目標 / 実技試験:** 独力で：旧クライアントとの互換性を試験

#### SYL-08-24 — 運用に耐えるリリース

- **学習範囲:** migration/health/readiness/rollback
- **到達目標 / 実技試験:** 独力で：故障注入を伴う安全なリリース

### 09. ソフトウェア工学・品質 / Software Engineering

**既存Stage対応:** 9,10,12,17,18,並行Workflow  |  **優先度:** 必修  |  **単元数:** 23

#### SYL-09-01 — 要求分析

- **学習範囲:** stakeholder/problem framing/user stories/受入条件
- **到達目標 / 実技試験:** 独力で：曖昧な要求を検証可能な仕様へ変換

#### SYL-09-02 — 非機能要件

- **学習範囲:** performance/reliability/security/cost/maintainability
- **到達目標 / 実技試験:** 独力で：測定可能なNFRと優先度を設定

#### SYL-09-03 — 制約・不変条件

- **学習範囲:** domain invariants/preconditions/postconditions
- **到達目標 / 実技試験:** 独力で：失敗時も守るルールを列挙

#### SYL-09-04 — モデリング

- **学習範囲:** domain model/state machine/sequence diagram/ERD
- **到達目標 / 実技試験:** 独力で：複雑な振る舞いを図とテストで表現

#### SYL-09-05 — 関心の分離

- **学習範囲:** cohesion/coupling/modules/boundaries
- **到達目標 / 実技試験:** 独力で：変更影響の範囲を説明

#### SYL-09-06 — 設計原則

- **学習範囲:** SOLID/DRY/KISS/YAGNI/依存逆転
- **到達目標 / 実技試験:** 独力で：採用と不採用の理由を説明

#### SYL-09-07 — OOP/FP設計

- **学習範囲:** composition/encapsulation/immutable/pure functions
- **到達目標 / 実技試験:** 独力で：状態管理と副作用の設計を比較

#### SYL-09-08 — アーキテクチャ

- **学習範囲:** layered/hexagonal/clean/modular monolith
- **到達目標 / 実技試験:** 独力で：境界の異なる2案を比較

#### SYL-09-09 — DDD入門

- **学習範囲:** entity/value object/aggregate/bounded context
- **到達目標 / 実技試験:** 独力で：ビジネス不変条件を設計

#### SYL-09-10 — API・イベント設計

- **学習範囲:** contract-first/schema evolution/consumer impact
- **到達目標 / 実技試験:** 独力で：互換性変更をテスト

#### SYL-09-11 — 設計の記録

- **学習範囲:** ADR/RFC/design review/decision log
- **到達目標 / 実技試験:** 独力で：代替案を比較したADRを残す

#### SYL-09-12 — Gitと履歴設計

- **学習範囲:** branch/rebase/merge/commit bisect/restore
- **到達目標 / 実技試験:** 独力で：バグ導入commitを特定

#### SYL-09-13 — コードレビュー

- **学習範囲:** correctness/complexity/security/evidence
- **到達目標 / 実技試験:** 独力で：指摘の理由と修正を示す

#### SYL-09-14 — リファクタリング

- **学習範囲:** characterization tests/技術的負債/段階変更
- **到達目標 / 実技試験:** 独力で：振る舞い維持をテスト

#### SYL-09-15 — テストピラミッド

- **学習範囲:** unit/integration/contract/e2e/適用判断
- **到達目標 / 実技試験:** 独力で：対象ごとに適切なテストを選択

#### SYL-09-16 — テスト設計

- **学習範囲:** 境界値/状態遷移/プロパティ/fuzz/mutation
- **到達目標 / 実技試験:** 独力で：バグを先に再現するテストを書く

#### SYL-09-17 — CI/CD品質ゲート

- **学習範囲:** lint/typecheck/test/scan/build/release
- **到達目標 / 実技試験:** 独力で：失敗時にデプロイを遮断

#### SYL-09-18 — 依存管理

- **学習範囲:** semantic versioning/lockfile/SBOM/CVE/更新
- **到達目標 / 実技試験:** 独力で：供給網の変更リスクを検証

#### SYL-09-19 — 互換性とリリース

- **学習範囲:** feature flag/canary/rollout/rollback
- **到達目標 / 実技試験:** 独力で：旧・新バージョン共存を試験

#### SYL-09-20 — 性能工学

- **学習範囲:** benchmark/profiling/load test/capacity
- **到達目標 / 実技試験:** 独力で：計測結果に基づき性能改善

#### SYL-09-21 — ドキュメント

- **学習範囲:** README/runbook/API docs/運用手順
- **到達目標 / 実技試験:** 独力で：他者が再現できる手順を作成

#### SYL-09-22 — 保守と開発生産性

- **学習範囲:** technical debt/lead time/review latency/DevEx
- **到達目標 / 実技試験:** 独力で：改善の前後を数値で比較

#### SYL-09-23 — システム設計面接

- **学習範囲:** 要件/規模/ボトルネック/妥協点
- **到達目標 / 実技試験:** 独力で：ホワイトボードで判断根拠を説明

### 10. セキュリティ / Security Engineering

**既存Stage対応:** 11,15,16  |  **優先度:** 必修  |  **単元数:** 20

#### SYL-10-01 — 脅威モデル

- **学習範囲:** assets/trust boundaries/STRIDE/abuse cases
- **到達目標 / 実技試験:** 独力で：データフローに脅威を列挙

#### SYL-10-02 — セキュリティ基礎

- **学習範囲:** CIA/least privilege/defense-in-depth/安全な既定値
- **到達目標 / 実技試験:** 独力で：設計の防御境界を説明

#### SYL-10-03 — 認証

- **学習範囲:** password hashing/MFA/session/OIDC
- **到達目標 / 実技試験:** 独力で：なりすまし経路を検証

#### SYL-10-04 — 認可

- **学習範囲:** RBAC/ABAC/tenant isolation/IDOR/BOLA
- **到達目標 / 実技試験:** 独力で：越権リクエストを自動テスト

#### SYL-10-05 — 暗号基礎

- **学習範囲:** 対称/公開鍵/hash/MAC/署名/KDF
- **到達目標 / 実技試験:** 独力で：用途に合う暗号機能を選定

#### SYL-10-06 — TLSと証明書

- **学習範囲:** PKI/証明書検証/更新/mTLS/信頼ストア
- **到達目標 / 実技試験:** 独力で：失効・不正証明書を検証

#### SYL-10-07 — Web脆弱性

- **学習範囲:** XSS/CSRF/CORS/CSP/clickjacking
- **到達目標 / 実技試験:** 独力で：攻撃経路と緩和策を試験

#### SYL-10-08 — Injection

- **学習範囲:** SQL/OS/template/NoSQL injection
- **到達目標 / 実技試験:** 独力で：パラメータ化と権限制限を検証

#### SYL-10-09 — SSRF

- **学習範囲:** URL解釈/DNS rebinding/redirect/egress
- **到達目標 / 実技試験:** 独力で：許可外宛先への送信を防止

#### SYL-10-10 — データ保護

- **学習範囲:** PII分類/暗号化/マスキング/削除/保管
- **到達目標 / 実技試験:** 独力で：データフローと保存期間を記録

#### SYL-10-11 — 秘密情報管理

- **学習範囲:** secrets/key rotation/env/vault/log redaction
- **到達目標 / 実技試験:** 独力で：キー漏えい時のローテーション実施

#### SYL-10-12 — API security

- **学習範囲:** rate limit/input bounds/replay/abuse/Bot
- **到達目標 / 実技試験:** 独力で：悪用シナリオのテスト

#### SYL-10-13 — クラウドIAM

- **学習範囲:** roles/policies/trust relationships/credential scope
- **到達目標 / 実技試験:** 独力で：最小権限設定を監査

#### SYL-10-14 — OS/Container防御

- **学習範囲:** sandbox/capabilities/seccomp/non-root
- **到達目標 / 実技試験:** 独力で：サービス権限を段階的に減らす

#### SYL-10-15 — 依存/サプライチェーン

- **学習範囲:** dependency scanning/SBOM/signing/provenance
- **到達目標 / 実技試験:** 独力で：署名・依存更新の手順を説明

#### SYL-10-16 — 安全な開発プロセス

- **学習範囲:** security review/SAST/DAST/fuzz/ASVS
- **到達目標 / 実技試験:** 独力で：リリース前の検証表を作る

#### SYL-10-17 — ロギングと監査

- **学習範囲:** audit trail/tamper evidence/alert/PII redaction
- **到達目標 / 実技試験:** 独力で：重大操作を安全に追跡

#### SYL-10-18 — インシデント対応

- **学習範囲:** 検知/封じ込め/復旧/調査/再発防止
- **到達目標 / 実技試験:** 独力で：侵害想定演習と報告書

#### SYL-10-19 — ネットワークセキュリティ

- **学習範囲:** firewall/segmentation/mTLS/zero trust
- **到達目標 / 実技試験:** 独力で：保護境界を図示

#### SYL-10-20 — 安全性とプライバシー

- **学習範囲:** privacy by design/権利/同意/最小化
- **到達目標 / 実技試験:** 独力で：要件と保持方針を定義

### 11. 分散システム / Distributed Systems

**既存Stage対応:** 13,14,17  |  **優先度:** 必修  |  **単元数:** 20

#### SYL-11-01 — 分散システムの難しさ

- **学習範囲:** 部分故障/非同期/ネットワーク分断/未知の状態
- **到達目標 / 実技試験:** 独力で：単一プロセスとの差を説明

#### SYL-11-02 — 時計と順序

- **学習範囲:** wall clock/monotonic/Lamport/clock skew
- **到達目標 / 実技試験:** 独力で：時刻依存の競合を再現

#### SYL-11-03 — RPCの限界

- **学習範囲:** timeout/retry/ambiguous outcome
- **到達目標 / 実技試験:** 独力で：成功不明状態で安全な動作を設計

#### SYL-11-04 — 配信保証

- **学習範囲:** at-most-once/at-least-once/実質exactly-once
- **到達目標 / 実技試験:** 独力で：重複と欠落を実験

#### SYL-11-05 — 冪等性

- **学習範囲:** idempotency keys/deduplication/結果永続化
- **到達目標 / 実技試験:** 独力で：二重処理を防止

#### SYL-11-06 — トランザクション境界

- **学習範囲:** local ACID/distributed transaction/saga
- **到達目標 / 実技試験:** 独力で：失敗後の整合性を設計

#### SYL-11-07 — Transactional Outbox

- **学習範囲:** dual-write/outbox/inbox/CDC
- **到達目標 / 実技試験:** 独力で：DB更新とイベントを整合させる

#### SYL-11-08 — メッセージング

- **学習範囲:** broker/consumer groups/offset/ack/DLQ
- **到達目標 / 実技試験:** 独力で：consumer crashから復旧

#### SYL-11-09 — 一貫性モデル

- **学習範囲:** strong/eventual/read-your-writes/linearizability
- **到達目標 / 実技試験:** 独力で：ユーザー観測の差を説明

#### SYL-11-10 — レプリケーション

- **学習範囲:** leader/follower/quorum/lag/read replica
- **到達目標 / 実技試験:** 独力で：故障後のデータを推論

#### SYL-11-11 — 分散合意の概念

- **学習範囲:** Raft/Paxos/quorum/failover/term
- **到達目標 / 実技試験:** 独力で：小規模のleader electionを再現

#### SYL-11-12 — CAPと可用性

- **学習範囲:** partition tolerance/consistency/availability/要件
- **到達目標 / 実技試験:** 独力で：トレードオフを具体例で説明

#### SYL-11-13 — 分散ロックとlease

- **学習範囲:** fencing token/期限/競合/時刻
- **到達目標 / 実技試験:** 独力で：lease失効後の二重実行を防ぐ

#### SYL-11-14 — パーティショニング

- **学習範囲:** sharding/consistent hash/hot key/rebalance
- **到達目標 / 実技試験:** 独力で：不均等負荷への対応を設計

#### SYL-11-15 — 可観測性

- **学習範囲:** trace/correlation IDs/因果関係/event history
- **到達目標 / 実技試験:** 独力で：分散障害の経路を復元

#### SYL-11-16 — 耐障害設計

- **学習範囲:** retry budget/circuit breaker/load shedding/bulkhead
- **到達目標 / 実技試験:** 独力で：連鎖障害を抑止

#### SYL-11-17 — バックプレッシャー

- **学習範囲:** queue length/capacity/流量制御
- **到達目標 / 実技試験:** 独力で：過負荷の増幅を止める

#### SYL-11-18 — データ同期と競合

- **学習範囲:** optimistic concurrency/versioning/conflict resolution
- **到達目標 / 実技試験:** 独力で：衝突を検出・解決

#### SYL-11-19 — 分散データモデル

- **学習範囲:** CQRS/event sourcing/投影の遅延
- **到達目標 / 実技試験:** 独力で：適用条件とコストを評価

#### SYL-11-20 — テスト戦略

- **学習範囲:** fault injection/chaos/stateful property tests
- **到達目標 / 実技試験:** 独力で：障害中の不変条件を証明

### 12. クラウド・インフラ / Cloud & Infrastructure

**既存Stage対応:** 15  |  **優先度:** 必修  |  **単元数:** 22

#### SYL-12-01 — クラウド基本

- **学習範囲:** IaaS/PaaS/SaaS/責任共有/リージョン
- **到達目標 / 実技試験:** 独力で：運用責務を整理

#### SYL-12-02 — AWSアカウントとIAM

- **学習範囲:** account/role/policy/permission boundaries
- **到達目標 / 実技試験:** 独力で：最小権限で構成

#### SYL-12-03 — VPCとネットワーク

- **学習範囲:** subnet/route/IGW/NAT/SG/NACL
- **到達目標 / 実技試験:** 独力で：通信経路を図解・診断

#### SYL-12-04 — DNS・証明書

- **学習範囲:** hosted zone/records/TLS/certificate lifecycle
- **到達目標 / 実技試験:** 独力で：安全なドメイン公開

#### SYL-12-05 — Compute

- **学習範囲:** VM/EC2/autoscale/health checks
- **到達目標 / 実技試験:** 独力で：容量と可用性を設計

#### SYL-12-06 — Managed Compute

- **学習範囲:** Lambda/ECS/Fargate/serverless trade-offs
- **到達目標 / 実技試験:** 独力で：負荷特性から方式を比較

#### SYL-12-07 — Storage

- **学習範囲:** object/block/file/S3 versioning/lifecycle
- **到達目標 / 実技試験:** 独力で：永続化保証とコストを比較

#### SYL-12-08 — Managed DB

- **学習範囲:** RDS/backups/replica/failover
- **到達目標 / 実技試験:** 独力で：リストアと切替の手順を検証

#### SYL-12-09 — Load Balancer/CDN

- **学習範囲:** L4/L7/ALB/cache/traffic shift
- **到達目標 / 実技試験:** 独力で：段階的リリースを構成

#### SYL-12-10 — Docker基礎

- **学習範囲:** image/layer/build/context/registry
- **到達目標 / 実技試験:** 独力で：再現可能なイメージをビルド

#### SYL-12-11 — Dockerの安全性

- **学習範囲:** non-root/multi-stage/scan/secret injection
- **到達目標 / 実技試験:** 独力で：最小権限イメージを作成

#### SYL-12-12 — Compose

- **学習範囲:** local dependencies/healthchecks/volume/環境分離
- **到達目標 / 実技試験:** 独力で：新環境で再現起動

#### SYL-12-13 — IaCの基本

- **学習範囲:** declarative/state/plan/apply/drift
- **到達目標 / 実技試験:** 独力で：手動変更との差を検証

#### SYL-12-14 — Terraform設計

- **学習範囲:** modules/state locking/import/secrets
- **到達目標 / 実技試験:** 独力で：破棄と再作成を実行

#### SYL-12-15 — CI/CD

- **学習範囲:** build/test/artifacts/deploy/approval
- **到達目標 / 実技試験:** 独力で：失敗時の停止と再実行を検証

#### SYL-12-16 — GitOps入門

- **学習範囲:** desired state/reconciliation/drift/review
- **到達目標 / 実技試験:** 独力で：構成変更を宣言管理

#### SYL-12-17 — Kubernetes基本

- **学習範囲:** Pod/Deployment/Service/Ingress/Namespace
- **到達目標 / 実技試験:** 独力で：小アプリをデプロイ

#### SYL-12-18 — Kubernetes運用

- **学習範囲:** probes/resources/RBAC/NetworkPolicy/HPA/rollout
- **到達目標 / 実技試験:** 独力で：故障とスケーリングを実験

#### SYL-12-19 — クラウド監視

- **学習範囲:** logs/metrics/traces/alarms/予算通知
- **到達目標 / 実技試験:** 独力で：障害・費用を可視化

#### SYL-12-20 — 信頼性とDR

- **学習範囲:** multi-AZ/RPO/RTO/backup/failover
- **到達目標 / 実技試験:** 独力で：耐障害要件を検証

#### SYL-12-21 — FinOps

- **学習範囲:** cost drivers/budgets/tagging/rightsizing/削除
- **到達目標 / 実技試験:** 独力で：費用上限内で構成運用

#### SYL-12-22 — Secretsと供給網

- **学習範囲:** KMS/secrets manager/artifact signing/provenance
- **到達目標 / 実技試験:** 独力で：機密が漏れない配備を検証

### 13. SRE・可観測性 / Site Reliability Engineering

**既存Stage対応:** 16,18,19  |  **優先度:** 第一専門  |  **単元数:** 23

#### SYL-13-01 — 信頼性の目標

- **学習範囲:** user journeys/SLI/SLO/SLA/可用性
- **到達目標 / 実技試験:** 独力で：ユーザー視点のSLIを定義

#### SYL-13-02 — Error Budget

- **学習範囲:** 予算/消費速度/release policy/burn rate
- **到達目標 / 実技試験:** 独力で：期間ごとの許容失敗数を計算

#### SYL-13-03 — Golden Signals

- **学習範囲:** latency/traffic/errors/saturation
- **到達目標 / 実技試験:** 独力で：監視画面と症状を接続

#### SYL-13-04 — Logs

- **学習範囲:** structured logs/context/request IDs/privacy
- **到達目標 / 実技試験:** 独力で：リクエスト経路をログで追跡

#### SYL-13-05 — Metrics

- **学習範囲:** counter/gauge/histogram/cardinality
- **到達目標 / 実技試験:** 独力で：p95/p99などを適切に計測

#### SYL-13-06 — Tracing

- **学習範囲:** spans/parent-child/context propagation/OTel
- **到達目標 / 実技試験:** 独力で：サービス間遅延を可視化

#### SYL-13-07 — ダッシュボード

- **学習範囲:** Prometheus/Grafana/観測対象/ノイズ
- **到達目標 / 実技試験:** 独力で：障害調査用画面を構築

#### SYL-13-08 — アラート設計

- **学習範囲:** SLO-based alerts/burn rates/page vs ticket
- **到達目標 / 実技試験:** 独力で：誤報と見逃しを評価

#### SYL-13-09 — Runbook

- **学習範囲:** 診断手順/復旧手順/エスカレーション
- **到達目標 / 実技試験:** 独力で：初見者が復旧できる手順を作成

#### SYL-13-10 — Incident Management

- **学習範囲:** severity/roles/communication/timeline
- **到達目標 / 実技試験:** 独力で：模擬障害を指揮・記録

#### SYL-13-11 — Postmortem

- **学習範囲:** blameless/根本要因/再発防止/アクション
- **到達目標 / 実技試験:** 独力で：実際の障害報告をまとめる

#### SYL-13-12 — Toil削減

- **学習範囲:** 手動作業/自動化/運用改善/ROI
- **到達目標 / 実技試験:** 独力で：繰返し作業をコード化

#### SYL-13-13 — 過負荷対策

- **学習範囲:** backpressure/load shedding/queue saturation
- **到達目標 / 実技試験:** 独力で：容量超過の挙動を試験

#### SYL-13-14 — Capacity Planning

- **学習範囲:** throughput/ピーク/予測/コスト
- **到達目標 / 実技試験:** 独力で：容量を数値で見積もる

#### SYL-13-15 — 負荷試験

- **学習範囲:** baseline/stress/soak/p95/error rate
- **到達目標 / 実技試験:** 独力で：性能改善を再計測

#### SYL-13-16 — Release Safety

- **学習範囲:** feature flags/canary/progressive delivery/rollback
- **到達目標 / 実技試験:** 独力で：安全に段階配信

#### SYL-13-17 — Resilience

- **学習範囲:** retry/circuit breaker/fallback/bulkhead
- **到達目標 / 実技試験:** 独力で：部分故障の影響を抑制

#### SYL-13-18 — Data Reliability

- **学習範囲:** backup/restore/PITR/RPO/RTO
- **到達目標 / 実技試験:** 独力で：復元結果と所要時間を報告

#### SYL-13-19 — Disaster Recovery

- **学習範囲:** regional fault/依存障害/復旧演習
- **到達目標 / 実技試験:** 独力で：仮定を明記し訓練

#### SYL-13-20 — Chaos/Fault Injection

- **学習範囲:** 障害仮説/実験/観測/停止条件
- **到達目標 / 実技試験:** 独力で：安全な故障注入を実施

#### SYL-13-21 — 信頼性レビュー

- **学習範囲:** failure modes/RCA/依存図/アーキテクチャ
- **到達目標 / 実技試験:** 独力で：設計の故障点を指摘

#### SYL-13-22 — On-call運用

- **学習範囲:** pager fatigue/rotation/handoff/安全管理
- **到達目標 / 実技試験:** 独力で：現実的な運用体制を設計

#### SYL-13-23 — サービス経済性

- **学習範囲:** availability vs cost/ユーザー影響/優先順位
- **到達目標 / 実技試験:** 独力で：信頼性投資を判断

### 14. Platform Engineering / Platform Engineering

**既存Stage対応:** 15,16,18,19  |  **優先度:** 第一専門  |  **単元数:** 24

#### SYL-14-01 — Platformの存在意義

- **学習範囲:** 開発者の認知負荷/golden path/製品思考
- **到達目標 / 実技試験:** 独力で：解決する開発者の問題を定義

#### SYL-14-02 — Platform as Product

- **学習範囲:** 内部顧客/要件収集/ロードマップ/採用率
- **到達目標 / 実技試験:** 独力で：開発者へのヒアリングと評価

#### SYL-14-03 — Internal Developer Platform

- **学習範囲:** IDPの構成/開発者ポータル/責務境界
- **到達目標 / 実技試験:** 独力で：最小IDPの設計図を書く

#### SYL-14-04 — Service Catalog

- **学習範囲:** ownership/metadata/dependencies/lifecycle
- **到達目標 / 実技試験:** 独力で：サービス一覧と依存図を作成

#### SYL-14-05 — Scaffolding/Template

- **学習範囲:** テンプレート/初期構成/セキュリティ既定値
- **到達目標 / 実技試験:** 独力で：新サービス作成を自動化

#### SYL-14-06 — Self-service CLI/API

- **学習範囲:** CLI/認証/操作/監査/失敗復旧
- **到達目標 / 実技試験:** 独力で：Goで安全なself-service CLIを作成

#### SYL-14-07 — Developer Experience

- **学習範囲:** time to first deploy/lead time/満足度
- **到達目標 / 実技試験:** 独力で：改善前後を測る

#### SYL-14-08 — CI/CD Platform

- **学習範囲:** shared pipeline/buildpack/署名/secret
- **到達目標 / 実技試験:** 独力で：共通デプロイ経路を構築

#### SYL-14-09 — 環境管理

- **学習範囲:** dev/staging/prod/ephemeral environments/TTL
- **到達目標 / 実技試験:** 独力で：環境を自動作成・破棄

#### SYL-14-10 — Kubernetes Controller

- **学習範囲:** control loop/reconcile/desired vs actual
- **到達目標 / 実技試験:** 独力で：最小controllerの挙動を説明

#### SYL-14-11 — Kubernetes Operator

- **学習範囲:** CRD/operator/eventual convergence
- **到達目標 / 実技試験:** 独力で：小さなoperatorを試作

#### SYL-14-12 — Multi-tenancy

- **学習範囲:** RBAC/quota/isolation/namespaces
- **到達目標 / 実技試験:** 独力で：複数チームを安全に隔離

#### SYL-14-13 — Policy as Code

- **学習範囲:** OPA/Gatekeeper/Kyverno/guardrails
- **到達目標 / 実技試験:** 独力で：危険な構成を自動拒否

#### SYL-14-14 — Secrets/Identity Platform

- **学習範囲:** workload identity/rotation/least privilege
- **到達目標 / 実技試験:** 独力で：秘密情報の利用を限定

#### SYL-14-15 — Observability Platform

- **学習範囲:** 共通OTel基盤/metrics/logs/traces
- **到達目標 / 実技試験:** 独力で：チーム別に可視化

#### SYL-14-16 — Platform Networking

- **学習範囲:** ingress/service mesh/DNS/service discovery
- **到達目標 / 実技試験:** 独力で：通信の責任境界を説明

#### SYL-14-17 — Storage Platform

- **学習範囲:** provisioning/backup/retention/data locality
- **到達目標 / 実技試験:** 独力で：安全なデータ資源のセルフサービス

#### SYL-14-18 — GitOps/Reconciliation

- **学習範囲:** desired state/drift/rollback/audit
- **到達目標 / 実技試験:** 独力で：変更反映と復旧を再現

#### SYL-14-19 — Golden Pathの測定

- **学習範囲:** adoption/success rate/support tickets/平均所要時間
- **到達目標 / 実技試験:** 独力で：有効性を継続測定

#### SYL-14-20 — Cost and Resource Governance

- **学習範囲:** budget/quota/showback/cleanup
- **到達目標 / 実技試験:** 独力で：チーム単位のコストを制御

#### SYL-14-21 — セキュリティ供給網

- **学習範囲:** SBOM/signing/provenance/policy/scan
- **到達目標 / 実技試験:** 独力で：標準構成へ安全対策を組み込む

#### SYL-14-22 — 変更管理と移行

- **学習範囲:** versioning/deprecation/platform compatibility
- **到達目標 / 実技試験:** 独力で：複数チームへ無停止移行

#### SYL-14-23 — ドキュメントとサポート

- **学習範囲:** discoverability/docs/onboarding/support model
- **到達目標 / 実技試験:** 独力で：利用者が自走できる体験を検証

#### SYL-14-24 — Platform境界の判断

- **学習範囲:** build vs buy/サービスの抽象化/複雑性
- **到達目標 / 実技試験:** 独力で：必要以上に基盤を作らない判断を記述

### 15. AI・ML Systems / AI / ML Systems

**既存Stage対応:** 19  |  **優先度:** 将来専門  |  **単元数:** 24

#### SYL-15-01 — AI/MLの全体像

- **学習範囲:** 学習と推論/問題設定/回帰・分類/生成
- **到達目標 / 実技試験:** 独力で：ユースケースに必要な方式を説明

#### SYL-15-02 — 数理の前提

- **学習範囲:** 線形代数/確率統計/勾配/最適化
- **到達目標 / 実技試験:** 独力で：小規模モデルの式を導出

#### SYL-15-03 — Python数値計算

- **学習範囲:** NumPy/Pandas/配列/計算再現性
- **到達目標 / 実技試験:** 独力で：小規模データ処理を再現

#### SYL-15-04 — データ前処理

- **学習範囲:** 欠損/正規化/ラベル/特徴量/品質
- **到達目標 / 実技試験:** 独力で：学習パイプラインを作る

#### SYL-15-05 — データ分割とLeakage

- **学習範囲:** train/validation/test/data leakage
- **到達目標 / 実技試験:** 独力で：誤った評価を検出

#### SYL-15-06 — 基本モデル

- **学習範囲:** linear/logistic/tree/ensemble
- **到達目標 / 実技試験:** 独力で：ベースラインと比較

#### SYL-15-07 — 最適化と損失

- **学習範囲:** loss/gradient/regularization/learning rate
- **到達目標 / 実技試験:** 独力で：簡易勾配降下を実装

#### SYL-15-08 — 評価方法

- **学習範囲:** precision/recall/F1/AUC/MAE/RMSE/calibration
- **到達目標 / 実技試験:** 独力で：評価指標を選び説明

#### SYL-15-09 — 誤差分析と汎化

- **学習範囲:** overfit/underfit/bias-variance/slice analysis
- **到達目標 / 実技試験:** 独力で：失敗ケースを分析

#### SYL-15-10 — Deep Learning

- **学習範囲:** tensor/autograd/backprop/activations
- **到達目標 / 実技試験:** 独力で：小さなNNを学習

#### SYL-15-11 — Transformerの原理

- **学習範囲:** attention/tokenization/positional representation
- **到達目標 / 実技試験:** 独力で：簡易attentionを計算

#### SYL-15-12 — 埋め込みと検索

- **学習範囲:** embeddings/similarity/ANN/vector index
- **到達目標 / 実技試験:** 独力で：意味検索の精度を評価

#### SYL-15-13 — RAG設計

- **学習範囲:** chunking/retrieval/rerank/context assembly
- **到達目標 / 実技試験:** 独力で：検索と生成を別々に評価

#### SYL-15-14 — Prompt/Tool/Agent

- **学習範囲:** structured outputs/function calling/tool security
- **到達目標 / 実技試験:** 独力で：制約下でツールを安全に実行

#### SYL-15-15 — 評価データ設計

- **学習範囲:** golden datasets/offline eval/human eval/regressions
- **到達目標 / 実技試験:** 独力で：再現可能な評価ハーネス

#### SYL-15-16 — モデルとデータ管理

- **学習範囲:** dataset version/model registry/experiment tracking
- **到達目標 / 実技試験:** 独力で：実験を再現

#### SYL-15-17 — MLOps CI/CD

- **学習範囲:** pipeline/validation/model rollout/rollback
- **到達目標 / 実技試験:** 独力で：モデル変更の安全性を検証

#### SYL-15-18 — 推論Serving

- **学習範囲:** request queue/batching/caching/streaming
- **到達目標 / 実技試験:** 独力で：レイテンシとスループットを計測

#### SYL-15-19 — GPU/アクセラレータ

- **学習範囲:** GPU memory/bandwidth/parallelism/precision
- **到達目標 / 実技試験:** 独力で：推論ボトルネックを説明

#### SYL-15-20 — 効率化

- **学習範囲:** quantization/KV cache/batching/model routing
- **到達目標 / 実技試験:** 独力で：品質・速度・費用の差を計測

#### SYL-15-21 — 分散推論・スケール

- **学習範囲:** autoscaling/load balancing/failure handling
- **到達目標 / 実技試験:** 独力で：負荷増大でSLOを維持

#### SYL-15-22 — 本番監視

- **学習範囲:** drift/quality/latency/cost/安全性
- **到達目標 / 実技試験:** 独力で：モデル劣化の検知を設計

#### SYL-15-23 — AI Security/Safety

- **学習範囲:** prompt injection/data exfiltration/privacy/guardrails
- **到達目標 / 実技試験:** 独力で：攻撃ケースで防御を検証

#### SYL-15-24 — 公平性と倫理

- **学習範囲:** bias/evaluation slices/transparency/human review
- **到達目標 / 実技試験:** 独力で：リスクと制限を報告

## 本線を変えない視野拡張科目（任意／補完）

ここは**Stageの新設でも必修化でもありません**。理論上の死角を埋めるための別リストです。

### B1. Web/Frontend/Browser / Browser & Frontend

**想定挿入先:** 9,10,19 / 拡張候補

- **SYL-B1-01 Web platform** — DOM/CSSOM/rendering/イベントループ。合格条件: 独力で：ブラウザ描画をDevToolsで追跡
- **SYL-B1-02 HTTPから画面まで** — DNS/TLS/HTML parse/critical rendering path。合格条件: 独力で：表示遅延の原因を切り分け
- **SYL-B1-03 JavaScript internals** — event loop/promises/microtask/GC。合格条件: 独力で：実行順序を予測
- **SYL-B1-04 Frontend architecture** — component/state/data fetching/cache。合格条件: 独力で：状態とデータ整合性を整理
- **SYL-B1-05 Web performance** — Core Web Vitals/caching/bundling/profiling。合格条件: 独力で：ユーザー体感の性能改善を計測
- **SYL-B1-06 Accessibility** — WCAG/semantic HTML/keyboard/ARIA。合格条件: 独力で：キーボードとスクリーンリーダーで検証
- **SYL-B1-07 HCI/UX** — ユーザビリティ/情報設計/フォーム/エラー表示。合格条件: 独力で：ユーザーテストで改善
- **SYL-B1-08 Internationalization** — Unicode/locale/timezone/translation。合格条件: 独力で：多言語表示を検証

### B2. 言語処理系・コンパイラ / Programming Languages & Compilers

**想定挿入先:** 4,8,19 / 拡張候補

- **SYL-B2-01 言語の意味論** — 静的/動的型付け/評価戦略/スコープ。合格条件: 独力で：同一プログラムを言語間で比較
- **SYL-B2-02 字句・構文解析** — tokenizer/parser/AST/文法。合格条件: 独力で：小さい言語パーサを実装
- **SYL-B2-03 型検査** — 型システム/型推論/制約/安全性。合格条件: 独力で：ミニ型チェッカを実装
- **SYL-B2-04 コンパイル処理** — IR/最適化/codegen/ABI。合格条件: 独力で：構文から中間表現を生成
- **SYL-B2-05 インタプリタ・VM** — bytecode/stack VM/GC。合格条件: 独力で：小さなVMを作る
- **SYL-B2-06 プログラム解析** — static analysis/lint/dataflow。合格条件: 独力で：危険なコードパターンを検出

### B3. データ基盤・分析 / Data Engineering

**想定挿入先:** 7,13,14,19 / 拡張候補

- **SYL-B3-01 データパイプライン** — ETL/ELT/バッチ/ストリーミング。合格条件: 独力で：処理の再実行性を検証
- **SYL-B3-02 データモデル** — OLTP/OLAP/star schema/dimensional modeling。合格条件: 独力で：分析目的に合う設計
- **SYL-B3-03 ストリーム処理** — event time/watermarks/windowing/遅延データ。合格条件: 独力で：順不同データを扱う
- **SYL-B3-04 データ品質** — 契約/検査/系譜/異常検知。合格条件: 独力で：壊れたデータの伝播を止める
- **SYL-B3-05 データ運用** — backfill/reprocessing/retention/privacy。合格条件: 独力で：再処理と削除を検証

### B4. 技術倫理・法・社会 / Professional Practice & Society

**想定挿入先:** 9,11,19 / 拡張候補

- **SYL-B4-01 プライバシー設計** — データ最小化/保持/権利/匿名化の限界。合格条件: 独力で：個人データの流れを監査
- **SYL-B4-02 法・ライセンス** — OSS license/copyright/契約/知財。合格条件: 独力で：依存ライセンスを棚卸し
- **SYL-B4-03 倫理と責任** — 公平性/安全性/影響評価/誤用。合格条件: 独力で：サービスのリスク評価を記述
- **SYL-B4-04 アクセシビリティ責任** — 障害配慮/利用可能性/排除。合格条件: 独力で：設計レビューを実施
- **SYL-B4-05 サステナビリティ** — エネルギー/資源/寿命/コスト。合格条件: 独力で：運用改善案を検討

### B5. 専門プラットフォーム概観 / Specialized Computing Breadth

**想定挿入先:** 19 / 任意の視野拡張

- **SYL-B5-01 モバイルプラットフォーム** — Android/iOS lifecycle/background/storage。合格条件: 独力で：状態遷移を説明
- **SYL-B5-02 リアルタイム・組込** — RTOS/scheduling/deadline/hardware IO。合格条件: 独力で：決定性の要件を説明
- **SYL-B5-03 グラフィックス** — GPU pipeline/shaders/rasterization。合格条件: 独力で：描画経路を説明
- **SYL-B5-04 分散HPC** — parallel speedup/NUMA/vectorization。合格条件: 独力で：計算負荷のスケール限界を推定
- **SYL-B5-05 検索エンジン** — inverted index/ranking/全文検索。合格条件: 独力で：簡易索引で検索を実装

## 追加候補と照合結果（既存への変更は未実施）

| ID | 対象 | 既存Stageへの挿入候補 | 判定 | 補強範囲 |
|---|---|---|---|---|
| GAP-01 | 数学・論理の系統的基盤 | Stage 3〜4の補助 + 並行DSA | 候補・原本照合要 | 離散数学、証明、確率、統計、線形代数を単元化。既存の概念学習を置換しない |
| GAP-02 | プログラミング言語・コンパイラ内部 | Stage 4, 8の末尾またはStage 19 | 候補・原本照合要 | lexer/parser/AST/type checker/IR/VMの自作を追加候補に |
| GAP-03 | ブラウザ・フロントエンド内部と性能 | Stage 9〜10付近、実務に合わせて | 候補・原本照合要 | DOM/CSSOM/JS event loop/rendering/Core Web Vitalsを範囲化 |
| GAP-04 | アクセシビリティ・HCI・UX | Stage 9〜10末尾 | 候補・原本照合要 | WCAG/semantic HTML/keyboard/HCIを実技基準に |
| GAP-05 | ソフトウェアの形式的正しさ | Stage 9, 12 と並行DSA | 候補・原本照合要 | loop invariants/state machines/property-based testing/簡易モデル検査 |
| GAP-06 | Webアプリのサプライチェーン安全性 | Stage 11〜12, 15 | 候補・原本照合要 | SBOM、成果物署名、provenance、依存更新手順 |
| GAP-07 | データエンジニアリング高度範囲 | Stage 13 または Stage 19 | 候補・原本照合要 | stream processing/event time/watermarks/quality/lineage/OLAP |
| GAP-08 | プライバシー・倫理・知財・社会的責任 | Stage 9, 11 または Stage 19 | 候補・原本照合要 | privacy by design、OSS licenses、AI bias、社会的影響 |
| GAP-09 | コスト工学・FinOpsの体系化 | Stage 15〜16 | v2に基礎あり・細分化候補 | ユニットコスト・予算・rightsizing・cloud cost incident |
| GAP-10 | AI運用の評価・ML基礎数学 | Stage 19 AI specialization | v2収録・重複追加しない | 評価データ、drift、model-serving、GPU、RAG評価を単元化 |
| GAP-11 | Platform/SREの実技評価 | Stage 15〜19 + 独力EXAM | v2収録・重複追加しない | SLO、error budget、Incident、IDP、self-service CLI、障害訓練 |
| GAP-12 | AIなし独力の設計実装運用試験 | 別EXAMトラック M0〜M6 | v2収録・重複追加しない | Service Reliability Hubの自力実装と障害試験 |

## 100点の意味・習熟ルーブリック

科目点数は実力の推定値であり、知識の全体を100%網羅した証明ではありません。

| 評価軸 | 点数 | 成果の条件 |
|---|---:|---|
| 原理の説明 | 20 | WHAT/WHY/下位レイヤを他者に説明できる |
| 独力実装 | 30 | 公式資料を参照しつつ自分で必要な部分を作れる |
| 故障・デバッグ | 20 | 失敗を再現・観測・原因分析・修正できる |
| 設計とトレードオフ | 20 | 異なる案と制約、採否を説明できる |
| 検証と運用 | 10 | テスト、指標、運用手順などの証拠がある |

**暫定の科目合格ライン:** 80点、ただし重大なセキュリティ/データ不変条件違反がなく、主要な実技項目を達成していること。

**既存のMASTERED判定を優先:** EXPLAIN / INTERNALS / IMPLEMENT / PREDICT / DEBUG / TRADEOFFS / APPLYの7軸の根拠を自己確認。AIの生成コードを独力証拠と誤認しない。

## 参考基準

- ACM/IEEE-CS/AAAI Computer Science Curricula — https://csed.acm.org/knowledge-areas/ （15科目の基礎科目範囲との比較）
- CS2023 Body of Knowledge — https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm （不足しがちなHCI, FPL, SEP, specialized platforms）
- IEEE Software Engineering Body of Knowledge — https://www.computer.org/education/bodies-of-knowledge/software-engineering/topics （要求・品質・リリース・保守）
- Google SRE Workbook — https://sre.google/workbook/table-of-contents/ （SLO/アラート/Incident/復旧）
- ASVS 5 — https://asvs.owasp.org/ （セキュリティ検証のチェックリスト）
- The Go Programming Language — https://go.dev/doc/ （Goの言語仕様と標準ツール）
- PostgreSQL Documentation — https://www.postgresql.org/docs/current/ （DB内部・復旧・運用）
- Linux manual pages — https://man7.org/linux/man-pages/ （Linux・syscall）
- Kubernetes Documentation — https://kubernetes.io/docs/home/ （Stage 15以降のコンテナオーケストレーション）
- Web Content Accessibility Guidelines 2.2 — https://www.w3.org/TR/WCAG22/ （HCI・アクセシビリティ）
- Google Cloud MLOps Architecture — https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning （Stage 19 AI/ML Systems）
- 2026-11-12 つよつよエンジニア v2.0 Extension — ローカル参照: tsuyotsuyo_curriculum_v2_extension.md （既存Stage・専門追補・評価）
- 2026-09-23 canonical excerpt — ローカル参照: tsuyotsuyo_engineer_canonical_curriculum.md （既存の基礎範囲（一部））
- 2026-11-12 independent Engineering Exam — ローカル参照: independent_engineering_exam_service.md （M0〜M6とEXAM-00〜08）
