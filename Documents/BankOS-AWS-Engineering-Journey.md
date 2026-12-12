
## 1. Project Overview

BankOSは、銀行取引の同期・分類、支出管理、予算管理、Subscription Detectionを行う個人開発のWeb Applicationです。

これまでNext.js、TypeScript、PostgreSQL、Supabase、Plaid Sandboxを利用し、Vercel上で開発・公開してきました。認証・認可、Race Conditionへの対策、Lease / Fencing、Atomic Synchronization、Financial Correctnessなど、ApplicationとDatabaseの設計・実装・検証を行ってきました。これらはAIによる実装支援・検証も活用しながら進めてきたものです。

次の段階として、Application HostingをAWSへ移行し、構築からデプロイ、監視、障害対応までを実践的に学ぶ計画です。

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
#### 1 . 目的
BankOSを2人で構築・運用するために、各メンバーが個別の認証情報を使用し、必要な権限で共通のAWS環境にアクセスできる仕組みを構築する。

アカウントやパスワードを共有せず、Identityとアクセス権限を一元管理する。

模索するうちに、Delegated Adminに関しては会ったほうがベストプラクティスということで、
作成し、結果3つアカウントができた。

#### 2. AWS Organizations

AWS Accountを用途別に分離し、Organizationsで一元管理する構成にした。

|Account|責任|
|---|---|
|YuTaShi Management Account|組織全体・アカウント・請求管理|
|YuTaShi Identity Delegated Admin|Identity・アクセス権限の管理|
|New Project|BankOSのインフラ構築・運用|

#### 3. IAM Userの作成
Identity Delegated Admin Account内に、管理用のIAM User `takaki`を作成した。
- Console Accessを有効化
    
- AdministratorAccess Policyを付与
    
- IAM User専用のログインURLから認証
    

Root Userを日常的に使用せず、管理用IdentityからAWSの設定を行うために作成した。

#### 4. IAM Identity Center

IAM Identity Centerを使用して、チームメンバーのIdentityを一元管理する。

- Region：`us-east-1`
    
- メンバーごとのIdentity Center Userを作成
    
- `BankOS` Groupを作成
    
- チームメンバーをGroupに追加
    

IAM Userは個別のAWS Account内で管理されるIdentityであるのに対し、Identity Center Userは複数のAWS Accountへのアクセスを一元管理できるIdentityである。

Groupを作成することで、メンバーごとに個別の権限を設定する必要がなくなる。

#### 5. IAM Roleの作成

BankOSのインフラ構築用Account内に、以下のIAM Roleを作成した。

Role name：`BankOSInfrastructureRole`

IAM Roleは固定のユーザーではなく、許可されたIdentityが一時的に引き受けることのできる権限の集合である。
IAM Roleには主に2種類のPolicyを設定する。

#### **Trust Policy**
誰がRoleを引き受けることができるかを定義する。

今回の設定では、Account Access Managerを信頼するようにした。

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "account-access.amazonaws.com"
      },
      "Action": [
        "sts:AssumeRole",
        "sts:SetContext"
      ],
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "MANAGEMENT_ACCOUNT_ID",
          "aws:SourceArn": "ACCOUNT_ACCESS_APPLICATION_ARN"
        }
      }
    }
  ]
}
```

SourceAccountとSourceArnを指定することで、自分たちのAccount Access Managerからの要求に限定する。

#### **Permissions Policy**

Roleを引き受けたIdentityが、AWS上で何を操作できるかを定義する。

今回の初期設定：
AdministratorAccessを一旦付与。
今後もっと狭めて改定するかも

#### 6. AWS Account Access Manager

Account Access Managerを使用して、以下の3つを紐づけた。

- Group：BankOS
    
- AWS Account：New Project
    
- IAM Role：BankOSInfrastructureRole
    

これにより、BankOS Groupに所属するメンバーが、対象Account内のIAM Roleを利用できるようになった。

#### 7. Authentication / Authorization Flow

1. メンバーがAccount Access Portalを開く。
    
2. IAM Identity Centerによってユーザーが認証される。
    
3. Account Access ManagerがGroupへの所属とRoleの割り当てを確認する。
    
4. AWS STSがTrust Policyに基づいてRoleの引き受けを許可する。
    
5. AWS STSが一時的な認証情報を発行する。
    
6. メンバーがIAM RoleのPermissions Policyに基づいてAWSリソースを操作する。
    

長期的なAccess Keyをメンバー間で共有する必要はない。

#### 8. 学習したConcepts

|Concept|責任|
|---|---|
|AWS Organizations|複数のAWS Accountの一元管理|
|IAM User|Account内の永続的なIdentity|
|IAM Identity Center|チームメンバーのIdentityの一元管理|
|Group|ユーザーのグループ化|
|IAM Role|一時的に引き受ける権限|
|Trust Policy|誰がRoleを引き受けられるか|
|Permissions Policy|何を操作できるか|
|AWS STS|一時的な認証情報の発行|
|Account Access Manager|User・Group・Account・Roleの紐づけ|
|Least Privilege|必要最小限の権限を付与する設計原則|

## 9. Result

Account Access Portal上で、BankOSInfrastructureRoleが表示されることを確認した。

次にRoleを使用したConsoleへのログイン、各メンバーのアクセス権限、MFAの設定を確認する。

### Phase2: MFA, Budget
自分のアカウントとIAM ユーザに対してMFAを登録
Budgetを設定
=> とりあえず10ドルを設定
### Phase3



