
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

# 実行したこと
### Phase1 : Account
1: AWS accountを作成 
=> IAM userを作成し、admin権限を付与
2: そのIAM userでIdentity Centerにてチームメイトをinvite.
=> Idnetity center : 複数のAWSアカウントや業務アプリケーションへのログイン（シングルサインオン）とアクセス権限を一元管理できるAWSのサービス

