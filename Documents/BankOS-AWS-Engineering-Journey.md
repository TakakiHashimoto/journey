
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

# 簡単に学習
AWSの簡易的な構造
![](Pasted%20image%2020261213134535.png)

- ### **AWS アカウントとは**
AWSリソースの所有、請求、権限管理、セキュリティ分離の境界
Account AでEC2を作成しても、Account BのユーザーがデフォルトでそのEC2を操作できるわけではない
**AWS Accountによって、リソースの所有関係とアクセス権限を分離できる。**
- ### AWS Organizations
複数のAccountを一つの組織として管理するAWS Organizations
![](Pasted%20image%2020261213134941.png)

### IAMとは何か
IAMは、AWSリソースへのアクセスを制御する仕組み
例えば、チームメンバーがEC2を削除しようとしたとします。
AWSは、そのリクエストに対して以下のことを判断する必要があります。
- 誰がリクエストを送信したのか。
- その人物はEC2を削除する権限を持っているのか。
- 組織としてその操作を許可しているのか。

### IAM Roleとは何なのか
Roleは、特定の人物やプログラムが一時的に利用できる権限を持ったIdentityです。
今回、あなたとチームメンバーは個別のユーザーとしてログインしますが、同じ`BankOSInfrastructureRole`を使用します。
![](Pasted%20image%2020261213135259.png)

### Region, AZ
Regionとは、AWSのInfrastructureが存在する地理的な地域。
東京とかシドニーとか

Availability Zone（AZ）とは、Region内に存在する、障害の影響を分離するよう設計されたデータセンター群。
東京の中によりもっと使えるDB群があるってこと
![](Pasted%20image%2020261213142728.png)

**HAの考えかた** : 
停電、冷却設備の故障、ネットワーク障害などが発生した場合でも、別のAZでシステムを稼働させるため

**Control Plane** : 
リソースを作成・変更・削除する仕組み
![](Pasted%20image%2020261213142942.png)


- ### VPCとは
自分たち専用の論理的なネットワークを定義できる仕組み
AWSにはサーバがたくさんあり、それら全部が一つのネットワークとして扱われたらIPアドレスの重複やセキュリティの問題が発生する。

### Subnetとは何か
VPCのIPアドレス範囲を小さなネットワークに分割したもの
Web Serverは外部からのHTTP Requestを受け取る必要があるが、Databaseは一般ユーザーから直接アクセスされる必要なし
=ネットワークを分離することには意味がある

### ENIとは何か
AWSが提供する仮想ネットワークインターフェース
物理サーバーにNICが存在するように、EC2などにもネットワークインターフェースが必要


![](Pasted%20image%2020261213152744.png)


### Security Groupとは何か
ENIなどに関連付ける仮想的なFirewall
Web ServerにはHTTPS通信を許可したいですが、不必要なポートへの通信は許可したくないときとか
そういうのを設定できる
応答にかんしても接続状態に基づいて許可される

### EC2とは何か
今回でいうと、BankOSを実行するためにはCPU, Memory, Storage, OSが必要
それを提供するサービスがEC2

![](Pasted%20image%2020261213153106.png)


EC2を構築する際に登場する用語

| Concept       | 何なのか                    |
| ------------- | ----------------------- |
| AMI           | OSなどを含む起動用イメージ          |
| Instance Type | CPU・Memoryなどの構成         |
| EBS           | 仮想的なBlock Storage       |
| ENI           | 仮想ネットワークインターフェース        |
| SSH           | リモートからOSを操作するための通信プロトコル |
| EC2           | これらを利用して起動する仮想マシン       |

### ECSとFargateとは何か
ECSはコンテナの運用を管理するサービス
ECS + Fargateでは、自分でLinux Serverを構築・管理する代わりに、Applicationを実行するためのContainer Imageと実行条件をAWSに渡す。

|コンポーネント|責任|
|---|---|
|Docker Image|アプリケーションと実行環境をパッケージ化|
|ECR|Imageを保存するRegistry|
|Task Definition|CPU、Memory、Image、Portなどの実行設定|
|Task|実際に動いているコンテナの実行単位|
|ECS Service|Taskを指定された数だけ維持する|
|Fargate|Taskを実行するコンピューティング環境|


## BankOSの通信を最初から最後まで追う

![](Pasted%20image%2020261213154124.png)

例えば、ユーザーがBankOSのDashboardを開くとします。
1. **DNS Resolution — Route 53**
    
    ブラウザ側のDNS ResolverがBankOSのドメイン名を解決し、接続先のIPアドレスを取得する。
    
