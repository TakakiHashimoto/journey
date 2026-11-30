# MiniGit — GoでGitの内部構造を再構築する

> オフライン完結・Go標準ライブラリのみ・Ubuntu/Linux想定。Gitの仕組みを理解するための**非互換なMiniGit**を段階的に作る学習用ドキュメント。本書だけでMVPを進められるように、実装手順、関数の責務、実行トレース、テスト、参考コードを含めた。

## 1. まず何を作るか — 完成イメージ

~~~bash
minigit init
minigit add main.go
minigit commit -m "First commit"
minigit status
minigit log
~~~

**目的**：現在のファイル群を「後から参照できる一貫したスナップショット」として保存し、過去の記録との関係をたどれるようにする。

完成後は (1)ファイル内容をBlobとして保存、(2)各パスとBlobの対応をTreeへ束ね、(3)親を持つCommitを保存、(4)HEADが指すbranch refを進め、(5)statusとlogで確認できる。Branchとcheckoutは発展編。

**学ぶこと**：ハッシュ関数、content-addressable storage、Merkle DAG、ファイルシステム、参照と不変データ、原子的書込み、3つの作業状態、データ破損の検出、CLIとテスト。

~~~mermaid
flowchart TD
  A["Working Directory: 編集中"] -->|"add"| B["Index: 次のスナップショット"]
  B -->|"commit"| C["Tree: パス→Blob"]
  C --> D["Blob: ファイルのバイト列"]
  E["Commit: Treeと親のID"] --> C
  F["HEAD → Branch Ref"] --> E
~~~

## 2. Gitは何の問題を解決するのか

ファイルを main-final2.go のようにコピーし続けても、**複数ファイルのどの組合せが同時点だったのか**、**前の状態との関係**、**分岐した作業の位置**が不明になる。

Gitはコミットという**時点のまとまり**を保存し、親参照で履歴を構成する。ネットワークに接続しなくてもローカルに履歴がある。本物のGitは分散バージョン管理システムだが、MiniGitのMVPではpush/pullなどネットワーク機能を扱わない。

| 単純なバックアップ | Git系の設計 |
|---|---|
| 任意の名前でコピー | 内容をハッシュで識別 |
| 各コピーの関係が曖昧 | 親Commit参照で履歴を表現 |
| ファイルごとに別々の保存 | Treeでファイル群をまとめる |
| 現在と保留中の変更が混在 | Worktree / Index / Repositoryを区別 |
| ブランチがない | 変化する名前付き参照を持つ |

## 3. Gitの基本データモデル

~~~text
refs/heads/main
      │
      ▼
    Commit C2 ── Parent ──> Commit C1
      │                       │
      Tree                    Tree
      ▼                       ▼
    Tree T2                 Tree T1
      │ main.go               │ main.go
      ▼                       ▼
    Blob B2                 Blob B1
    "v2"                    "v1"
~~~

- **Blob**：あるファイルの内容。ファイル名は含めない。
- **Tree**：その時点のファイル名とBlob IDの対応表。MVPはフラットなパス一覧。
- **Commit**：Tree ID、親Commit ID、メッセージ、日時。
- **Branch**：Commit IDへ向かう、移動可能な名前付き参照。
- **HEAD**：通常「どのbranchを現在選んでいるか」という参照。
- **Index（Staging Area）**：次にコミットする予定の**全ファイルのスナップショット**。

1ファイルが変更されても変更がないBlobは再利用できる。Treeはその時点の全ファイルIDを束ねるので、Commitが「ひとつの状態」を特定できる。

## 4. Blob・Tree・Commitの具体的な形式

### Blob

内容だけをバイト列で保存する。たとえば main.go と copy.go のバイト列が同一なら**同じBlob ID**を共有できる。パス名はTreeが保持する。

### Tree

~~~json
{
  "Entries": [
    {"Path":"README.md","Blob":"（SHA-256の64桁のID）"},
    {"Path":"src/main.go","Blob":"（別のID）"}
  ]
}
~~~

MiniGitではPathを辞書順にしてJSON化する。ファイルmodeや階層的なTreeは保存しない。**本物のGitではTreeオブジェクトはバイナリ形式で、ディレクトリごとに別のTreeを作る**。このJSONはGit互換ではない。

### Commit

~~~json
{
  "Tree":"（Tree ID）",
  "Parent":"（最初のCommitなら空文字）",
  "Message":"First commit",
  "When":"2026-11-02T00:00:00Z"
}
~~~

Parentをたどると時間を遡れる。Whenの文字列をソートして履歴を作るのではない。本物のGitはauthor、committer、複数の親などを扱う。MVPは単一親とUTC日時のみ。

## 5. なぜハッシュからバージョン管理が作れるのか？ 第一原理

### 5.1 ハッシュが提供すること

通常のファイルシステムでは「パス→内容」を解決する。Content-addressable Storageでは「hash(内容)→内容」で探す。MiniGitでは、型の区別と曖昧性の排除のため、次の**オブジェクト全体**にSHA-256をかける。

~~~text
<type> + " " + <bodyのバイト数の10進表現> + NUL(0x00) + <bodyのバイト列>
~~~

本文が6バイトの hello+改行 なら：

~~~text
"blob 6" [00] "hello" [0a]
~~~

ハッシュの入力は合計13バイト。SHA-256は512ビットのブロックを処理しながら内部状態を変化させ、最終的に256ビット（32バイト）のダイジェストを得る。64個の16進文字はその表現である。**同じバイト入力→同じID**。

異なる入力でも理論上同じIDになる可能性は0ではない（固定長出力への写像だから）。ただしSHA-256の偶然の衝突は極めて起こりにくい。読み出した内容をもう一度ハッシュすれば、保存された内容の不一致・破損も発見できる（真正性やアクセス制御の代替にはならない）。

**ハッシュは圧縮ファイルではない**。ハッシュから元の内容を復元することはできない。元の本文をobjectsへ**別途必ず保存する**。

### 5.2 しかしハッシュだけでは成立しない

ハッシュが作るのは内容IDだけ。次の情報はハッシュ値単体では表せない。

| 問い | 必要な構造 |
|---|---|
| 内容はどこにある？ | Blobとオブジェクトストア |
| ファイル名は何？ | Tree |
| どのファイル群を同時に確定した？ | Treeを参照するCommit |
| 前の確定状態は？ | CommitのParent |
| 現在の作業の枝は？ | HEADとBranch ref |
| 何を次に保存する？ | Index |

**結論**：ハッシュによって不変の内容を安定識別し、オブジェクト同士を**IDで参照してグラフにする**ことでバージョン管理が可能になる。

### 5.3 Merkle DAG

