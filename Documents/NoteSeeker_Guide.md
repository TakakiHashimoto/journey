# NoteSeeker — Goで作るローカルMarkdown全文検索CLI

> オフライン完結・Go標準ライブラリのみ・Ubuntu/Linux想定・学習用リファレンス。これは実装ガイドであり、アプリケーション本体を配布するものではない。
>
> 目標：コマンドの表面だけでなく、ディスク上のバイト列がトークンと転置インデックスに変換され、検索結果になる因果関係を説明できるようになる。

## 1. まず何を作るのか — ゴールと完成イメージ

ObsidianのノートはMarkdownという**通常のテキストファイル**である。人間がファイル名やディレクトリを覚えていなくても、文章に含まれる言葉から探せるようにする。

~~~bash
noteseeker index /home/takaki/ObsidianVault
noteseeker search "TCP handshake"
noteseeker search --or "TCP handshake"
noteseeker stats
~~~

表示例（スコアは**この説明の例示値**。実装の実数はノートと重み付けによって決まる）：

~~~text
Found 2 matching notes:
1. Networking/TCP.md
   Score: 0.384
2. Linux/Sockets.md
   Score: 0.271
~~~

**完成すると**フォルダを再帰的に走査し、UTF-8のMarkdown本文を単語へ分解し、索引を保存し、その索引だけを使って複数語のAND/OR検索を実行できる。検索時にすべてのMarkdownを読み直さない。

**学ぶこと：** OSのファイルAPI、文字列/Unicode、ハッシュ表、転置インデックス、集合演算、情報検索のランキング、永続化の原子性、計算量、CLI設計、テスト。

~~~mermaid
flowchart TD
  A["index: フォルダ探索"] --> B["Markdownをバイト列で読む"]
  B --> C["UTF-8検証・字句分割"]
  C --> D["文書と出現回数を集計"]
  D --> E["転置インデックスを原子的に保存"]
  F["search: クエリ"] --> G["同じ字句分割"]
  G --> H["保存済みインデックスを読む"]
  H --> I["AND/OR集合演算と採点"]
  I --> J["スコア順に表示"]
~~~

## 2. 検索エンジンは何を速くするのか

最も単純な検索は、検索ごとに全ファイルを開いて文字列を探す**線形走査**である。ノート数を N、全文字量を B とすれば、一回の検索で概ね O(B) の文字走査と多数のファイルI/Oが発生する。実装が単純で、ノート追加直後から最新という利点がある。

転置インデックス（inverted index）は問いを逆転する。

- 順方向：「ファイルAには TCP と handshake がある」
- 逆方向：「TCP を含むのは文書 0, 2, 8」

例：

| 文書ID | ファイル名 | 正規化後の語 |
|---:|---|---|
| 0 | Networking/TCP.md | tcp, handshake, tcp |
| 1 | Linux/Sockets.md | tcp, socket |
| 2 | Notes/HTTP.md | http, handshake |

転置インデックス：

~~~text
tcp       -> [(doc=0, tf=2), (doc=1, tf=1)]
handshake -> [(doc=0, tf=1), (doc=2, tf=1)]
socket    -> [(doc=1, tf=1)]
http      -> [(doc=2, tf=1)]
~~~

「tcp AND handshake」は集合 {0,1} ∩ {0,2} = {0}、「tcp OR handshake」は和集合 {0,1,2}。**検索はキーを引き、候補文書だけを調べればよい**。インデックスを作る前処理と追加ディスク容量が代償。

注意：転置リストの読み出し O(1) はハッシュ表の平均的なキー探索だけの話。リストの走査、スコア計算、ソートのコストは残る。JSONの索引を毎回全体デコードする今回のMVPは、検索の総時間が純粋に候補数だけに比例するわけではない。

## 3. アーキテクチャと責務

CLI層と検索ロジックを概念上分離する。初日は一つの main.go に実装してよい。完成後に internal/indexer、internal/search、internal/storage に分割すると依存方向が見える。

| 層 | 主な関数 | 責務 |
|---|---|---|
| CLI | run | 引数検証、終了コード、出力 |
| Filesystem | buildIndex | ファイル発見、拡張子判定、読込 |
| Text | tokenize | 正規化、英数字と日本語の分割 |
| Index | add document logic | 文書ID付与、単語頻度、posting生成 |
| Storage | saveIndex / loadIndex | JSON、検証、原子的更新 |
| Search | searchIndex | AND/OR候補、スコア、ソート |

データ型は以下に固定する：

~~~go
type Document struct {
    Path   string // vaultからの相対パス（表示用）
    Length int    // 索引に登録したトークン数（重複を含む）
}
type Posting struct {
    DocID int
    TF    int // Term Frequency: その文書内の出現回数
}
type Index struct {
    Version  int
    Root     string
    Docs     []Document
    Postings map[string][]Posting
}
~~~

例：Goの map[string][]Posting は「単語文字列をキーに持つハッシュ表」で、値は「DocIDと出現回数の配列」。mapのキー列挙順は保証されないが、JSONエンコーダは文字列キーを安定的に並べる。文書はパス順で走査するためID付与も再現可能。

