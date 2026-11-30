1. コンピューターは、電気信号からどうやって0と1を読み取るのか？
    
2. なぜプリアンブルとして `10101010...` を送る必要があるのか？
    
3. 周波数やクロックは何を意味し、どうやって受信側が同期するのか？
    

これらはすべてつながっています。

## 1. まず全体像：何を解決しようとしているのか？

結論からいうと、受信側が電気信号を正しいタイミングで読み取り、元のビット列を復元できるようにすることが目的です。

例えば、送信側のコンピューターAが、コンピューターBに次のビット列を送りたいとします。

`10111000`

コンピューターAのLANアダプタは、これを電気信号に変換してLANケーブルに流します。

一方、コンピューターBのLANアダプタは、その電気信号から元の `10111000` を復元する必要があります。

ここで問題があります。

LANケーブルを流れてくるのは「0」と「1」という数字ではなく、時間とともに変化する電気信号だということです。

受信側は、次の2つを判断しなければなりません。

- 電圧などの信号の状態から、0と1のどちらなのか？
    
- どこからどこまでが1ビットなのか？
    

1つ目は比較的簡単です。

例えば、単純化して次のようなルールを使うとします。

|電圧|ビット|
|---|---|
|5V|1|
|0V|0|

※実際のEthernetでは、単純に5Vを1、0Vを0として送るわけではありません。まずは概念を理解するための例です。

しかし、2つ目の問題が難しいのです。

## 2. 問題：ビットの区切りはどうやって判断する？

ここが今回の最重要ポイントです。

例えば、受信側が次の電気信号を受け取ったとしましょう。

受信した信号の例

縦方向が電圧、横方向が時間。点線は説明用に描いたビットの境界です。

この図には、8つのビットが含まれています。

`11111000`

しかし、実際の電気信号には、図の点線のような「ビットの境界」は存在しません。

電圧が高い状態が長く続いているだけです。

それでは、受信側はどうやって次の違いを判断するのでしょうか？

- `11111000`
    
- `111000`
    
- `1100`
    

どれも、単に電圧が高い状態から低い状態へ変化しているだけです。

もし受信側が1ビットの時間を正確に把握できなければ、同じ電気信号を違うビット列として解釈してしまいます。

そこで必要になるのが、**クロック（Clock）**です。

## 3. クロックとは何か？ 周波数との関係

クロックとは、コンピューターが動作のタイミングを合わせるために利用する、規則的な信号です。

例えば、10BASE-TというEthernet規格は10Mbpsで通信します。

10Mbpsとは、1秒間に1,000万ビットを伝送する速度です。

したがって、1ビットを送るのに使える時間は、

\[ \frac{1}{10,000,000}=0.0000001\text{秒} \]

つまり、

\[ \boxed{1ビット=100\text{ナノ秒}} \]

になります。

受信側は100ナノ秒ごとに1ビットを取り出せればよいわけです。

10Mbpsで1010を送る場合

100nsごとに1ビットが進む。これは図2.25と同じ、単純化した電圧表現です。

ここで周波数の話につながります。

### 周波数とは？

周波数とは、ある現象が1秒間に何回繰り返されるかを表す数値です。

単位はHz（ヘルツ）です。

例えば、

- 1Hz：1秒間に1回
    
- 100Hz：1秒間に100回
    
- 1MHz：1秒間に100万回
    
- 10MHz：1秒間に1,000万回
    

です。

10MHzのクロックなら、1周期の長さは100ナノ秒です。

ただし、ここで注意があります。

10Mbpsと10MHzは同じ意味ではありません。

- Mbps：1秒間に伝送するビット数
    
- MHz：1秒間に繰り返す周期の数
    

です。

例えば、先ほどの `1010` の電気信号では、`10` で1周期になります。

1周期は200ナノ秒なので、この波形の繰り返し周波数は5MHzです。

一方、ビットを読み取るタイミングは100ナノ秒ごと、つまり10MHz相当です。

ビットレートと信号の周波数は、区別して考える必要があります。

## 4. では、プリアンブルは何のためにある？

いよいよ166〜167ページの説明につながります。

Ethernetでは、フレームの前に次のパターンを送ります。

`10101010 10101010 10101010 ...`