Treeの本文にはBlobのIDが含まれる。Blobが変わるとそのIDが変わり、Treeの本文も変わる。したがってTree IDも変わり、Treeを参照するCommit IDも変わる。これがMerkle構造の特徴。

Commitは過去へ向かうParentを持つ。有向・非巡回グラフ（DAG）になるよう設計する。今回の単一親MVPでは基本的に鎖。本物のGitではマージコミットが2つ以上のParentを持ち、枝が合流する。

### 5.4 Gitは差分だけを保存するのか

Gitは概念上**各コミットがスナップショット**を指す。diffを表示するときは対象スナップショットを比較して差分を計算できる。Gitのpackfileは保存効率を上げるためdelta圧縮を行うことがあるが、それは下位の物理的な保存形式の最適化。ユーザーに見えるデータモデルを「パッチだけの連鎖」と考えるのは誤り。

### 5.5 SHA-1とSHA-256

古典的なGitのオブジェクトIDはSHA-1（160bit、40桁16進）。SHA-256を使うリポジトリ形式も存在する。SHA-1には衝突攻撃の実績があり、長期的な設計ではSHA-256を選ぶ動機がある。今回のMiniGitはSHA-256を選ぶ。ただしTree/Commit本文、loose objectの圧縮、index形式が違うため**本物のGitのSHA-256モードとも互換ではない**。

## 6. GitとMiniGitのディスク構造

本物のGit（概念）：

~~~text
.git/
├── HEAD
├── objects/
│   ├── xx/<残りのID>
│   └── pack/
├── refs/heads/main
└── index   # バイナリ形式
~~~

MiniGit：

~~~text
sample/
├── main.go                      # Working Directory
└── .minigit/
    ├── HEAD                     # ref: refs/heads/main
    ├── index.json               # Stage JSON
    ├── objects/
    │   └── ab/cdef...           # 型付きバイト列そのもの
    └── refs/heads/main          # 最新Commit ID
~~~

Gitのloose objectは通常zlib圧縮される。MiniGitは中身を見て学びやすいように**非圧縮**で保存する。名前空間を .minigit とし、既存の .git を絶対に書き換えない。

## 7. Worktree・Index・Repositoryは別の状態

~~~mermaid
flowchart TD
  W["Worktree: 今のファイル"] -->|"add"| I["Index: path→Blob ID"]
  I -->|"commit"| R["Repository: TreeとCommit"]
  R -->|"branch refの更新"| H["HEADが指す先端"]
~~~

実行トレース：

1. main.goに v1 と書く（Worktree=v1）。
2. addでv1をBlob保存。IndexはBlob(v1)を指す。
3. その後main.goにv2を書く（Worktree=v2、Index=v1）。
4. commitすると**Indexのv1**がTreeに入る。
5. statusではIndexとWorktreeが違うため unstaged modified と表示。

Indexは「前回から変えたもののリスト」ではなく、**次に保存する全ファイルの対応表**。だから変更しないファイルのIDもIndexに残る。

## 8. MiniGitのアーキテクチャ・データ型

~~~go
type Stage struct {
    Version int
    Files   map[string]string // path → Blob OID
}
type Entry struct {
    Path string
    Blob string
}
type Tree struct {
    Entries []Entry // パス順にソート
}
type Commit struct {
    Tree    string
    Parent  string
    Message string
    When    string
}
~~~

| 層 | 関数 | 責任 |
|---|---|---|
| CLI | run | サブコマンド解析・エラー出力 |
| Repo | initRepo / repoDir | .minigitの初期化と探索 |
| Object Store | objectBytes / objectID / writeObject / readObject | 内容ID生成、保存、破損確認 |
| Stage | loadStage / saveStage / addFile | 次のスナップショット |
| History | commitRepo / readCommit / logRepo | Treeと親コミット |
| References | headBranch / headID | HEAD→branch→Commit |
| Status | statusRepo | HEAD/Index/Worktree比較 |
| Safety | safeRel / atomicWrite | パス制限と置換の原子性 |

設計思想：保存済みのBlob/Tree/Commitは**内容が変わらない不変オブジェクト**。一方HEADとIndexとbranch refは**可変の入り口**。不変データを新規に書いて、最後に小さな参照を切り替える。

## 9. 出発前準備・ディレクトリ

Goとエディタは**飛行機へ乗る前に**インストールする。標準ライブラリだけでネットワーク不要。Go 1.22以上を目安とする。

~~~bash
go version
go env GOROOT GOOS GOARCH
command -v go
df -h .
mkdir -p "$HOME/projects/minigit"
cd "$HOME/projects/minigit"
go mod init example.com/minigit
GOPROXY=off GOSUMDB=off go env GOPROXY
~~~

~~~text
minigit/
├── go.mod
├── main.go
├── main_test.go
└── README.md
~~~

開発ソースのある場所ではなく、**専用の実験用フォルダ**を別に作る：

~~~bash
cd "$HOME/projects/minigit"
go build -o minigit .
mkdir -p /tmp/minigit-lab
cd /tmp/minigit-lab
"$HOME/projects/minigit/minigit" init
~~~

以降の minigit コマンド例は、ビルドした実行ファイルをPATHに入れるか、同じフルパスで呼ぶという意味。**本番のGitリポジトリやObsidianノートでは試さない。**

## 10. MVPの仕様と完成条件

| 対象 | 決定 |
|---|---|
| コマンド | init, add PATH, commit -m MESSAGE, log, status |
| カレント位置 | 全操作は .minigit の親ディレクトリで行う |
| init | 既存.minigitがあれば拒否、既存.gitに触れない |
| add | root以下の相対的な通常ファイルのみ。途中のsymlinkも拒否 |
| deletion | Indexに既にあるパスが消失したなら add PATH で削除をstage |
| Blob ID | SHA-256 64桁、小文字16進 |
| オブジェクト | type + space + byte-length + NUL + body、生バイト保存 |
| Tree | PathとBlobIDの全件を辞書順に並べたフラットJSON |
| Commit | Tree/Parent/Message/WhenのJSON。親は0または1個 |
| HEAD | ref: refs/heads/main、初回コミットまではmain refなし |
| Index | Stage JSON、毎回原子的に保存 |
| 破損 | ID/オブジェクト型/サイズ/JSONを検証し、明示エラー |
| 非対応 | merge, checkout, push, pull, packfile, mode, symlink追跡, 並列実行 |

完成条件：init→add→commit→log、2回目commitで親をたどれる、index後にworktreeを変えてもcommitはstage版、statusがstaged/unstaged/untrackedを区別、破損内容はreadで拒否する。

## 11. Phase 0：CLIの骨格（15〜30分）

**目標**：コマンドを適切な関数へ振り分ける。**前提**：os.Argsとflagパッケージ。