## 4. 実装前に押さえるCS基礎

### 4.1 ファイルはメモリの文字列ではなくバイト列

Linuxの典型的な経路：

~~~mermaid
flowchart TD
  A["Go: os.ReadFile(path)"] --> B["Go標準ライブラリ"]
  B --> C["open/read/close相当のOS操作"]
  C --> D["Linux VFS・ページキャッシュ"]
  D --> E["ストレージ上のファイルデータ"]
  E --> D
  D --> F["ユーザー空間の []byte"]
  F --> G["stringへ変換・UTF-8解釈"]
~~~

名前解決（親ディレクトリの探索）、パーミッション検査、ファイル記述子、ページキャッシュは主にOS側。Goの標準ライブラリはOSごとの差と読込の反復を隠す。**ReadFileが返すのはバイトのスライスであって「意味の分かる文章」ではない**。文字コードを解釈するのは次の段階。

os.ReadFile は通常ファイルをメモリへ読み込む。巨大ファイルを無制限に読み込まないよう、MVPは1ファイル2MiB以下とする。シンボリックリンクはたどらず、意図しない領域を走査しない。Linuxファイル名は任意のバイト列を許すが、本ガイドはUTF-8パスの実用的な環境を想定する。

### 4.2 UTF-8、コードポイント、rune、正規化

UTF-8はUnicodeコードポイントを1〜4バイトへ符号化する方式。ASCIIの A は 0x41 で1バイト、日本語の「あ」は通常3バイト。Goの len(s) はバイト数、for _, r := range s はコードポイント単位で巡回し、r の型は rune（int32の別名）。

~~~go
s := "Aあ"
fmt.Println(len(s))                    // 4（バイト）
fmt.Println(utf8.RuneCountInString(s)) // 2（コードポイント）
~~~

コードポイントと**見た目の文字（書記素クラスタ）**は必ずしも同じではない。例：e と結合アクセントの2コードポイントが一つの見た目になる。今回の仕様は Unicode NFC/NFKC 正規化を行わない。標準ライブラリに汎用NFKC実装がないためで、アクセント表現の違いや全角英数字に検索漏れが起こり得ることを明記する。Goの strings.ToLower はUnicodeの大文字を小文字に変えるが、完全な言語依存のcase foldingではない。

文字列が不正なUTF-8なら utf8.Valid(data) で検知して**明示的にスキップ**する。無言で置換して検索品質を落とさない。

### 4.3 Tokenizationと日本語

英語の "TCP handshake" は単語間の空白や句読点が境界に使える。一方「TCP接続の仕組み」は空白がなく、単純な空白分割では「TCP接続の仕組み」を丸ごと一語にしてしまう。

MVPでは**英数字などは連続したUnicode英数字を一語**、日本語の漢字・ひらがな・カタカナの連続区間は**重なり合う2文字（bi-gram）**にする。漢字・かなの切れ目を分離せず一つの区間とする。

~~~text
"TCP接続の仕組み"
英語側: tcp
日本語の文字列: 接 続 の 仕 組 み
bi-gram: 接続, 続の, の仕, 仕組, 組み
"接続" という検索でも "TCP接続の仕組み" にマッチする
~~~

長さ1の日本語区間はその一文字をトークンにする。ただし二文字以上の区間は一文字トークンを生成しないので、一文字の部分検索には漏れがある。英語の語中を部分一致させる機能もない。bi-gramは誤一致（例：複数の位置に分散した二文字列）や頻度の膨張を生む。本格的な日本語全文検索は形態素解析器、辞書、語の位置情報を導入する。

### 4.4 ハッシュテーブルと計算量

mapの平均的な検索・挿入は O(1)、理論上の最悪ケースは O(n)。ハッシュは**キーからバケットを探すため**に使う。GitのSHAのような改ざん検出やコンテンツIDとは目的が異なる。

索引構築の総トークン数を T、異なる単語数を V、文書数を N、posting総数を P とする：

- ファイル探索・本文読込・字句分割：概ね O(B)（Bは入力バイト数）
- 各文書の頻度集計：平均 O(T)
- 転置索引のメモリ：O(N + V + P) ＋パスと単語文字列
- 候補収集：アクセスするposting要素数を K として概ね O(K)
- 結果ソート：候補数 C に対して O(C log C)
- JSON全体のロード：索引サイズ S に比例する O(S) 時間/メモリ

## 5. 開発環境とディレクトリ

**出発前に行うこと**：Goのインストール、エディタ、ターミナル、空き容量の確認、ガイドをローカル保存。ネットワークのない機内ではインストールできないと考える。Go 1.22以上を目安にし、以下は基本APIだけを使う。

~~~bash
go version
go env GOROOT GOOS GOARCH GOPATH
command -v go
df -h .
mkdir -p "$HOME/projects/noteseeker"
cd "$HOME/projects/noteseeker"
go mod init example.com/noteseeker
GOPROXY=off GOSUMDB=off go env GOPROXY
~~~