2. **TCP / TLS Connection**
    
    ブラウザがALBに対してTCP接続とTLS Handshakeを行い、HTTPS通信を確立する。
    
3. **Internet Gateway / VPC**
    
    AWSのネットワーク基盤を経由して、Public Subnet内のALBへ通信が到達する。
    
4. **Application Load Balancer**
    
    正常なECS Taskを選択し、そのTaskのPrivate IPとPort 3000にHTTP Requestを転送する。
    
5. **Security Group / ENI**
    
    Taskへの通信が許可されているかを判断する。許可されていればTaskのネットワークインターフェースにデータが届く。
    
6. **Node.js / Next.js**
    
    Next.jsがHTTP Requestを受け取り、BankOSのApplication Logicを実行する。
    
7. **Supabase**
    
    必要に応じてSupabaseにHTTPS Requestを送信し、認証やデータ取得を行う。
    
8. **HTTP Response**
    
    Next.jsがResponseを生成し、ALBを経由してユーザーのブラウザに返す。
    



# 実行したこと
### Phase1 : Account
#### 1 . 目的
BankOSを2人で構築・運用するために、各メンバーが個別の認証情報を使用し、必要な権限で共通のAWS環境にアクセスできる仕組みを構築する。

アカウントやパスワードを共有せず、Identityとアクセス権限を一元管理する。