手順：run(args []string) error を作りswitch args[0]を分岐。mainはrun(os.Args[1:])を呼び、エラーをstderrへ、終了コード1を返す。commitの -m はflag.NewFlagSetでサブコマンド内に解析する。

**確認**：未知コマンド・不足引数が非0終了。**次**：initによるディスク構造作成。

**問い**：深い関数でos.Exitを直接呼び続けるとテストやリソース解放が難しくなるのはなぜ？

## 12. Phase 1：init（30〜60分）

**目標**：既存Gitを壊さず.minigitを初期化。**概念**：ディレクトリとファイル権限。

1. os.Getwd()でrootを決める。
2. os.Mkdir(".minigit",0700)で**既存ならエラー**。
3. objectsとrefs/headsを作る。
4. HEADへ "ref: refs/heads/main\n" を書く。
5. Stage{Version:1,Files:空map}をindex.jsonへ書く。

**完成条件**：HEAD/index/objects/refs/headsがあり、2回目initで既存内容が保持される。**次**：オブジェクト保存。

**Under the hood**：os.MkdirはLinuxのVFSへディレクトリエントリ作成を依頼する。作成された名前はファイルシステムに保存され、プロセス終了後も残る。HEADは単なる小さいテキストファイル。

**バグ例**：無条件のMkdirAllで既存repoを再初期化、未コミット時に空のref文字列を有効なIDとして処理、途中失敗を成功とみなす。

**問い**：初回コミット前のmain refが存在しない理由は？

## 13. Phase 2：SHA-256とオブジェクト保存（60〜90分）

**目標**：同じ本文から同じIDを生成し、IDからバイト列を検証して復元できる。

~~~go
func objectBytes(kind string, body []byte) []byte
func objectID(raw []byte) string
func writeObject(root, kind string, body []byte) (string, error)
func readObject(root, id string) (kind string, body []byte, err error)
~~~

1. fmt.Sprintf("%s %d\x00",kind,len(body))でヘッダを作る（lenはバイト）。
2. ヘッダにbodyを連結し、sha256.Sum256でIDを得る。
3. ID先頭2桁をディレクトリ名、残り62桁をファイル名とする。
4. 同名オブジェクトが既にあれば読込・再検証して再利用。
5. 新規なら同一ディレクトリの一時ファイルへ書込み、Sync、Close、Rename、親ディレクトリSync。
6. 読出しはIDの文字形式、実体の再ハッシュ、型/サイズの検証を行う。

~~~bash
printf 'blob 6\0hello\n' | sha256sum
~~~

この64文字がBlob "hello\n" のID。元の本文バイトは 68 65 6c 6c 6f 0a、ヘッダは 62 6c 6f 62 20 36 00、総13バイト。

**完成条件**：同じ入力→同じID、1バイト変更→異なるID、破損ファイルをreadが拒否。**次**：Index。

**問い**：ハッシュ値だけを保存して本文を捨てたら復元できる？renameとSyncの保証はどう違う？

## 14. Phase 3：addとIndex（60〜100分）

**目標**：Worktreeのある時点をstageする。**概念**：map、パス、参照、永続化。

1. PATHの形式を検証。絶対パス、..、予約ディレクトリ、シンボリックリンク（親を含む）を拒否。
2. os.ReadFileで[]byteを得る。通常ファイル以外を拒否。
3. writeObject("blob",body)でBlobを保存。
4. Stage.Files[PATH]=BlobIDを書き、index.jsonを原子的に置換。
5. 既存stageファイルが削除されたならIndexからPATHを削除する（削除stage）。
6. **commitではWorktreeを再読込しない**。ここがGitのaddの意味。

~~~text
Worktree main.go: "v1\n"
add後: Index["main.go"]=B1
Worktreeを "v2\n" に更新しても Index["main.go"]=B1
~~~

**完成条件**：add→編集→commitでadd時点が選ばれる。**次**：TreeとCommit。

**バグ例**：Indexにパスだけ保存しcommitで再読込する、パスに../を許す、同じファイルの古いBlobIDを更新し忘れる。

**問い**：addは何を保存したのであって、何を保存しなかった？

## 15. Phase 4：commit（80〜130分）

**目標**：Index全体をTreeにし、親付きCommitを保存して参照を進める。

1. Indexをロードし、全BlobIDが存在・一致・型blobであることを確かめる。
2. ファイルパスをソートしTree Entriesを構成。
3. TreeのJSON本文をwriteObject("tree")へ。Tree IDを取得。
4. HEADが指すbranch refから親Commit IDを取得。未コミット時は空文字。
5. HEAD TreeとIndexが同じなら「nothing to commit」（MVPでは空コミット禁止）。
6. Commit{Tree,Parent,Message,When}をJSON化してwriteObject("commit")。
7. **最後にbranch refを新IDへ原子的に更新**。HEADテキストは変わらない。

~~~mermaid
flowchart TD
  A["Indexをロード"] --> B["Blobを検証"]
  B --> C["Treeを保存"]
  C --> D["Commitを保存"]
  D --> E["branch refを更新"]
~~~

この順序で「到達先が完全に存在してから公開」を実現する。ref更新前のクラッシュなら孤立オブジェクトが残る可能性があるが、現行の履歴は比較的保たれる。逆順では**refが未完成のCommitを指す**危険がある。

**完成条件**：1回目Parent=""、2回目Parent=前のCommit ID。**次**：log。

**問い**：Treeが同じでもメッセージや日時が違えばCommit IDは？なぜ最後にrefを更新する？

## 16. Phase 5：log（35〜65分）

**目標**：HEAD→branch→Commit→Parentを反復して履歴表示。

1. refがまだないなら "No commits yet"。
2. readObjectで型commitとハッシュを検証し、JSONでCommitへ復元。
3. ID、日時、メッセージを表示しParentへ移動。
4. 空Parentで終了。循環や破損は訪問済み集合で検知。

**計算量**：履歴件数Hに対して概ねO(H)個のCommitオブジェクトを読む。Tree/Blobはlog表示には不要。**完成条件**：新→旧の順。**次**：status。

**問い**：日時でソートするよりParentを追うほうが意味的に正しい理由は？

## 17. Phase 6：status（70〜120分）

**目標**：3つの保存場所・2つの比較を理解する。

~~~text
HEAD Tree       ↔   Index              = staged changes
Index           ↔   Working Directory  = unstaged changes
~~~

**HEAD↔Index（staged）**

- HEADなし/Indexあり → staged new
- HEADあり/Indexなし → staged deleted
- 両方あるがIDが違う → staged modified

**Index↔Worktree（unstaged）**

- IndexにあるがWorktreeにない → unstaged deleted
- IndexのBlobIDと、現ファイルの本文をハッシュしたIDが違う → unstaged modified
- IndexにないWorktreeファイル → untracked