構造（MVPは main.go と main_test.go だけでも良い）：

~~~text
noteseeker/
├── go.mod
├── main.go
├── main_test.go
└── README.md
~~~

索引はノート保護のためvault内には書かず、Linuxでは **os.UserConfigDir()/noteseeker/index.json** に保存する（通常は ~/.config/noteseeker/index.json）。XDG_CONFIG_HOME環境変数でテスト用の保存先を変えられる。個人情報を含む索引なので外部共有はしない。保存ファイルの権限は0600、ディレクトリは0700を目安にする。ただし既存ファイルの権限は単なる書換えだけで修正されないので、個別に確認する。

サンプルvault（自分の本番Obsidianではなく**テスト用**）：

~~~bash
mkdir -p /tmp/noteseeker-sample/Networking /tmp/noteseeker-sample/Linux
printf '# TCP\nTCP handshake establishes a connection.\nTCP retransmits data.\n' > /tmp/noteseeker-sample/Networking/TCP.md
printf '# Sockets\nA TCP socket uses a file descriptor.\n' > /tmp/noteseeker-sample/Linux/Sockets.md
printf '# 日本語\nTCP接続の仕組みを学ぶ。\n' > /tmp/noteseeker-sample/Networking/Japanese.md
~~~

## 6. MVPの厳密な仕様・完成条件

| 対象 | 決める振る舞い |
|---|---|
| index PATH | 絶対パスに正規化し、ディレクトリ全走査後に索引を置換 |
| 探索 | .md（拡張子大文字も可）の通常ファイルのみ。シンボリックリンクは無視 |
| 除外 | .git、.noteseeker、node_modulesという名前のディレクトリ |
| サイズ/文字コード | 2MiB超または不正UTF-8は警告してスキップ |
| search QUERY | 全トークンを含むAND検索。重複語は一種類として扱う |
| search --or QUERY | いずれかのトークンを含むOR検索 |
| 順位 | TF、文書頻度、文書長から簡易スコア。降順、同点はパス昇順 |
| stats | 文書数、異なる語数、posting数、対象root |
| インデックス | Version=1のJSON。保存は同ディレクトリ一時ファイル→Sync→Rename |
| 検索対象 | Markdownの記号を区切りとみなすが、コードやfrontmatterの文字も索引対象 |
| 運用 | 並行index、差分更新、検索クエリの構文解析、正確なフレーズ検索はMVP外 |

**完成条件**：3ファイルを索引し、TCP AND handshakeはTCP.mdのみ、TCP OR handshakeは他候補も返し、日本語「接続」でJapanese.mdを探せる。再実行した index は前の結果を置き換える。空クエリ、未構築、破損JSON、存在しないrootは分かるエラーを返す。

## 7. 段階的実装ガイド — 機内での順番

### Phase 0（15〜30分）: 開発・サンプルの準備

**目標**：Goをオフラインで動かし、テスト用vaultだけを触る。**概念**：モジュール、プロセスの引数、cwd、絶対パス。

1. 5章の環境コマンドを実行。main.goに func main と、os.Argsを出力する最小コードを書く。
2. go run . index /tmp/noteseeker-sample を実行し、os.Args[0]がプログラム名であることを確認。
3. go build -o noteseeker . を実行し、./noteseeker として起動。
4. **完成条件**：無線OFFでも go test ./... と go build が成功。

**確認問題**：ビルドしたELFバイナリと go run の違いは？cwdを変更すると相対パスがどこに向かう？

### Phase 1（40〜70分）: ディレクトリ探索とバイト読込

**目標**：WalkDirが発見する各 .md ファイルの相対パスとサイズを表示。**概念**：ディレクトリエントリ、シンボリックリンク、fs.DirEntry、OSの許可。

1. filepath.Abs(root) と os.Stat(root) で存在とディレクトリ性を確認。
2. filepath.WalkDir(root, callback) の callbackで、walkErrを**最優先で**返す。
3. ディレクトリ除外は filepath.SkipDir。シンボリックリンクや非通常ファイルを除外。
4. filepath.Extとstrings.EqualFoldで.mdを選択。d.Info().Sizeで2MiB超を除外。
5. os.ReadFileで []byte を得て、utf8.Validで検証する。
6. filepath.Rel(root,path) でノートの相対パスを作る。

**動作確認**：前節サンプルは3件（探索順はパス順）。**完成条件**：存在しないパスは成功扱いにならない。**次**：読込んだバイトを単語へ変換する。

**内部トレース**：WalkDirは各項目の名前と型情報を得てコールバックを呼ぶ。ReadFileの後、Goのヒープ上に []byte の基底配列がある。string(data) は通常文字列用のデータを作るので、大量のファイルではピークメモリに注意。索引へは全文を保持せずトークンの頻度だけを残す。

**よくあるバグ**：root自体がファイル、os.ReadFileのエラー無視、拡張子比較の大文字漏れ、シンボリックリンクに誘導された予期しない読込。

