## VPN serverを自分で構築してみたい
- クラウド：AWS EC2（Ubuntu 24.04 LTS）
- VPNクライアント：手元のUbuntu PC
- VPNプロトコル：WireGuard
- 目的：PCからインターネットへのIPv4通信をVPNサーバー経由にする

### **実装チェックリスト**
Phase 1 — AWSアカウントの分離
Phase 2 — 請求・セキュリティ設定
Phase 3 — VPCとネットワークの準備
Phase 4 — EC2の作成
Phase 5 — WireGuardの構築
Phase 6 — Routing・NAT・Firewallの設定
Phase 7 — VPNクライアントの接続
Phase 8 — Pi-holeの構築
Phase 9 — DNSクライアントの設定
Phase 10 — 動作確認・パケット解析
Phase 11 — 運用・料金管理