~~~text
HEAD=Blob(v0), Index=Blob(v1), Worktree=v2
staged modified    main.go
unstaged modified  main.go
~~~

二つ同時に出ても矛盾ではない。**statusは現在の本文をBlobとして保存しない**。IDだけ計算する。そうしないとstatusという読取操作でobjectsが増え続ける。

**完成条件**：commit直後clean、編集→unstaged、add→staged、さらに編集→両方。**次**：発展branch/checkout。

**計算量**：MVPは全追跡ファイルを読み、全バイト数に比例。本物のGitにはstat情報やindexの最適化がある。

**問い**：なぜstatusにHEAD Tree、Index、Worktreeの3者が必要？

## 18. Phase 7（発展）：Branch、HEAD、checkout（90分以上）

**Branchは動く参照名**であり、ファイルの複製ではない。

~~~text
Before:
  HEAD→main→Commit A

branch feature:
  HEAD→main→Commit A
  feature→Commit A

checkout feature:
  HEAD→feature→Commit A

commit on feature:
  feature→Commit B→Parent A
  main→Commit A
~~~

branch featureの設計：

1. 現在のHEAD Commit IDを読む。未コミットなら拒否。
2. 名前は一つのディレクトリ成分だけ許可し、スラッシュや..、.lock、先頭のハイフンを拒否。
3. 既存のrefがないことを確かめ、refs/heads/featureに現在IDを書き込む。
4. **HEADは変更しない**。

checkout featureは**Worktreeのファイルを上書き/削除するので注意**。今回の参考実装には含めない。実装する前に：

1. 対象Commit/Tree/Blobを全て検証する。
2. 未コミット変更・未追跡ファイル衝突・ファイル/ディレクトリ衝突を全件検出し、あるなら拒否。
3. 作成・変更・削除のプランを計算する（対象の明示的なリスト）。
4. 復元データを一時領域で準備し、失敗から戻せる仕組みを設ける。
5. Worktreeへ適用しIndexを対象Treeに合わせ、最後にHEADを書き換える。**複数ファイルの更新は単一のrenameでは原子的にならない**ので、障害回復の設計が必要。

本物のGitには detached HEAD（HEADが特定Commitを直接指す）もあるがMVP外。Git mergeは複数Parent、3-way merge、競合検出が要る。

**問い**：なぜcheckoutは単なるHEADファイルの書き換えでは済まない？

## 19. init→add→commit→logの詳細トレース

~~~bash
mkdir -p /tmp/minigit-lab
cd /tmp/minigit-lab
minigit init
printf 'hello\n' > main.go
minigit add main.go
minigit commit -m "First commit"
~~~

1. シェルがプロセスを起動し、Go runtime初期化後にmainが呼ばれる。
2. initRepoがHEAD/index.json/objects/refs/headsを作る。
3. printfがmain.goへ6バイト（hello+改行）を書き込む。
4. addFileはos.ReadFileで6バイトをRAMに読み、型付き13バイトのBlob rawを作ってSHA-256値Bを得る。
5. .minigit/objects/B先頭2桁/B残り を作り、Index.Files["main.go"]=Bを永続化。
6. commitRepoはIndexを読み、Blob Bが本当に存在し正しいか検証する。
7. Tree{Entries:[{Path:"main.go",Blob:B}]}をJSON化してTree ID Tを保存。
8. HEADのrefs/heads/mainがまだないのでParent=""。Tree:TのCommit ID Cを保存。
9. refs/heads/mainへCを保存。ここで新しい履歴が公開される。
10. logはHEAD→main→Cを読み、Parentが空なので停止。

~~~text
変更後のディスク：
.minigit/
  HEAD                  # ref: refs/heads/main
  index.json            # main.go → B
  objects/<B>           # blob
  objects/<T>           # tree
  objects/<C>           # commit
  refs/heads/main       # C
~~~

次にWorktreeをhello v2へ編集：IndexもHEADもBのままだからunstaged modified。addするとIndexがB2となり、HEAD=B、Index=B2なのでstaged modified。2回目commitでC2.Parent=Cになる。**add時とcommit時の内容の相違を必ず自分で観察する**。

## 20. テスト戦略とエラー処理

### オフライン手動テスト

**注意**：/tmp/minigit-labが未使用の想定。既にinit済みなら**別の空ディレクトリ**を使う。既存の場所を無条件に消さない。

~~~bash
mkdir -p /tmp/minigit-lab
cd /tmp/minigit-lab
minigit init
printf 'hello\n' > main.go
minigit status                 # untracked main.go
minigit add main.go
minigit status                 # staged new main.go
printf 'hello v2\n' > main.go
minigit status                 # staged new + unstaged modified
minigit commit -m "stage v1"
minigit status                 # unstaged modified
minigit add main.go
minigit commit -m "stage v2"
minigit log                    # 2件、新しい順
minigit status                 # clean
~~~

テストケースと期待結果：

| テスト | 操作 | 期待結果 |
|---|---|---|
| 決定性 | 同じtype/bodyを2回ハッシュ | 同じID |
| 型分離 | 同じbodyをblobとtreeでハッシュ | 異なるID |
| 破損 | オブジェクトの1バイトをテスト環境で変更 | 読み込みエラー |
| 不在 | 存在しないIDを読む | 明確なエラー |
| 安全パス | ../secret、絶対パス、.git等 | 拒否 |
| symlink | repo外へのsymlink | 拒否 |
| Stage | add後にWorktreeを編集 | Indexは旧ID |
| 親参照 | 2回commit | C2.Parent=C1 |
| status | HEAD=v0, Index=v1, Worktree=v2 | staged/unstagedの両方 |
| 削除 | 追跡ファイルを削除してadd | 次のTreeから削除 |
| Re-init | 同じrootにinitを2回 | 2回目エラー・内容保存 |
| Empty | 変更なしcommit | 拒否 |
| No network | GOPROXY=off GOSUMDB=offでbuild/test | 成功 |

Goのtesting.T.TempDirで実ファイルを作り、各テストを隔離。関数の値だけをMockするより、実際の保存とロードを含めた統合テストが重要。

### 書込順序と失敗の意味

- Objectは一時ファイル→Sync→Close→Rename→ディレクトリSync。
- Indexとrefも同じ手順で置換する。
- refを**最後に更新**する。ref更新前に失敗した場合は未参照のTree/Commitが残ることがあるが、既存refは以前の値のまま。
- 同時に複数プロセスがcommitすると「最後に書いたref」が他方のcommitを見えなくする競合がある。MVPは単一コマンドずつ実行。発展編でlockやCASを導入。
- 読込時にハッシュ値だけでなく型、サイズ、JSON、参照先を検証する。破損しても黙って回復や上書きをしない。
- チェック後にsymlinkが差し替えられるTOCTOU競合、ファイルシステム障害、悪意あるリポジトリ、巨大ファイルの耐性はMVPで完全には保証しない。