**確認問題**：WalkDirとReadFileは同じ操作か？ファイルディスクリプタを管理するのは誰か？

### Phase 2（45〜90分）: Tokenization

**目標**：「TCP, Handshake!」→ ["tcp","handshake"]、日本語をbi-gramへ。**概念**：UTF-8、rune、Unicodeカテゴリ、有限状態機械。

1. 文字列を rune で1文字ずつ巡回し、**日本語**、**その他のUnicode文字/数字**、**区切り**を判定。
2. 連続英数字列は一語、連続日本語区間は重複bi-gramにする。
3. 境界でそれまでのバッファを吐き出す（flush）。最後のバッファも忘れずに。
4. 大文字小文字を揃える。索引時と検索時は**同じ tokenize 関数**を使う。

**動作確認**：後述の TestTokenize を実行。**完成条件**：日本語、英語、混合、空文字のケースが通る。**次**：トークンを文書IDと結びつける。

**実行トレース**：「TCP接続」→ 'T','C','P'を英語バッファに追加 → '接'で英語バッファをflushして tcp を追加 → '接','続'を日本語バッファに追加 → EOFで 接続 を追加。結果は [tcp, 接続]。

**よくあるバグ**：バイトを rune と誤解する、EOFのflush忘れ、索引と検索で小文字化が異なる。

**確認問題**：なぜ strings.Fields は日本語の一部検索に使えない？2-gramは完全な意味解析か？

### Phase 3（60〜90分）: 転置インデックス構築

**目標**：各ノートに連番DocIDを割当て、語→postingを作る。**概念**：map、度数分布、疎な表現。

1. Docsへ相対パスとトークン総数をappend。新文書IDは append前の len(Docs)。
2. 文書ごとに freq:=map[string]int{} を作り、tokenごとに freq[token]++。
3. freqの各語について Postings[term] に Posting{DocID, TF} をappend。
4. **なぜ頻度表を一回経由するか**：直接tokenごとにpostingを足すと同じ文書IDが重複してAND判定やTF計算が壊れるから。

**動作確認**：TCPが2回ある文書のpostingは (docID,2) が**一つ**。**完成条件**：同一文書・同一語のpostingは最大一つ。**次**：プロセス終了後も索引を残す。

**メモリトレース**：

~~~text
読込前: Docs=[], Postings={}
TCP.md: tokens=["tcp","tcp","handshake"] -> freq={tcp:2,handshake:1}
追加後:
  Docs[0]={Path:"Networking/TCP.md",Length:3}
  Postings["tcp"]=[{DocID:0,TF:2}]
  Postings["handshake"]=[{DocID:0,TF:1}]
次の文書:
  Postings["tcp"]=[{DocID:0,TF:2},{DocID:1,TF:1}]
~~~

**確認問題**：各文書内でなぜ map を作り直す？DocIDをパス文字列にしない利点・欠点は？

### Phase 4（45〜75分）: 永続化と破損対策

**目標**：JSONへ保存し、次の起動で復元。**概念**：シリアライズ、書き込み順序、原子性、クラッシュ一貫性。

1. JSONエンコード対象は Index 全体。mapのキーや公開フィールドがどう表現されるか確認。
2. 一時ファイルは**最終ファイルと同じディレクトリ**に作る（異なるファイルシステムへのrename不可）。
3. Tempへ書く→Encoderのエラー確認→File.Sync→Close→os.Rename(temp,final) の順にする。
4. 起動時はJSONの構文だけでなく、Version/DocID/TF等の**意味的整合性**を検査する。
5. Linuxではrenameの成功が「名前の切替」を原子的に見せる。ただし電源断まで含めた耐久性のためには、rename後に親ディレクトリの fsync も検討する。今回の参考コードはそこもbest effortではなくエラーを返す。

**動作確認**：索引ファイルの先頭を表示し、別プロセスの search で読み直せる。**完成条件**：不正JSONでpanicしない。**次**：保存したpostingの集合演算。

**注意**：原子的なrenameは複数indexプロセスの整合性を保証しない。MVPでは**同時index禁止**と明記。インデックスが最後に完成した時点のスナップショットであり、編集後のノートは再indexまで反映されない。

**確認問題**：ファイルを直接os.WriteFileしていたら停電時にどうなる？renameとfsyncは同じ保証か？

### Phase 5（70〜110分）: AND/OR検索とランキング

**目標**：search "tcp handshake" と search --or "tcp handshake" を区別。**概念**：集合、posting、TF、IDF、ソート。

1. queryをtokenizeし、重複語は除く。空語列はエラーにする。
2. 語ごとのpostingを走査し、seen[docID]++ する。TFでスコアへ加点する。
3. ANDは seen[docID] == クエリの異なる語の数、ORは seen[docID] >= 1。
4. 候補をスコア降順、同点はパス昇順にソートする。

簡易スコア（BM25そのものではない）：

\[
score(d,q)=\frac{\sum_{t\in q\cap d}(1+\ln(tf_{t,d}))\ln\left(1+\frac{N+1}{df_t+1}\right)}
{\sqrt{\max(1,L_d)}}
\]