これがプリアンブルです。

長さは7バイト、つまり56ビットです。

なぜ `10101010` なのでしょうか？

それは、0と1が交互に変化することで、規則的なタイミングを持つ信号を作れるからです。

先ほどの100ナノ秒の例を考えましょう。

- 1を100ナノ秒間送る
    
- 0を100ナノ秒間送る
    
- 1を100ナノ秒間送る
    
- 0を100ナノ秒間送る
    

この動作が繰り返されます。

受信側から見ると、信号が規則的な間隔で変化しています。

この変化を観測すれば、「このくらいの時間間隔でビットが送られてくるのだな」と判断できます。

これが、プリアンブルでタイミングを合わせるということです。

### 受信側は内部で何をしている？

実際の10BASE-TのPHY（物理層の送受信回路）には、PLL（Phase-Locked Loop、位相同期ループ）などを使うクロック復元回路があります。

仕組みを簡略化すると、次の流れです。

1. 受信側にも、一定の周期で動作するクロック回路がある。
    
2. 送信側から規則的な信号の変化が届く。
    
3. 受信側は、信号の変化が自分のクロックに対して早いか遅いかを調べる。
    
4. そのズレを小さくするように、クロックの位相や周期を調整する。
    
5. 結果として、受信側の読み取りタイミングが送信側に合っていく。
    

これをクロックリカバリー（Clock Recovery）と呼びます。

実際にEthernet用PHYのデータシートでも、受信したマンチェスター符号からPLLがクロックを復元する仕組みが説明されています。

ww1.microchip.com+1

ここで重要なのは、送信側と受信側にそれぞれクロックがあっても、完全に同じタイミングで動いているとは限らないことです。

例えば、送信側が正確に100ナノ秒ごとに送っていても、受信側が101ナノ秒ごとに読み取ると、少しずつズレが蓄積します。

50ビット後には50ナノ秒のズレになります。

これは1ビットの半分に相当するため、読み取りに問題が起きる可能性があります。

※この1ナノ秒の誤差は仕組みを説明するために誇張した例です。

プリアンブルは、受信側がデータ本体を読み始める前に、このようなタイミングのズレを調整するための規則的な信号を提供します。

## 5. SFD（スタート・フレーム・デリミタ）の役割

ここまで理解できると、167ページの図2.25が読めるようになります。

プリアンブルは56ビットの交互パターンです。

その直後に8ビットのSFDが続きます。

プリアンブル

10101010 …

56ビット

SFD

10101011

8ビット

タイミングを合わせる

フレーム開始を知らせる

プリアンブルは `10101010...` と規則的に続きます。

しかし、SFDの最後は `11` です。

つまり、今まで交互に変化していたパターンが崩れます。

受信側はこれを見つけて、次からEthernetフレーム本体が始まると認識します。

言い換えると、

- プリアンブル：いつ読むべきかを合わせる。
    
- SFD：どこからフレームが始まるかを知らせる。
    

という役割分担です。

なお、これは本のように先に送られるビットから書いた表記です。EthernetのSFDは通常、1バイトの値としては `0xD5` と表記されます。

## 6. 168ページの「クロック信号とデータ信号を合成する」とは？

ここがもう一つの重要な部分です。

168ページには3つの信号が描かれています。

- (a) データ信号
    
- (b) クロック信号
    
- (c) クロック信号＋データ信号
    

これは、マンチェスター符号化という考え方を説明しています。

### なぜ合成する必要がある？

さきほど、同じビットが連続すると信号に変化がなくなり、タイミングを判断しにくいと説明しました。

それならば、データそのものに、タイミングを判断できる変化を埋め込めばよいのです。

マンチェスター符号化では、各ビットの中央で必ず信号を変化させます。

本の図の規約に従うと、

マンチェスター符号の1ビット

1では高→低、0では低→高。どちらでも中央に変化が生じます。

例えば、`11111111` というデータを送ったとしても、各ビットの中央で電圧が変化します。

したがって受信側は、同じデータが続いていても、信号の変化からクロックを復元できます。

図2.26(c)は、この仕組みを表現したものです。

図の真理値表から分かるように、(a)と(b)の合成にはXOR（排他的論理和）を使っています。