模索するうちに、Delegated Adminに関してはあったほうがベストプラクティスということで、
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
- ### 1 : VPC作成、しかし、エラー出た
```
1. There was an error creating your VPC You are not authorized to perform this operation. User: arn:aws:sts::054353984072:assumed-role/BankOSInfrastructureRole/049884a8-0091-70c3-1aa4-07c87025ea56 is not authorized to perform: ec2:CreateVpc on resource: arn:aws:ec2:us-east-1:054353984072:vpc/* with an explicit deny in a service control policy: arn:aws:organizations::343665659147:policy/o-y31vo5wqep/service_control_policy/p-ycc2mgcz. Go to [https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/authorization-details/488uqidqq3vhbbtr3kjb6ytvt](https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/authorization-details/488uqidqq3vhbbtr3kjb6ytvt "https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/authorization-details/488uqidqq3vhbbtr3kjb6ytvt") for complete details, or call the GetRequestAuthorizationDetails API with the following authorization id: 488uqidqq3vhbbtr3kjb6ytvt. Encoded authorization failure message:
    
2. WmUdV6yStKJTNHvHUiBLx8NDi1qPsi3yMqivLUGcGGDhxSWv8yZNrquCpGRLUoy_TLAauhAdlVz7kc9bVl6MoaVHPUewt9coTAjlpkMZ51ueVuNmrPhpvdUomAXq3cHIrbKzKbYOLZNrccEVjHfeES_ohPh0cqjGU5JWJRe4pVmuEjVhvqmwrzQ5uOJR9l6_Re2pujTWqY7P7mnr-54DfhlJZBHa0Hk_wKTAPjEQykoIH3rr1t0Iis-3ZD5ApuT9i4HgqpQAJqunB2Xc7AdKQrzozwMS4ZP5ZDMm-_NtZEQNvW1vr7TElbsfRywEarirDnLrAdqHt_b9OT8Ep54lt4ZaTEtN0Zbyivo_IZwOSef8oc2051341PovlPuZ421JXHAg3WvO1-06NECQOedWnz1MF7N_gWhyTA7gk2x33yhA-L1AOLMIr2NWKT9wZlsRt8MMJS8atbM1Sv80MxuvuqJE-2mSpG_bkUuSAmzvL_0CzD54vqrT2C_YbwYDGgDgHtjJc-PxpV4db78IG7BkiU9dNoAAQz6GH0gjuX3aj7JQW2f4oRLBhWxOpcvDnhQ9JZn0nEcYTzyCz2Gwf3J_0G0HgQcqZ7FLALhE1Wv-Ev17HDNhHLZZLCzrzMz4BOtMMLrArxdInFssxBid5aPY3lP9oR2sa1gNAxafU8daF_-Pi7lraU99qZoYw_2qptlQwzSyeKZuvLSiJ-dCnnNEd2tBba6zKGyA-0AvALN32J9CCMEU4tWIu1PaEG_MjIt2S2eGZg6qhNFYWP61LIoIsEsxblW6OGZBH2j1GoxNyjYrIwodXVeUUua964xd6rX7qQmQCulGDTN25rBEM6U_RiHk4oBnwAEWAybQ1shLl4YfN33zyjnnMwP-1UuSh8j4tTrUHmF59-HMRiqlqCJDIEhH1Ro9bSN_UVQhhC-sc2YKhRYz-qgSiOizGZ51YGfWw272BNrNgJzul0Y64PW5oAlZQh6kXxRFbxoTR78lMB6Za7Fn9k7u55K1Szzx9O4hqsPA0pnHKYJGyjIt_N91_KlrhiJwk7AlGX3GqUikhzaD-Rvi4rcpZFuNL706PN64OZ3_n0bShvpqQ0VE1UOrPmT9o2EC8_IBsE6mhGGfkEhnPJmc8Hsy6LToyDTfytGxrr3MKilsEU7kdcl2WpCe2c7sllknGCdB-8dHye1f-IL50BCj2vDRM1K7qth8Q_nftufpVNuWUs-jBzkF6ZLSplOI4lZKLGyVw8RIxzvEFyNDYZPx1CUJ8ZBUjfSWzjysXRC3LiYAnTdd1h5410hOkNCAlj_I0Ji9IggdDXyno3JIMBi3DBgr-yDykNiJ7r2Eyl5gVcgCnSr2Fm_6qjbv-XkmGQNCMAbcP4ldlB3fM7P5A4djpzSbyXpAWJKQ-hJnU_ooB-YooBoI5tcoZKWJbXc23cPKJ4JkQQObnAvRlQVx60n50KB2aDPepyupiILEENG2CsMNG9sCBxBsx_JvY_ZIMDMszxbpOB_U9XbyTM9Po_WGew0b331cnmdnZKBcJamkLCvRcKpm7fdhiw4xYW6DvvqZuvHlAbHPM238K9Vuga0aKqQqD-oopYquQF8X075bNSVGBgqBQDUy6ubK9t72MhebvKlt1h5BwtdG123k7WzXJ7GDdrpDgCmuLmi0n2qz6r5ra
    
3. N-1ROKeTQsK_zoY9E45JX-Tyr3DO7pHwwf69vPuq4YvVcF_5955UVQ9MO8E9jhQSdhFou_NhuRH1cTGtJ_rUTGFVKA63I4RLdrg1sfs_RIgzRH6LqLoB9V-DP0tMJDF6QsQb8MDT5nhm49HM1sj1Xo0oR3dZJ1vrzd9sFQLfjm6NBVwgSdG741ncFiNZTh3g1RBrKOaSQuChzDoYXYx9qckgpHH_-Qcn4Hj7V851YeKQQMZzlzOaBHD3A_xFRdjVAmdnthEwztmFOTh2neWwzTqwgV0zLG8tJpJU3X3kaxNxfqF5En5-RElGsEuJhIXhH1hmI5y6lQ869XZkuzo1a6jn0ut81to2A89E5Ub27xnX-CNZIO22kdufnMiS-fcH7TdUFAF_h_zDIuDkBbjj0S0AEsHzqmOrglcjKHlMhBo-z4gxvsTlRJ3SJawMOSHi6vgal1BKA1sBVtY8s-9fbQhe5-uv332Pg4mUyrb6z4mKd1Fm_98K1O_keXeGwOEiLiP4FDqvOCXJBcN3Wqpu6HQoPa8jR0iqJA3ORFru4LWhRnrdYabloobVL5TM87xF_NFKnatU0MFaC-n26EPsXOBRKJ-fEuaLK8AieEc1Av0SSANeao6ew93K1JFzFmSTAvlDZ2WXg_fQF9Yb3lx-Q9rzZCXLRQlYf51ovs9Ra7fNxnoWMaJs1DX_wfPcGb-9B8ol_zdLp-_l7dfmOSYDXI
```

これは、SCPによって特定のリージョン以外からの作成をdenyする設定になっていたので作成できなかった
=>tokyoを追加してtokyoリージョンから作成したら行けた

#### **設定**
- IPv4 CIDR
   10.0.0.0/16
- subnet
   10.0.1.0/24

- ### 2 : Subnet
VPCのダッシュボードから、作成
=> 10.0.1.0/24に設定

そもそもsubnetとは、、、
```
VPC内を更に細かく作成し、そこにEVRやEC2を作成したりする。
VPC内のIPアドレス範囲を分割して作る小さなネットワーク区画
```

- ### 3 : Internet Gatewayを設定
VPCのダッシュボードから、作成。

そもそもInternet Gatewayとは...
```
VPCとインターネットをつなぐため。

```

- ### 4 : routing tableを設定
VPCのダッシュボードないから作成できる
![](Pasted%20image%2020261212213210.png)

- ### 5 : security groupの設定
入退出するトラフィックの制限

- ### 6 : 
- 

## Phase4 : docker