Nは総文書数、dfはその単語を持つ文書数、Lは文書のトークン総数。珍しい語の重みが増え、長い文書の一方的な優位を抑える。これは0〜1に正規化した確率では**ない**。

**動作確認**：サンプル「TCP handshake」はTCP.mdだけ、「--or」はTCP.mdとSockets.mdが対象（日本語ノートにもtcpがあるため実際はJapanese.mdも候補）。**完成条件**：結果件数と順位が安定。**次**：安全性と負荷を測る。

**確認問題**：dfがNに近い単語の重みを小さくする理由は？ANDの語が索引にない場合はなぜ0件か？

### Phase 6（60〜120分）: エラー、テスト、品質

**目標**：壊れたJSON、空クエリ、存在しないファイル、権限不足、サイズ超を設計した通り処理。**概念**：境界値、テストダブル、純粋関数。

1. tokenizeとsearchIndexを副作用のない関数に保ち、テーブル駆動テスト。
2. t.TempDirでvaultを構築し、buildIndexを検証する。テスト時は本物のObsidianを参照しない。
3. 同じ索引の保存→ロードでデータの同値性を検査。
4. Go test -race はメモリ競合を検査するが、**複数プロセスのファイル更新競合**は検査しない。
5. 完成条件：go test ./...、go vet ./...、ビルドがオフラインで通る。

**確認問題**：Mockだらけのテストと実ファイルを使う統合テストは何が異なる？

## 8. 複数フェーズをつなぐ詳細実行トレース

実行者が打つ：

~~~bash
noteseeker index /tmp/noteseeker-sample
noteseeker search "TCP handshake"
~~~

1. シェルがexecve相当でプロセスを起動し、argvをGo runtimeへ渡す。Go runtimeが初期化されてからmain.mainを呼ぶ。
2. runはargs[0]="index"、args[1]=vaultを読む。buildIndexは絶対パスへ変換しWalkDir。
3. TCP.mdの bytes をReadFile、Valid、string変換、tokenize。文書IDと頻度を生成する。
4. 同じ語を持つ複数文書のpostingをマップに集約。
5. saveIndexがJSONへ書き、tempをSync、rename。**RAM上のIndex**はプロセス終了で消えるが、ディスク上のindex.jsonは残る。
6. searchプロセスは別のメモリ空間で始まり、loadIndexがJSONをパースしてmapとsliceを新たに作る。
7. tokenize("TCP handshake") → ["tcp","handshake"]、Postingsキーを二回引く。
8. TCP.mdは両方seenが立つ。他の文書は一方しかないのでANDでは除外。
9. scoreを計算して表示。終了コード0。

**自問**：バイナリが終了しても結果を検索できるのはなぜか？データが永続化されたのはどの時点か？ノート本文は検索時に読まれたか？

## 9. テストと期待結果

### 手動統合テスト

本番設定を触りたくない場合は、テスト用の隔離設定を使う：

~~~bash
export XDG_CONFIG_HOME=/tmp/noteseeker-config-flight
go build -o noteseeker .
./noteseeker index /tmp/noteseeker-sample
./noteseeker stats
./noteseeker search "TCP handshake"
./noteseeker search --or "TCP handshake"
./noteseeker search "接続"
./noteseeker search "nonexistent"
~~~

期待する**不変条件**：

- statsでDocuments=3。投稿数は分割規則に依存するが、異なる単語数は正。
- AND "TCP handshake" の検索結果は Networking/TCP.md **1件**。
- OR "TCP handshake" はTCPを含む3文書（TCP.md、Sockets.md、Japanese.md）。
- 「接続」は Networking/Japanese.md **1件**。
- 存在しない語は 0件。正常な検索で0件なのはエラーではない。
- 索引ファイルを壊した場合は「corrupt index」系の明示的エラーと非0終了。
- indexの対象を存在しないパスにすると、既存の正常な索引を**上書きしない**。

### Goテーブルテストの核

~~~go
func TestTokenize(t *testing.T) {
    tests := []struct {
        in   string
        want []string
    }{
        {"TCP, Handshake!", []string{"tcp", "handshake"}},
        {"TCP接続", []string{"tcp", "接続"}},
        {"日本語", []string{"日本", "本語"}},
        {"", []string{}},
    }
    for _, tt := range tests {
        got := tokenize(tt.in)
        if !reflect.DeepEqual(got, tt.want) {
            t.Fatalf("tokenize(%q)=%v, want %v", tt.in, got, tt.want)
        }
    }
}
~~~

main_test.goでこの関数を使う際は import ("reflect"; "testing") が必要。さらにsearchIndexを小さな手製Indexに適用するテスト、t.TempDirを使う保存/読込テスト、JSON破損と不正DocID検出テストを書こう。テストは**仕様から**作る。実装がたまたま返した値を期待値にしない。

## 10. パフォーマンス改善：どこに時間を使う？

