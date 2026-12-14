
宛先は同じIPで一つのサーバだが、複数のウェブサイトをホストできる仕組み

www.example.com,  forum.example.com, store.example.com
=>これら3つのドメインは一つのIP : 192.0.2.10:80を指しているとする

では、どうやってweb serverはどのサイトを返すべきとわかるのか
### **HTTPのHost ヘッダー**

内部では次の処理が行われます。
1. **DNS名前解決**
    `forum.example.com` → `192.0.2.10`
2. **TCP接続の確立**
    ブラウザが `192.0.2.10:80` に接続する。
3. **HTTPリクエストの送信**
    `http GET / HTTP/1.1 Host: forum.example.com`
4. **WebサーバーがHostヘッダーを確認**
    設定されているVirtual Hostの中から、一致するものを選択する。
5. **HTTPレスポンスを返す**
    `http HTTP/1.1 200 OK Content-Type: text/html`
    掲示板のHTMLなどを返す。


下記gobusterのコマンドの意味
`gobuster vhost -u 10.145.142.17 --domain offensivetools.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain --exclude-length 250-320`

-u : http requestの接続先
--domain : 基準となるドメイン
--append-domain : 単語にドメインをくっつける
--exclude-length 250-320 : レスポンス本文が250〜320バイトの結果を除外する|