## 21. MiniGitと本物のGitの比較

| 項目 | MiniGit | Git |
|---|---|---|
| ハッシュ | SHA-256、64桁 | SHA-1（40桁）またはSHA-256（64桁） |
| 型付きヘッダ | type size NUL body | 基本原理は同じ |
| Loose objects | 非圧縮のraw | 通常zlib圧縮 |
| Tree | flat JSON path→Blob | 階層ごとのバイナリTree、mode等 |
| Commit | JSON、単一Parent | テキスト、複数Parentやauthor等 |
| Index | JSON map | 専用バイナリ形式とmetadata |
| Status | 全追跡ファイルを読みハッシュ | stat/indexの最適化 |
| Diff | 未実装 | スナップショット比較と各種diff |
| Branch | 発展 | refs、packed refs、reflogなど |
| Checkout | 安全な設計だけ解説 | Worktree/Index/HEAD更新 |
| Remote | なし | push/pull/fetch |
| Packfile | なし | 圧縮・delta格納 |

「同じSHA-256を使うなら互換」とは言えない。**ハッシュに入れるバイト列が同一であること**、保存圧縮、Tree/Commit形式、参照形式まで合わせる必要がある。

## 22. 発展課題

1. inspect OID：ハッシュ検証後にBlob/Tree/Commitを表示。
2. fsck：全refから到達可能なオブジェクトを走査し、壊れた参照・到達不能オブジェクトを報告する。
3. 本物のGit互換loose object：zlib、Tree entryのbinary形式、commit text、SHAの選択を合わせる。
4. 階層Tree：1ディレクトリ1Treeにしてサブツリーを共有。
5. diff：LCSやMyers algorithmを使い行ごとの差を求める。
6. 安全なcheckout：未コミット変更と未追跡衝突を防ぎ、途中障害から復旧する。
7. merge：共通祖先、3-way merge、コンフリクト、複数親Commit。
8. packfile：オブジェクトの圧縮とdelta格納。
9. ロックとCAS：同時実行時の参照競合を防ぐ。
10. GC：refから到達可能なものをmarkし、不要なものをsweep。破壊的削除は安全性検証後だけ。

## 23. 理解度確認問題

1. SHA-256の値だけからBlobを復元できるか？本文はどこに残る？
2. Treeがない場合、Commitは複数ファイルの組合せをどう識別する？
3. 同じBlobを複数のパスやコミットが共有できるのはなぜ？
4. commitが最後に書き換える可変データは何？
5. ブランチはファイル内容のコピーか、Commitの参照か？
6. HEADはbranch refそのものか、通常は何を指す？
7. add後に編集してもcommitに入らない理由は？
8. statusが比較する3つの状態と2つの差は？
9. Gitが「常にパッチだけを保存する」という説明はなぜ不正確？
10. Gitに複数ParentのCommitが必要な場面は？
11. 原子的なrenameと耐久的なfsyncは何が違う？
12. スナップショットが不変なら、どの情報が可変である必要がある？

**解答**：1.不可。objectsにraw本文。2.Tree等が必要。3.同じ型+バイト列→同じID。4.branch ref。5.参照。6.通常branch ref名。7.Indexはadd時点のBlobID。8.HEAD/Index/Worktree、HEAD↔IndexとIndex↔Worktree。9.論理モデルはスナップショットでありpackfileのdeltaは保存最適化。10.merge。11.切替と媒体への記録確定は別の保証。12.Index、HEAD、refsなど。

## 24. 参考実装 — main.go（自力実装の後の照合用）

次の単一ファイル版は標準ライブラリのみ。**まず11〜17章で自分で書き、迷った部分を照合する**。checkoutやmergeはなく、単一ユーザー・単一プロセス前提。下のコードを一つの main.go に配置してビルドする。

~~~go
package main

import (
    "bytes"
    "crypto/sha256"
    "encoding/hex"
    "encoding/json"
    "errors"
    "flag"
    "fmt"
    "io/fs"
    "os"
    "path/filepath"
    "sort"
    "strconv"
    "strings"
    "time"
)

const stageVersion = 1

type Stage struct {
    Version int
    Files   map[string]string
}
type Entry struct {
    Path string
    Blob string
}
type Tree struct {
    Entries []Entry
}
type Commit struct {
    Tree    string
    Parent  string
    Message string
    When    string
}

func repoDir() (string, error) {
    cwd, err := os.Getwd()
    if err != nil {
        return "", err
    }
    root := filepath.Join(cwd, ".minigit")
    st, err := os.Lstat(root)
    if err != nil {
        return "", errors.New("not a MiniGit repository; run init")
    }
    if !st.IsDir() || st.Mode()&os.ModeSymlink != 0 {
        return "", errors.New("unsafe .minigit")
    }
    return root, nil
}