最初に実測。テストvaultを大きくして time ./noteseeker index ... と time ./noteseeker search ...、必要ならGoの testing.B ベンチマークと pprof を用いる。OSページキャッシュにより2回目の読込は速くなりやすいので、冷/温キャッシュを区別する。

| 段階 | 改善 | 得られるもの / 代償 |
|---|---|---|
| MVP | 完全再index＋JSON一括ロード | 単純・正しさ優先 / 起動時O(S) |
| Incremental | path→mtime/size/hashで変更候補抽出 | 再構築削減 / 削除・更新処理が複雑 |
| Posting最適化 | DocID昇順リストの二ポインタ交差 | ANDを O(|A|+|B|) で処理 |
| 保存 | 分割ファイル・バイナリ・mmap | 部分ロード / 一貫性と復旧が難しい |
| 並列化 | workerでファイル読込・tokenize | CPU/I/O重複の活用 / 順序決定と競合対策が必要 |

インクリメンタル更新では「古い単語postingを確実に消してから新しいものを追加」が必要。安易に追加するだけでは削除済みのノートが検索される。更新時のスナップショット方式（新世代を全生成して切替）は単純で堅牢。

## 11. 発展機能と、意図的にやらないこと

- **Phrase search**：単語だけでなく位置リスト（term→doc→positions）を保持し、「tcp handshake」が隣接して出たかを調べる。
- **BM25**：単語出現回数の飽和と文書長の正規化をパラメータk1,bで制御する。現在の式とは異なる。
- **日本語形態素解析**：MeCab/Sudachi等を事前導入できるなら語の境界が改善するが、MVPでは依存を増やさない。
- **シノニム・typo耐性**：編集距離、n-gram候補、辞書、ランキングを組み合わせる。
- **Markdown構造認識**：タイトル、見出し、本文、コードブロックを別フィールド化し、見出しに重みを付ける。
- **スニペット**：検索語の前後を保存/再読込して表示。再読込時にはノートの変更に気をつける。
- **正確なNFKC**：外部のUnicode正規化実装を使用する場合は、**indexとqueryに同一規則**を適用しバージョンを更新する。
- **複数vault**：vaultごとに索引を独立管理し、選択するCLIを設ける。
- **耐久性とセキュリティ**：排他ロック、ログ、索引の世代管理、パス検証、壊れた索引の再構築案内。

## 12. 理解度確認問題（考えてから解答を読む）

1. 検索対象が1万ファイルから10万ファイルになった時、線形探索と転置インデックスの違いは？
2. Postings["tcp"]が [{0,2},{2,1}] だけなら、ファイル1は何を意味する？
3. 文字列のバイト長とrune数が一致しない例を説明できる？
4. 「東京駅」を2-gram化すると何ができ、どんな誤一致があり得る？
5. 一つのノートから語がなくなった時、古いpostingを残したら？
6. renameを成功させた直後に電源断すると絶対に耐久的だと言える？
7. 索引ロードがO(S)なら、posting検索だけO(K)でも全体はO(K)なのか？
8. ANDとORの結果件数は一般にどちらが多い？例外はある？

**解答の要点**：1. 前者は毎回全バイト走査、後者は構築時に前計算し検索ではposting利用（今回JSONデコードは必要）。2. 文書1にtcpが出ない。3. "あ"は3バイト1rune。4. 東京、京駅。位置情報がないと離れた語でも条件を満たし得る。5. false positive。6. ディレクトリfsync、媒体・OS保証が関係。7. いいえO(S+K+C log C)。8. 同じ語集合ではORがAND以上、等しいこともある。

## 13. 参考実装 — main.go（機内で迷ったときの正解照合用）

**推奨**：最初は7章の各Phaseを自分で実装し、詰まった時だけここを見る。以下は**動かすための単一ファイル版**。標準ライブラリのみ。行を分割してinternalパッケージへ整理するのは完成後。複数同時index・厳密なフレーズ検索・NFKCは非対応。

~~~go
package main

import (
    "encoding/json"
    "errors"
    "flag"
    "fmt"
    "io/fs"
    "math"
    "os"
    "path/filepath"
    "sort"
    "strings"
    "unicode"
    "unicode/utf8"
)

const version = 1
const maxBytes int64 = 2 << 20

type Document struct {
    Path   string
    Length int
}
type Posting struct {
    DocID int
    TF    int
}
type Index struct {
    Version  int
    Root     string
    Docs     []Document
    Postings map[string][]Posting
}
type Result struct {
    Path  string
    Score float64
}

func japanese(r rune) bool {
    return unicode.In(r, unicode.Han, unicode.Hiragana, unicode.Katakana)
}