|データ信号(a)|クロック(b)|送信信号(c)|
|---|---|---|
|0|0|0|
|0|1|1|
|1|0|1|
|1|1|0|

クロック信号はビット中央で変化します。そのため、XORした結果も、ビット中央で必ず変化します。

受信側は、その変化のタイミングを追跡し、変化の向きなどから元のデータを復元します。

つまり、実際にはクロック用の信号線を別途用意しなくても、1つの送信信号からデータとタイミングの両方を取り出せるのです。

10BASE-Tでは、このマンチェスター符号化が使われます。ただし、100BASE-TXや1000BASE-Tなど、より高速なEthernetでは異なる符号化方式が使われます。

onlinedocs.microchip.com+1

## 7. 最後に、送信から受信までの流れを整理しよう

ここまでの話を、1つの通信としてまとめます。

#chatgpt-mermaid-_r_lg_{font-family:ui-monospace,SFMono-Regular,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace,-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(234, 255, 236);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_lg_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_lg_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_lg_ .error-icon{fill:rgba(234, 255, 236, 0.03);}#chatgpt-mermaid-_r_lg_ .error-text{fill:rgb(234, 255, 236);stroke:rgb(234, 255, 236);}#chatgpt-mermaid-_r_lg_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_lg_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_lg_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_lg_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_lg_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_lg_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_lg_ .marker{fill:rgba(234, 255, 236, 0.498);stroke:rgba(234, 255, 236, 0.498);}#chatgpt-mermaid-_r_lg_ .marker.cross{stroke:rgba(234, 255, 236, 0.498);}#chatgpt-mermaid-_r_lg_ svg{font-family:ui-monospace,SFMono-Regular,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace,-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_lg_ p{margin:0;}#chatgpt-mermaid-_r_lg_ .label{font-family:ui-monospace,SFMono-Regular,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace,-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(234, 255, 236);}#chatgpt-mermaid-_r_lg_ .cluster-label text{fill:rgb(234, 255, 236);}#chatgpt-mermaid-_r_lg_ .cluster-label span{color:rgb(234, 255, 236);}#chatgpt-mermaid-_r_lg_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_lg_ .label text,#chatgpt-mermaid-_r_lg_ span{fill:rgb(234, 255, 236);color:rgb(234, 255, 236);}#chatgpt-mermaid-_r_lg_ .node rect,#chatgpt-mermaid-_r_lg_ .node circle,#chatgpt-mermaid-_r_lg_ .node ellipse,#chatgpt-mermaid-_r_lg_ .node polygon,#chatgpt-mermaid-_r_lg_ .node path{fill:rgb(11, 61, 42);stroke:rgb(126, 249, 204);stroke-width:1px;}#chatgpt-mermaid-_r_lg_ .rough-node .label text,#chatgpt-mermaid-_r_lg_ .node .label text,#chatgpt-mermaid-_r_lg_ .image-shape .label,#chatgpt-mermaid-_r_lg_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_lg_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_lg_ .rough-node .label,#chatgpt-mermaid-_r_lg_ .node .label,#chatgpt-mermaid-_r_lg_ .image-shape .label,#chatgpt-mermaid-_r_lg_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_lg_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_lg_ .root .anchor path{fill:rgba(234, 255, 236, 0.498)!important;stroke-width:0;stroke:rgba(234, 255, 236, 0.498);}#chatgpt-mermaid-_r_lg_ .arrowheadPath{fill:rgba(234, 255, 236, 0.498);}#chatgpt-mermaid-_r_lg_ .edgePath .path{stroke:rgba(234, 255, 236, 0.498);stroke-width:1px;}#chatgpt-mermaid-_r_lg_ .flowchart-link{stroke:rgba(234, 255, 236, 0.498);fill:none;}#chatgpt-mermaid-_r_lg_ .edgeLabel{background-color:rgb(4, 8, 5);text-align:center;}#chatgpt-mermaid-_r_lg_ .edgeLabel p{background-color:rgb(4, 8, 5);}#chatgpt-mermaid-_r_lg_ .edgeLabel rect{opacity:0.5;background-color:rgb(4, 8, 5);fill:rgb(4, 8, 5);}#chatgpt-mermaid-_r_lg_ .labelBkg{background-color:rgba(4, 8, 5, 0.5);}#chatgpt-mermaid-_r_lg_ .cluster rect{fill:rgba(234, 255, 236, 0.03);stroke:rgba(234, 255, 236, 0.082);stroke-width:1px;}#chatgpt-mermaid-_r_lg_ .cluster text{fill:rgb(234, 255, 236);}#chatgpt-mermaid-_r_lg_ .cluster span{color:rgb(234, 255, 236);}#chatgpt-mermaid-_r_lg_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:ui-monospace,SFMono-Regular,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace,-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgba(234, 255, 236, 0.03);border:1px solid rgba(234, 255, 236, 0.082);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_lg_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(234, 255, 236);}#chatgpt-mermaid-_r_lg_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_lg_ .icon-shape,#chatgpt-mermaid-_r_lg_ .image-shape{background-color:rgb(4, 8, 5);text-align:center;}#chatgpt-mermaid-_r_lg_ .icon-shape p,#chatgpt-mermaid-_r_lg_ .image-shape p{background-color:rgb(4, 8, 5);padding:2px;}#chatgpt-mermaid-_r_lg_ .icon-shape .label rect,#chatgpt-mermaid-_r_lg_ .image-shape .label rect{opacity:0.5;background-color:rgb(4, 8, 5);fill:rgb(4, 8, 5);}#chatgpt-mermaid-_r_lg_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_lg_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_lg_ .node .neo-node{stroke:rgb(126, 249, 204);}#chatgpt-mermaid-_r_lg_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_lg_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_lg_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_lg_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_lg_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_lg_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_lg_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_lg_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_lg_ [data-look="neo"].node .neo-line path{stroke:rgb(126, 249, 204);filter:none;}#chatgpt-mermaid-_r_lg_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_lg_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_lg_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_lg_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_lg_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_lg_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_lg_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_lg_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(126, 249, 204);}#chatgpt-mermaid-_r_lg_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(126, 249, 204);}#chatgpt-mermaid-_r_lg_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_lg_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_lg_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(4, 8, 5);stroke:rgb(126, 249, 204);stroke-width:1px;}#chatgpt-mermaid-_r_lg_ .node rect,#chatgpt-mermaid-_r_lg_ .node circle,#chatgpt-mermaid-_r_lg_ .node ellipse,#chatgpt-mermaid-_r_lg_ .node polygon,#chatgpt-mermaid-_r_lg_ .node path{fill:rgb(11, 61, 42);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_lg_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_lg_ .mermaid-decision .label-container{fill:rgb(4, 8, 5);stroke:rgb(126, 249, 204);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_lg_ .edgePaths .flowchart-link{stroke:rgba(234, 255, 236, 0.498);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_lg_ .marker{fill:rgba(234, 255, 236, 0.498);stroke:rgba(234, 255, 236, 0.498);}#chatgpt-mermaid-_r_lg_ :root{--mermaid-font-family:ui-monospace,SFMono-Regular,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace,-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}送信側：フレームを準備プリアンブルとSFDを先頭に配置PHYがビット列を電気信号に変換LANケーブルを伝送受信PHYが信号の変化を検出クロックを復元し、ビットを読み取るSFDを検出し、フレームを取り出すFCSなどを検査して上位へ渡す

この中で重要なのは、物理層のPHYが、受信信号からクロックとビット列を復元していることです。

また、図2.25の電圧波形は理解しやすいように単純化したものです。実際の10BASE-Tでは、168ページで説明されているマンチェスター符号化後の波形がLANケーブルを流れます。

### 確認してみましょう

Takakiさん、ここで一つ考えてみてください。

10Mbpsで通信している場合、1ビットは100ナノ秒でした。

では、送信側が `11111111` と8ビット連続で送ったとします。

単純に「1＝高電圧」として送る方式では、この800ナノ秒間、信号はずっと高い状態です。

質問：なぜ受信側は、その高い状態が8ビット分なのか、それとも7ビット分なのか、電圧の高さだけでは判断できないのでしょうか？

ここを自分の言葉で説明できれば、プリアンブル、クロック同期、マンチェスター符号化が必要になる理由の核心を理解できています。