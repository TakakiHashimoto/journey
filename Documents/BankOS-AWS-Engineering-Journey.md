
## 1. Project Overview

BankOSは、銀行取引の同期・分類、支出管理、予算管理、Subscription Detectionを行う個人開発のWeb Applicationです。

これまでNext.js、TypeScript、PostgreSQL、Supabase、Plaid Sandboxを利用し、Vercel上で開発・公開してきました。認証・認可、Race Conditionへの対策、Lease / Fencing、Atomic Synchronization、Financial Correctnessなど、ApplicationとDatabaseの設計・実装・検証を行ってきました。これらはAIによる実装支援・検証も活用しながら進めてきたものです。

次の段階として、3人のチームでApplication HostingをAWSへ移行し、構築からデプロイ、監視、障害対応までを実践的に学ぶ計画です。非営利の学習プロジェクトで、現時点ではPlaid Sandboxを利用します。

## 2. Motivation

VercelはApplicationのBuild、Hosting、Deploymentなど、多くのInfrastructureの責任を抽象化しています。

この移行では、単にHosting先を変えるのではなく、これまでサービス側に任せていた実行環境、ネットワーク、Secrets管理、Deployment、Monitoringを理解し、ApplicationとInfrastructureの境界を自分たちで扱えるようになることを目指します。

## 3. Architecture — Before & Target

### Before: Vercel

```mermaid
flowchart LR
    B[Browser] --> V[Vercel / Next.js]
    B -. Where used .-> S[Supabase]
    V --> S[Supabase: Auth / PostgREST / PostgreSQL]
    V --> P[Plaid Sandbox]
    P -. Webhook .-> V
```

### Target: AWS Phase 1

```mermaid
flowchart LR
    B[Browser] --> A[AWS / Next.js Hosting]
    B -. Where used .-> S[Supabase]
    A --> S[Supabase: Auth / PostgREST / PostgreSQL]
    A --> P[Plaid Sandbox]
    P -. Webhook .-> A
```

Phase 1ではApplication Hostingのみを移行し、Database・Authentication・既存のData APIはSupabaseに残します。変更範囲を限定することで、Hostingの責任と移行時の問題に集中する狙いがあります。図は論理構成であり、AWSの具体的なサービス構成は今後決定します。

## 4. My Role & Team Collaboration

私はApplication / Backend / Database側を担当し、Infrastructure担当の2人とAWS構築・運用に取り組む予定です。

- My responsibility: Application Runtimeの要件整理、Backend、Database、Application Security、外部サービス連携、Application側の検証。
- Team responsibility: AWS Architectureの検討、Infrastructure構築、Deployment、Monitoring、運用。

実際に実装した内容は各Phaseの記録で明示し、自分の実装、共同作業、他メンバーの実装、AIの支援を区別します。

## 5. Migration Roadmap

| Phase | Topic | Status |
|---|---|---|
| AWS.1 | Existing Hosting & Runtime Analysis | Planned |
| AWS.2 | AWS Architecture & Service Selection | Planned |
| AWS.3 | Application Runtime / Packaging | Planned |
| AWS.4 | Infrastructure Provisioning | Planned |
| AWS.5 | Deployment / CI/CD | Planned |
| AWS.6 | Migration / Cutover | Planned |
| Operations | Monitoring, incidents, improvement | Planned |

## 6. Engineering Decisions

サービスの選択だけでなく、なぜ選んだか、何を優先したかを記録する。

| Decision | Why | Trade-off | Status |
|---|---|---|---|
| Hostingのみ先に移行 | 変更範囲を限定し、Infrastructureの学習に集中 | Supabaseとの外部通信・依存は残る | Decided (scope) |
| AWSサービス選定 | 比較・検証後に追記 | 未評価 | Pending |
| Deployment方式 | 比較・検証後に追記 | 未評価 | Pending |

## 7. Engineering Log

### 2026-12-08 — Project Kickoff Preparation

- Financial CorrectnessのリリースとSubscriptionページの本番動作確認を経て、AWS Hosting Migrationの準備に移る。
- Phase 1の対象をApplication Hostingに限定し、既存のSupabase構成を維持する方針。
- 3人で作業するための共通ガイドと、公開用の技術記録を用意。
- AWSリソースの構築・サービス選定はまだ行っていない。

### 次の記録から使うテンプレート

以下は必要な項目だけ使用する。1タスクごとに長文を書く必要はない。小さな作業は週単位やPhase単位でまとめてもよい。

```markdown
### YYYY-MM-DD — <Task / Phase>

**Goal / Problem**
何を実現したいか。何が課題だったか。

**Design & Why**
どの選択肢を検討し、なぜこの方法を選んだか。

**Implementation / How it works**
実際に何を変更したか。コンポーネント間の通信や内部動作。
必要に応じて構成図、コード、コマンド、設定例を記載。

**My contribution / Team contribution**
自分が行った作業、チームメンバーの作業、共同作業、AI支援。

**Verification / Result**
実際に何を確認したか。成功・失敗の結果と根拠。

**Problem & Resolution**（問題があった場合のみ）
症状 → 仮説 → 調査 → 原因 → 対応 → 確認。

**Learning / Trade-off**
新しく理解した仕組みや、採用しなかった設計、その理由。

**Next**
次の作業や残った制限。
```

## 8. Final Results（移行後に記入）

| Item | Result |
|---|---|
| Final AWS Architecture | 未確定 |
| Deployment process | 未実施 |
| Application Smoke Test | 未実施 |
| Monitoring / Alerting | 未実施 |
| Recovery / Rollback | 未検証 |
| Actual monthly cost | 未測定 |
| Operations period | 開始前 |

実際に取得したデータだけを記載する。推定費用と請求実績、設計目標と測定値を区別する。

## 9. What I Learned（Phaseごとに追記）

技術の一覧だけでなく、具体的に何ができるようになったかを残す。

- Application Runtime：未記入
- Networking：未記入
- Deployment / CI/CD：未記入
- Observability：未記入
- Incident Response：未記入
- Engineering Judgment / Team Collaboration：未記入

## 10. Publication Checklist（公開前の自分用）

- [ ] 実施済み・計画中を明確に区別した
- [ ] 自分の貢献、共同作業、他者の貢献、AI支援を正確に記載した
- [ ] チームの同意が必要な情報を確認した
- [ ] Secrets・Tokens・DB Password・個人情報・実取引データを除いた
- [ ] スクリーンショット、ログ、設定例、URLも確認した
- [ ] 成功結果だけでなく、実際の課題や設計の判断も記録した

> 公開版では、未記入のテンプレートや内部向けの確認事項を必要に応じて取り除く。