func atomicWrite(path string, data []byte, perm fs.FileMode) error {
    dir := filepath.Dir(path)
    if err := os.MkdirAll(dir, 0700); err != nil {
        return err
    }
    f, err := os.CreateTemp(dir, ".tmp-")
    if err != nil {
        return err
    }
    tmp := f.Name()
    defer os.Remove(tmp)
    if err := f.Chmod(perm); err != nil {
        f.Close()
        return err
    }
    if _, err := f.Write(data); err != nil {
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
    if err := os.Rename(tmp, path); err != nil {
        return err
    }
    d, err := os.Open(dir)
    if err != nil {
        return err
    }
    defer d.Close()
    return d.Sync()
}

func initRepo() error {
    cwd, err := os.Getwd()
    if err != nil {
        return err
    }
    root := filepath.Join(cwd, ".minigit")
    if err := os.Mkdir(root, 0700); err != nil {
        return fmt.Errorf("init refused (maybe already exists): %w", err)
    }
    if err := os.MkdirAll(filepath.Join(root, "objects"), 0700); err != nil {
        return err
    }
    if err := os.MkdirAll(filepath.Join(root, "refs", "heads"), 0700); err != nil {
        return err
    }
    if err := atomicWrite(filepath.Join(root, "HEAD"), []byte("ref: refs/heads/main\n"), 0600); err != nil {
        return err
    }
    return saveStage(root, Stage{Version: stageVersion, Files: map[string]string{}})
}

func objectBytes(kind string, body []byte) []byte {
    header := []byte(fmt.Sprintf("%s %d\x00", kind, len(body)))
    return append(header, body...)
}

func objectID(raw []byte) string {
    digest := sha256.Sum256(raw)
    return hex.EncodeToString(digest[:])
}

func validID(id string) bool {
    if len(id) != 64 {
        return false
    }
    decoded, err := hex.DecodeString(id)
    return err == nil && len(decoded) == 32 && hex.EncodeToString(decoded) == id
}

func objectPath(root, id string) (string, error) {
    if !validID(id) {
        return "", errors.New("invalid object ID")
    }
    return filepath.Join(root, "objects", id[:2], id[2:]), nil
}

func writeObject(root, kind string, body []byte) (string, error) {
    if kind != "blob" && kind != "tree" && kind != "commit" {
        return "", errors.New("invalid object type")
    }
    raw := objectBytes(kind, body)
    id := objectID(raw)
    path, err := objectPath(root, id)
    if err != nil {
        return "", err
    }
    if st, err := os.Lstat(path); err == nil {
        if !st.Mode().IsRegular() {
            return "", errors.New("object path is not a regular file")
        }
        oldKind, oldBody, err := readObject(root, id)
        if err != nil {
            return "", err
        }
        if oldKind != kind || !bytes.Equal(oldBody, body) {
            return "", errors.New("object collision or corruption")
        }
        return id, nil
    } else if !os.IsNotExist(err) {
        return "", err
    }
    return id, atomicWrite(path, raw, 0600)
}

func readObject(root, id string) (string, []byte, error) {
    path, err := objectPath(root, id)
    if err != nil {
        return "", nil, err
    }
    st, err := os.Lstat(path)
    if err != nil {
        return "", nil, err
    }
    if !st.Mode().IsRegular() {
        return "", nil, errors.New("object is not a regular file")
    }
    raw, err := os.ReadFile(path)
    if err != nil {
        return "", nil, err
    }
    if objectID(raw) != id {
        return "", nil, errors.New("corrupt object: digest mismatch")
    }
    zero := bytes.IndexByte(raw, 0)
    if zero < 0 {
        return "", nil, errors.New("invalid object header")
    }
    header := strings.SplitN(string(raw[:zero]), " ", 2)
    if len(header) != 2 {
        return "", nil, errors.New("invalid object header")
    }
    kind := header[0]
    if kind != "blob" && kind != "tree" && kind != "commit" {
        return "", nil, errors.New("unknown object type")
    }
    n, err := strconv.Atoi(header[1])
    if err != nil || n < 0 || n != len(raw)-zero-1 {
        return "", nil, errors.New("invalid object length")
    }
    return kind, raw[zero+1:], nil
}

// Lexical validation only: old committed paths remain valid after the file is deleted.
func validRelative(name string) (string, error) {
    if !filepath.IsLocal(name) || name == "." || filepath.Clean(name) != name {
        return "", errors.New("unsafe relative path")
    }
    rel := filepath.ToSlash(name)
    if rel == ".minigit" || strings.HasPrefix(rel, ".minigit/") ||
        rel == ".git" || strings.HasPrefix(rel, ".git/") {
        return "", errors.New("reserved path")
    }
    return rel, nil
}

// Reject symlinks in current worktree components; missing components are okay
// when a previously tracked path has been deleted.
func checkNoSymlink(root, rel string) error {
    current := filepath.Dir(root)
    parts := strings.Split(filepath.FromSlash(rel), string(os.PathSeparator))
    for i, part := range parts {
        current = filepath.Join(current, part)
        info, err := os.Lstat(current)
        if os.IsNotExist(err) {
            return nil
        }
        if err != nil {
            return err
        }
        if info.Mode()&os.ModeSymlink != 0 {
            return errors.New("symlink path is unsupported")
        }
        if i < len(parts)-1 && !info.IsDir() {
            return errors.New("parent is not a directory")
        }
    }
    return nil
}

func stagePath(root string) string {
    return filepath.Join(root, "index.json")
}

func loadStage(root string) (Stage, error) {
    data, err := os.ReadFile(stagePath(root))
    if err != nil {
        return Stage{}, err
    }
    var s Stage
    if err := json.Unmarshal(data, &s); err != nil {
        return Stage{}, err
    }
    if s.Version != stageVersion || s.Files == nil {
        return Stage{}, errors.New("invalid index header")
    }
    for p, id := range s.Files {
        if _, err := validRelative(filepath.FromSlash(p)); err != nil || !validID(id) {
            return Stage{}, errors.New("invalid index entry")
        }
    }
    return s, nil
}

func saveStage(root string, s Stage) error {
    data, err := json.MarshalIndent(s, "", "  ")
    if err != nil {
        return err
    }
    return atomicWrite(stagePath(root), append(data, '\n'), 0600)
}

func addFile(root, name string) error {
    rel, err := validRelative(name)
    if err != nil {
        return err
    }
    if err := checkNoSymlink(root, rel); err != nil {
        return err
    }
    stage, err := loadStage(root)
    if err != nil {
        return err
    }
    path := filepath.Join(filepath.Dir(root), filepath.FromSlash(rel))
    info, err := os.Lstat(path)
    if os.IsNotExist(err) {
        if _, ok := stage.Files[rel]; !ok {
            return errors.New("file absent and not tracked")
        }
        delete(stage.Files, rel)
        return saveStage(root, stage)
    }
    if err != nil {
        return err
    }
    if !info.Mode().IsRegular() {
        return errors.New("only regular files are supported")
    }
    data, err := os.ReadFile(path)
    if err != nil {
        return err
    }
    id, err := writeObject(root, "blob", data)
    if err != nil {
        return err
    }
    stage.Files[rel] = id
    return saveStage(root, stage)
}

// This check also prevents a corrupted HEAD from creating arbitrary ref paths.
func headBranch(root string) (string, error) {
    data, err := os.ReadFile(filepath.Join(root, "HEAD"))
    if err != nil {
        return "", err
    }
    text := string(data)
    if !strings.HasPrefix(text, "ref: refs/heads/") || !strings.HasSuffix(text, "\n") {
        return "", errors.New("invalid HEAD")
    }
    name := strings.TrimSuffix(strings.TrimPrefix(text, "ref: refs/heads/"), "\n")
    if len(name) == 0 {
        return "", errors.New("empty branch name")
    }
    for i := 0; i < len(name); i++ {
        c := name[i]
        letter := (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z')
        digit := c >= '0' && c <= '9'
        if !letter && !(i > 0 && (digit || c == '_' || c == '-')) {
            return "", errors.New("unsafe branch name")
        }
    }
    return name, nil
}

func refPath(root, branch string) string {
    return filepath.Join(root, "refs", "heads", branch)
}

func headID(root string) (string, error) {
    branch, err := headBranch(root)
    if err != nil {
        return "", err
    }
    data, err := os.ReadFile(refPath(root, branch))
    if os.IsNotExist(err) {
        return "", nil // unborn branch
    }
    if err != nil {
        return "", err
    }
    id := strings.TrimSpace(string(data))
    if !validID(id) {
        return "", errors.New("invalid branch ref")
    }
    return id, nil
}

func readCommit(root, id string) (Commit, error) {
    kind, body, err := readObject(root, id)
    if err != nil {
        return Commit{}, err
    }
    if kind != "commit" {
        return Commit{}, errors.New("expected commit")
    }
    var c Commit
    if err := json.Unmarshal(body, &c); err != nil {
        return Commit{}, err
    }
    if !validID(c.Tree) || (c.Parent != "" && !validID(c.Parent)) {
        return Commit{}, errors.New("invalid commit references")
    }
    return c, nil
}

func readTree(root, id string) (map[string]string, error) {
    kind, body, err := readObject(root, id)
    if err != nil {
        return nil, err
    }
    if kind != "tree" {
        return nil, errors.New("expected tree")
    }
    var tree Tree
    if err := json.Unmarshal(body, &tree); err != nil {
        return nil, err
    }
    files := make(map[string]string)
    prev := ""
    for _, entry := range tree.Entries {
        if entry.Path <= prev || !validID(entry.Blob) {
            return nil, errors.New("invalid tree order or entry")
        }
        if _, err := validRelative(filepath.FromSlash(entry.Path)); err != nil {
            return nil, err
        }
        files[entry.Path] = entry.Blob
        prev = entry.Path
    }
    return files, nil
}

func filesAtHEAD(root string) (map[string]string, error) {
    id, err := headID(root)
    if err != nil {
        return nil, err
    }
    if id == "" {
        return map[string]string{}, nil
    }
    commit, err := readCommit(root, id)
    if err != nil {
        return nil, err
    }
    return readTree(root, commit.Tree)
}

func equalFiles(a, b map[string]string) bool {
    if len(a) != len(b) {
        return false
    }
    for path, id := range a {
        if b[path] != id {
            return false
        }
    }
    return true
}

func commitRepo(root, message string) (string, error) {
    if strings.TrimSpace(message) == "" {
        return "", errors.New("empty message")
    }
    stage, err := loadStage(root)
    if err != nil {
        return "", err
    }
    prev, err := filesAtHEAD(root)
    if err != nil {
        return "", err
    }
    if equalFiles(prev, stage.Files) {
        return "", errors.New("nothing to commit")
    }
    paths := make([]string, 0, len(stage.Files))
    for p := range stage.Files {
        paths = append(paths, p)
    }
    sort.Strings(paths)
    tree := Tree{Entries: make([]Entry, 0, len(paths))}
    for _, path := range paths {
        id := stage.Files[path]
        kind, _, err := readObject(root, id)
        if err != nil {
            return "", err
        }
        if kind != "blob" {
            return "", errors.New("index must point to blobs")
        }
        tree.Entries = append(tree.Entries, Entry{Path: path, Blob: id})
    }
    treeBody, err := json.Marshal(tree)
    if err != nil {
        return "", err
    }
    treeID, err := writeObject(root, "tree", treeBody)
    if err != nil {
        return "", err
    }
    parent, err := headID(root)
    if err != nil {
        return "", err
    }
    commit := Commit{
        Tree: treeID, Parent: parent, Message: message,
        When: time.Now().UTC().Format(time.RFC3339Nano),
    }
    body, err := json.Marshal(commit)
    if err != nil {
        return "", err
    }
    id, err := writeObject(root, "commit", body)
    if err != nil {
        return "", err
    }
    branch, err := headBranch(root)
    if err != nil {
        return "", err
    }
    if err := atomicWrite(refPath(root, branch), []byte(id+"\n"), 0600); err != nil {
        return "", err
    }
    return id, nil
}

func logRepo(root string) error {
    id, err := headID(root)
    if err != nil {
        return err
    }
    if id == "" {
        fmt.Println("No commits yet")
        return nil
    }
    seen := make(map[string]bool)
    for id != "" {
        if seen[id] {
            return errors.New("cycle in commit history")
        }
        seen[id] = true
        commit, err := readCommit(root, id)
        if err != nil {
            return err
        }
        fmt.Printf("commit %s\nDate: %s\n\n    %s\n\n", id, commit.When, commit.Message)
        id = commit.Parent
    }
    return nil
}

func statusRepo(root string) error {
    stage, err := loadStage(root)
    if err != nil {
        return err
    }
    head, err := filesAtHEAD(root)
    if err != nil {
        return err
    }
    var lines []string
    keys := make(map[string]bool)
    for p := range head {
        keys[p] = true
    }
    for p := range stage.Files {
        keys[p] = true
    }
    for p := range keys {
        h, inHead := head[p]
        s, inStage := stage.Files[p]
        switch {
        case !inHead && inStage:
            lines = append(lines, "staged new       "+p)
        case inHead && !inStage:
            lines = append(lines, "staged deleted   "+p)
        case inHead && inStage && h != s:
            lines = append(lines, "staged modified  "+p)
        }
    }
    for p, id := range stage.Files {
        if err := checkNoSymlink(root, p); err != nil {
            return err
        }
        path := filepath.Join(filepath.Dir(root), filepath.FromSlash(p))
        data, err := os.ReadFile(path)
        if os.IsNotExist(err) {
            lines = append(lines, "unstaged deleted "+p)
            continue
        }
        if err != nil {
            return err
        }
        if objectID(objectBytes("blob", data)) != id {
            lines = append(lines, "unstaged modified "+p)
        }
    }
    err = filepath.WalkDir(filepath.Dir(root), func(path string, d fs.DirEntry, walkErr error) error {
        if walkErr != nil {
            return walkErr
        }
        if d.IsDir() {
            if path == root || (path != filepath.Dir(root) && d.Name() == ".git") {
                return filepath.SkipDir
            }
            return nil
        }
        if d.Type()&os.ModeSymlink != 0 {
            return nil
        }
        info, err := d.Info()
        if err != nil {
            return err
        }
        if !info.Mode().IsRegular() {
            return nil
        }
        rel, err := filepath.Rel(filepath.Dir(root), path)
        if err != nil {
            return err
        }
        rel = filepath.ToSlash(rel)
        if _, tracked := stage.Files[rel]; !tracked {
            lines = append(lines, "untracked        "+rel)
        }
        return nil
    })
    if err != nil {
        return err
    }
    sort.Strings(lines)
    if len(lines) == 0 {
        fmt.Println("clean")
        return nil
    }
    for _, line := range lines {
        fmt.Println(line)
    }
    return nil
}

func run(args []string) error {
    if len(args) == 0 {
        return errors.New("usage: minigit init | add PATH | commit -m MESSAGE | log | status")
    }
    if args[0] == "init" {
        if len(args) != 1 {
            return errors.New("usage: minigit init")
        }
        if err := initRepo(); err != nil {
            return err
        }
        fmt.Println("Initialized .minigit")
        return nil
    }
    root, err := repoDir()
    if err != nil {
        return err
    }
    switch args[0] {
    case "add":
        if len(args) != 2 {
            return errors.New("usage: minigit add PATH")
        }
        return addFile(root, args[1])
    case "commit":
        flags := flag.NewFlagSet("commit", flag.ContinueOnError)
        message := flags.String("m", "", "commit message")
        if err := flags.Parse(args[1:]); err != nil {
            return err
        }
        if flags.NArg() != 0 {
            return errors.New("usage: minigit commit -m MESSAGE")
        }
        id, err := commitRepo(root, *message)
        if err != nil {
            return err
        }
        fmt.Println("Committed", id)
        return nil
    case "log":
        if len(args) != 1 {
            return errors.New("usage: minigit log")
        }
        return logRepo(root)
    case "status":
        if len(args) != 1 {
            return errors.New("usage: minigit status")
        }
        return statusRepo(root)
    default:
        return fmt.Errorf("unknown command: %s", args[0])
    }
}

func main() {
    if err := run(os.Args[1:]); err != nil {
        fmt.Fprintln(os.Stderr, "error:", err)
        os.Exit(1)
    }
}
~~~

### 追加のmain_test.go例

最小限の回帰テストを先に書く。テストの途中でcwdを変更するため、並列テストと組み合わせないこと。ここにはリポジトリ初期化、Blobの決定性と破損、stage→commitが含まれる。さらに20章の表をもとに自分で追加する。

~~~go
package main

import (
    "os"
    "path/filepath"
    "testing"
)

func TestObjectRoundTrip(t *testing.T) {
    root := t.TempDir()
    body := []byte("hello\n")
    a, err := writeObject(root, "blob", body)
    if err != nil { t.Fatal(err) }
    b, err := writeObject(root, "blob", body)
    if err != nil { t.Fatal(err) }
    if a != b { t.Fatal("content IDs differ") }
    kind, got, err := readObject(root, a)
    if err != nil || kind != "blob" || string(got) != string(body) {
        t.Fatalf("round trip: %s %q %v", kind, got, err)
    }
    path, _ := objectPath(root, a)
    if err := os.WriteFile(path, []byte("corrupt"), 0600); err != nil { t.Fatal(err) }
    if _, _, err := readObject(root, a); err == nil {
        t.Fatal("corruption not detected")
    }
}

func TestStageCommit(t *testing.T) {
    old, err := os.Getwd()
    if err != nil { t.Fatal(err) }
    t.Cleanup(func() { _ = os.Chdir(old) })
    lab := t.TempDir()
    if err := os.Chdir(lab); err != nil { t.Fatal(err) }
    if err := initRepo(); err != nil { t.Fatal(err) }
    if err := os.WriteFile("main.go", []byte("v1\n"), 0600); err != nil { t.Fatal(err) }
    root := filepath.Join(lab, ".minigit")
    if err := addFile(root, "main.go"); err != nil { t.Fatal(err) }
    if err := os.WriteFile("main.go", []byte("v2\n"), 0600); err != nil { t.Fatal(err) }
    first, err := commitRepo(root, "v1 snapshot")
    if err != nil { t.Fatal(err) }
    c, err := readCommit(root, first)
    if err != nil { t.Fatal(err) }
    files, err := readTree(root, c.Tree)
    if err != nil { t.Fatal(err) }
    kind, body, err := readObject(root, files["main.go"])
    if err != nil || kind != "blob" || string(body) != "v1\n" {
        t.Fatalf("commit must use staged v1, got %q, %v", body, err)
    }
}
~~~

Goのテスト出発前確認：

~~~bash
GOPROXY=off GOSUMDB=off gofmt -w main.go main_test.go
GOPROXY=off GOSUMDB=off go test ./...
GOPROXY=off GOSUMDB=off go vet ./...
GOPROXY=off GOSUMDB=off go build -o minigit .
~~~

### 参考実装の限界を理解する

- 同時実行、TOCTOU、悪意あるディレクトリ/オブジェクト、極端に大きなファイルへの完全な防御はない。実験環境を限定する。
- 古いTreeのパスは、Working Directoryから削除されたあとも有効。だから保存済みTreeの検証は**字句的な相対パスチェック**とし、実ファイルの存在を必須にしていない。
- branch作成・checkout・復元の実装は**発展課題**であり、本MVPではコマンドとして提供していない。特にcheckoutはデータを失う危険があるので安易に追加しない。
- このコードは形式を明確にし、教育に必要な呼び出し関係を見せることが目的。Git互換バージョンは別プロジェクトで扱う。

## 25. 最終チェックリスト

- [ ] Goをオフラインでビルドでき、開発フォルダとテストrepoを分離した
- [ ] .gitと.minigitの違いを説明し、.gitを書き換えない
- [ ] SHA-256は内容そのものを保存しないと説明できる
- [ ] Blob、Tree、Commit、HEAD、branch、Indexを区別できる
- [ ] 型・サイズ・NUL・本文のバイト列を再現できる
- [ ] 同じ本文のBlobは同じID、異なる型は異なるID
- [ ] 読込時にハッシュ、型、サイズを検証できる
- [ ] addがWorktreeの**その瞬間**をstageする理由を理解した
- [ ] commitがIndex全体からTreeを作り、最後にrefを更新する
- [ ] logがParentを反復して辿る
- [ ] statusが3状態・2比較を正しく表示する
- [ ] checkoutの破壊リスクと安全な事前検証の意味を理解した
- [ ] Goのテスト・ビルドがネットワークOFFで動く
- [ ] 実際のGitとはバイナリ互換でない点を説明できる

## 参考資料（本文だけでMVPを実装できる。外部リンクは帰国後の発展用）

- [Pro Git — Git Objects](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects)
- [Pro Git — Git References](https://git-scm.com/book/en/v2/Git-Internals-Git-References)
- [Git index format](https://git-scm.com/docs/gitformat-index)
- [Git repository layout](https://git-scm.com/docs/gitrepository-layout)
- [Write Yourself a Git!](https://wyag.thb.lt/)
- [Git Internals / ugit](https://www.leshenko.net/p/ugit/)
- [Build Your Own X](https://github.com/codecrafters-io/build-your-own-x)

本文・コードは独自に再構成した学習用素材。**機内の第一歩はPhase 0 → Phase 1 → Phase 2**。「自分で13バイトを作り、ハッシュを求め、保存した本文を検証して読み直す」経験から始めよう。