func tokenize(s string) []string {
    var out []string
    var word []rune
    var jp []rune
    flushWord := func() {
        if len(word) > 0 {
            out = append(out, strings.ToLower(string(word)))
            word = nil
        }
    }
    flushJP := func() {
        if len(jp) == 1 {
            out = append(out, string(jp))
        } else {
            for i := 0; i+1 < len(jp); i++ {
                out = append(out, string(jp[i:i+2]))
            }
        }
        jp = nil
    }
    for _, r := range s {
        if japanese(r) {
            flushWord()
            jp = append(jp, r)
        } else if unicode.IsLetter(r) || unicode.IsDigit(r) {
            flushJP()
            word = append(word, unicode.ToLower(r))
        } else {
            flushWord()
            flushJP()
        }
    }
    flushWord()
    flushJP()
    return out
}

func buildIndex(root string) (Index, error) {
    root, err := filepath.Abs(root)
    if err != nil {
        return Index{}, err
    }
    st, err := os.Stat(root)
    if err != nil {
        return Index{}, err
    }
    if !st.IsDir() {
        return Index{}, errors.New("root must be a directory")
    }
    idx := Index{Version: version, Root: root, Postings: make(map[string][]Posting)}
    err = filepath.WalkDir(root, func(path string, d fs.DirEntry, walkErr error) error {
        if walkErr != nil {
            return walkErr
        }
        if d.IsDir() {
            if path != root && (d.Name() == ".git" || d.Name() == ".noteseeker" || d.Name() == "node_modules") {
                return filepath.SkipDir
            }
            return nil
        }
        if d.Type()&os.ModeSymlink != 0 || !strings.EqualFold(filepath.Ext(path), ".md") {
            return nil
        }
        info, err := d.Info()
        if err != nil {
            return err
        }
        if !info.Mode().IsRegular() {
            return nil
        }
        if info.Size() > maxBytes {
            fmt.Fprintln(os.Stderr, "skip oversized:", path)
            return nil
        }
        data, err := os.ReadFile(path)
        if err != nil {
            return err
        }
        if int64(len(data)) > maxBytes {
            fmt.Fprintln(os.Stderr, "skip changed oversized:", path)
            return nil
        }
        if !utf8.Valid(data) {
            fmt.Fprintln(os.Stderr, "skip invalid UTF-8:", path)
            return nil
        }
        rel, err := filepath.Rel(root, path)
        if err != nil {
            return err
        }
        tokens := tokenize(string(data))
        id := len(idx.Docs)
        idx.Docs = append(idx.Docs, Document{Path: filepath.ToSlash(rel), Length: len(tokens)})
        freq := make(map[string]int)
        for _, tok := range tokens {
            freq[tok]++
        }
        for term, tf := range freq {
            idx.Postings[term] = append(idx.Postings[term], Posting{DocID: id, TF: tf})
        }
        return nil
    })
    return idx, err
}

func indexPath() (string, error) {
    dir, err := os.UserConfigDir()
    if err != nil {
        return "", err
    }
    return filepath.Join(dir, "noteseeker", "index.json"), nil
}

func saveIndex(idx Index) error {
    target, err := indexPath()
    if err != nil {
        return err
    }
    dir := filepath.Dir(target)
    if err := os.MkdirAll(dir, 0700); err != nil {
        return err
    }
    f, err := os.CreateTemp(dir, ".index-*.tmp")
    if err != nil {
        return err
    }
    tmp := f.Name()
    defer os.Remove(tmp)
    if err := f.Chmod(0600); err != nil {
        f.Close()
        return err
    }
    if err := json.NewEncoder(f).Encode(idx); err != nil {
        f.Close()
        return err
    }
    if err := f.Sync(); err != nil {
        f.Close()
        return err
    }
    if err := f.Close(); err != nil {
        return err
    }
    if err := os.Rename(tmp, target); err != nil {
        return err
    }
    d, err := os.Open(dir)
    if err != nil {
        return err
    }
    defer d.Close()
    return d.Sync()
}

func loadIndex() (Index, error) {
    path, err := indexPath()
    if err != nil {
        return Index{}, err
    }
    data, err := os.ReadFile(path)
    if err != nil {
        return Index{}, fmt.Errorf("index missing; run index first: %w", err)
    }
    var idx Index
    if err := json.Unmarshal(data, &idx); err != nil {
        return Index{}, fmt.Errorf("corrupt index JSON: %w", err)
    }
    if idx.Version != version || idx.Root == "" || idx.Postings == nil {
        return Index{}, errors.New("corrupt/incompatible index header")
    }
    for term, posts := range idx.Postings {
        if term == "" {
            return Index{}, errors.New("corrupt empty term")
        }
        last := -1
        for _, p := range posts {
            if p.DocID <= last || p.DocID >= len(idx.Docs) || p.TF <= 0 {
                return Index{}, fmt.Errorf("corrupt posting for %q", term)
            }
            last = p.DocID
        }
    }
    for _, d := range idx.Docs {
        if d.Path == "" || d.Length < 0 {
            return Index{}, errors.New("corrupt document metadata")
        }
    }
    return idx, nil
}

func searchIndex(idx Index, query string, orMode bool) ([]Result, error) {
    raw := tokenize(query)
    uniq := make(map[string]bool)
    for _, t := range raw {
        uniq[t] = true
    }
    if len(uniq) == 0 {
        return nil, errors.New("empty search query")
    }
    seen := make(map[int]int)
    scores := make(map[int]float64)
    n := float64(len(idx.Docs))
    for term := range uniq {
        posts := idx.Postings[term]
        df := float64(len(posts))
        weight := math.Log1p((n + 1) / (df + 1))
        for _, p := range posts {
            seen[p.DocID]++
            scores[p.DocID] += (1 + math.Log(float64(p.TF))) * weight
        }
    }
    var results []Result
    for id, count := range seen {
        if !orMode && count != len(uniq) {
            continue
        }
        length := idx.Docs[id].Length
        if length < 1 {
            length = 1
        }
        results = append(results, Result{
            Path: idx.Docs[id].Path,
            Score: scores[id] / math.Sqrt(float64(length)),
        })
    }
    sort.Slice(results, func(i, j int) bool {
        if results[i].Score == results[j].Score {
            return results[i].Path < results[j].Path
        }
        return results[i].Score > results[j].Score
    })
    return results, nil
}

func run(args []string) error {
    if len(args) == 0 {
        return errors.New("usage: noteseeker index PATH | search [--or] QUERY | stats")
    }
    switch args[0] {
    case "index":
        if len(args) != 2 {
            return errors.New("usage: noteseeker index PATH")
        }
        idx, err := buildIndex(args[1])
        if err != nil {
            return err
        }
        if err := saveIndex(idx); err != nil {
            return err
        }
        fmt.Printf("Indexed %d documents\n", len(idx.Docs))
    case "search":
        flags := flag.NewFlagSet("search", flag.ContinueOnError)
        orMode := flags.Bool("or", false, "match any query token")
        if err := flags.Parse(args[1:]); err != nil {
            return err
        }
        if flags.NArg() != 1 {
            return errors.New("usage: noteseeker search [--or] QUERY")
        }
        idx, err := loadIndex()
        if err != nil {
            return err
        }
        results, err := searchIndex(idx, flags.Arg(0), *orMode)
        if err != nil {
            return err
        }
        fmt.Printf("Found %d matching notes:\n", len(results))
        for i, r := range results {
            fmt.Printf("%d. %s\n   Score: %.3f\n", i+1, r.Path, r.Score)
        }
    case "stats":
        if len(args) != 1 {
            return errors.New("usage: noteseeker stats")
        }
        idx, err := loadIndex()
        if err != nil {
            return err
        }
        count := 0
        for _, posts := range idx.Postings {
            count += len(posts)
        }
        fmt.Printf("Root: %s\nDocuments: %d\nTerms: %d\nPostings: %d\n",
            idx.Root, len(idx.Docs), len(idx.Postings), count)
    default:
        return fmt.Errorf("unknown command: %s", args[0])
    }
    return nil
}

func main() {
    if err := run(os.Args[1:]); err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        os.Exit(1)
    }
}
~~~

**設計上の限界も理解すること**：

- これは学習用の単一プロセスCLIであり、同時indexに対するロックはない。
- JSONは読み書き時に全量がメモリに載る。大規模な索引には不向き。
- ドキュメント本文の内容をハッシュで記録しておらず、再indexまで変更を追えない。
- シンボリックリンクのすり替え（確認とreadの間のTOCTOU）を完全には防げない。信頼できないフォルダに対する安全性は未完成。
- 多語クエリは厳密なフレーズ照合ではない。日本語bi-gramにも位置情報はない。
- 異なるプロセスによる同時index、電源断直後のディレクトリ永続化保証やネットワークFS差異は追加検証が必要。

## 14. 最終チェックリスト

- [ ] Goとエディタ、ガイドのオフライン保存、ノートのバックアップを出発前に済ませた
- [ ] indexコマンドはテストvaultのみで検証し、実ノートを書き換えない
- [ ] Runeとバイトの違いを説明できる
- [ ] 日本語のbi-gramを自分で実装し、その弱点を説明できる
- [ ] 1文書内のTFを集約してpostingに入れられる
- [ ] AND/ORを集合演算として説明できる
- [ ] scoreが確率ではない理由を説明できる
- [ ] JSON索引のsave/loadと不正形式の検出が動く
- [ ] 安全な一時ファイル→renameの目的が分かる
- [ ] テスト、ビルド、手動コマンドがすべてネットワークなしで動く
- [ ] O(B)、O(S)、O(K)、O(C log C)がどの処理を表すか言える

## 参考資料（外部アクセス不要の本文。リンクは帰国後の発展用）

- [Go言語仕様](https://go.dev/ref/spec)
- [Go os標準ライブラリ](https://pkg.go.dev/os)
- [Go path/filepath](https://pkg.go.dev/path/filepath)
- [Go unicode/utf8](https://pkg.go.dev/unicode/utf8)
- [Build Your Own X](https://github.com/codecrafters-io/build-your-own-x)

本文・実装例は学習用に独自構成。**最初の一歩はPhase 0→Phase 1**。「索引とは何か」を理解した後は、実際にファイルを読むところから手を動かす。
