### **コンセプト**
- `Job Queue`
- `Worker`
- `Retry
- `Exponential Backoff
- `Dead Letter`
- `Idempotency`
- `Crash Recover`

## **1. 何を実現するのか**

例えば、ユーザーが同期ボタンを押した直後にServer Processが停止したとしても、同期の依頼自体は失われず、別のWorkerが後から処理を再開できるようにする。

| 仕組み                | 責任                 |     |
| ------------------ | ------------------ | --- |
| Lease              | 同期の実行権を管理する        |     |
| Fencing            | 古いWorkerによる書き込みを防ぐ |     |
| Atomic Transaction | 部分的な書き込みを防ぐ        |     |
| Cursor             | 同期済みの位置を管理する       |     |
| **Job Queue**      | 実行すべき仕事を管理する       |     |
| **Retry Policy**   | 失敗した仕事の再実行を管理する    |     |

### **DESIGN — 目指すアーキテクチャ**

![](Pasted%20image%2020261128091956.png)


これら7つのConceptは独立したものではなく、**Serverが停止しても仕事が失われず、失敗しても安全に再実行できるBackend Systemを構築するための仕組み**です。

以前のExplain It Backプロジェクトでは、Notification Worker、Atomic Claim、Lease、Retry、Idempotency、Crash Recoveryを実際に実装しました。BankOSでもLease、Fencing、Atomic Commit、Cursorによる安全な再実行を実装しています。

ただし、BankOSにおけるDurable Job QueueとAutomatic Retry Systemはまだ未実装です。以下では、これまで学んだ仕組みを組み合わせ、PostgreSQLとTypeScriptでBankOSに実装するとしたらどうなるかを具体的に説明します。コードは学習用の設計例であり、現在のBankOSから抜粋した実装コードではありません。

## **2. DESIGN — 目指すアーキテクチャ**

### **現在のBankOS（同期実行方式）**

```
Client
  ↓
HTTP Request
  ↓
API Route
  ↓
Acquire Lease
  ↓
Plaid API
  ↓
Database Commit
  ↓
Release Lease
  ↓
HTTP Response
```

ユーザーからのHTTP Requestを処理している間に、同期処理自体も実行する。

この方式では、途中でServer Processが停止すると、同期依頼そのものを永続的に管理する仕組みがないため、自動的に再実行される保証がない。

### **目指すBankOS（非同期Job実行方式）**

```
Client
  ↓
HTTP Request
  ↓
API Route
  ↓
INSERT Job into PostgreSQL
  ↓
202 Accepted
```

ここでHTTP Requestは終了する。

その後、別のWorker ProcessがDatabaseを監視し、実行すべきJobを取得する。

```
Worker
  ↓
Claim Job
  ↓
Acquire Item Lease
  ↓
Plaid API
  ↓
Atomic Database Commit
  ↓
Mark Job as Succeeded
```

API ServerとWorkerを分離することで、ユーザーからの依頼を受け付ける処理と、実際に仕事を実行する処理が独立する。

**API Serverが停止しても、Commit済みのJobはDatabaseに残る。** Workerが停止した場合も、後述するLeaseとCrash Recoveryによって別のWorkerが仕事を引き継げる。

ただし、JobのINSERTがCommitされる前にServerが停止した場合、依頼が永続化されない可能性がある。そのためClient側のRetryとIdempotencyも必要になる。

## **3. Job Queue**

### **WHAT — 何を実現するのか**

実行すべき仕事を、Server Processのメモリではなく永続的なStorageに保存する仕組み。

Jobとは、実行する仕事をデータとして表現したもの。

```
{
  "id": "job-001",
  "type": "SYNC_PLAID_ITEM",
  "plaid_item_id": "item-123",
  "status": "queued",
  "attempts": 0,
  "max_attempts": 5
}
```

このデータ自体が同期処理を実行するわけではない。Workerがこのデータを読み取り、対応する関数を実行する。

### **WHY — なぜ必要なのか**

例えば、JavaScriptのArrayを使ってJob Queueを実装することもできる。

```
const jobs = [];

jobs.push({
  type: "SYNC_PLAID_ITEM",
  itemId: "item-123",
});
```

しかし、このArrayはServer Processのメモリ上に存在する。

Server Processが終了すれば、Arrayの内容も失われる。

**In-memory Queue**

Process Memory

Job A

Job B

Job C

Process Crash

Job消失

**Durable Queue**

PostgreSQL

Job A

Job B

Job C

Process Crash

Jobは残る

PostgreSQLにJobを保存し、TransactionをCommitすることで、通常のApplication Processの停止によってJobが失われないようにする。

このような永続性を持つQueueを **Durable Job Queue** と呼ぶ。

### **HOW — 具体的にどう実装するのか**

PostgreSQLにJob管理用のTableを作成する。

```
CREATE TABLE public.sync_jobs (
    id uuid PRIMARY KEY DEFAULT gen_random_uuid(),

    user_id uuid NOT NULL,
    plaid_item_id uuid NOT NULL,

    idempotency_key text NOT NULL,

    status text NOT NULL DEFAULT 'queued'
        CHECK (
            status IN (
                'queued',
                'running',
                'retry_wait',
                'succeeded',
                'blocked',
                'dead'
            )
        ),

    attempts integer NOT NULL DEFAULT 0,
    max_attempts integer NOT NULL DEFAULT 5,

    available_at timestamptz NOT NULL DEFAULT now(),

    claim_token uuid,
    lease_expires_at timestamptz,

    last_error text,
    created_at timestamptz NOT NULL DEFAULT now(),
    completed_at timestamptz,

    UNIQUE (user_id, idempotency_key),

    CHECK (attempts >= 0),
    CHECK (max_attempts > 0),

    CHECK (
        (
            status = 'running'
            AND claim_token IS NOT NULL
            AND lease_expires_at IS NOT NULL
        )
        OR
        (
            status <> 'running'
            AND claim_token IS NULL
            AND lease_expires_at IS NULL
        )
    )
);
```

各Columnの役割は以下のとおり。

|Column|責任|
|---|---|
|`id`|Jobの識別|
|`plaid_item_id`|何を同期するか|
|`status`|Jobの現在の状態|
|`attempts`|何回実行権を取得したか|
|`max_attempts`|最大試行回数|
|`available_at`|次に実行可能になる時刻|
|`claim_token`|現在のWorkerの実行権を識別|
|`lease_expires_at`|実行権の有効期限|
|`idempotency_key`|同一依頼の重複登録防止|
|`last_error`|最後に発生したエラー|

実際にはForeign Key、ユーザーとPlaid Itemの所有関係、RLS、GRANTなども設計する必要がある。Job QueueにはPlaid Access Tokenそのものを保存せず、Item IDだけを保存する。

Job Queueの読み書きは信頼されたBackendに制限する。

### **Index**

Workerは実行可能なJobを繰り返し検索するため、Indexを作成する。

```
CREATE INDEX sync_jobs_available_idx
ON public.sync_jobs (available_at, created_at)
WHERE status IN ('queued', 'retry_wait');

CREATE INDEX sync_jobs_expired_lease_idx
ON public.sync_jobs (lease_expires_at)
WHERE status = 'running';
```

これはPartial Indexと呼ばれる。

完了済みのJobまでIndexに含める必要はないため、Workerが検索する対象を限定する。

### **Enqueue — Jobを登録する**

ユーザーが同期ボタンを押した際に、API RouteからJobを登録する。

```
async function enqueueSyncJob(
  userId: string,
  itemId: string,
  idempotencyKey: string,
) {
  const result = await db.query(
    `
    INSERT INTO public.sync_jobs (
        user_id,
        plaid_item_id,
        idempotency_key
    )
    VALUES ($1, $2, $3)
    ON CONFLICT (user_id, idempotency_key)
    DO NOTHING
    RETURNING id, status
    `,
    [userId, itemId, idempotencyKey],
  );

  return result.rows[0] ?? null;
}
```

API Routeでは、認証とItemの所有権検証を行ってからJobを作成する。

```
const job = await enqueueSyncJob(
  user.id,
  itemId,
  idempotencyKey,
);

return Response.json(
  {
    status: "accepted",
    jobId: job.id,
  },
  { status: 202 },
);
```

上記のRouteは新規Jobが登録された場合の簡略例。同一Idempotency Keyが既に存在する場合は、既存Jobを取得して返す必要がある。詳細はIdempotencyの章で説明する。

`202 Accepted`は、処理の依頼を受け付けたことを意味し、同期処理が成功したことを意味しない。

## **4. Worker**

### **WHAT — 何を実現するのか**

Job Queueから実行可能な仕事を取得し、実際に処理を実行するProcess。

Job Queueは仕事を保存するだけであり、Workerが存在しなければ仕事は実行されない。

**Job Queue**

WHAT — 何を実行する必要があるか

**Worker**

EXECUTION — 実際に処理を実行する

### **WHY — なぜ必要なのか**

API Serverと重い処理を分離するため。

また、Jobが増えた場合にはWorkerの数を増やすことによって、並行して処理できるようになる。

しかし、複数のWorkerが存在すると、Race Conditionが発生する。

### **問題：同じJobを複数のWorkerが取得する**

次のような実装では安全ではない。

```
const job = await getAvailableJob();

await updateJobStatus(job.id, "running");

await executeJob(job);
```

`getAvailableJob()`と`updateJobStatus()`が別々の操作なので、その間に別のWorkerが同じJobを取得できる。

これは以前BankOSで学んだRace Conditionと同じ構造。

### **HOW — Atomic Claim**

Jobの取得と実行権の獲得をAtomicに実行する。

PostgreSQLでは、`FOR UPDATE SKIP LOCKED`を利用する方法がある。

```
WITH candidate AS (
    SELECT id
    FROM public.sync_jobs
    WHERE attempts < max_attempts
      AND (
          (
              status IN ('queued', 'retry_wait')
              AND available_at <= clock_timestamp()
          )
          OR
          (
              status = 'running'
              AND lease_expires_at <= clock_timestamp()
          )
      )
    ORDER BY available_at, created_at, id
    FOR UPDATE SKIP LOCKED
    LIMIT 1
)
UPDATE public.sync_jobs AS j
SET
    status = 'running',
    attempts = j.attempts + 1,
    claim_token = gen_random_uuid(),
    lease_expires_at =
        clock_timestamp() + interval '2 minutes'
FROM candidate
WHERE j.id = candidate.id
RETURNING j.*;
```

### **内部で何が起きているのか**

Worker Aが先にJob 001をロックした場合

**Worker A**

SELECT FOR UPDATE

Job 001

Row Lock取得成功

**Worker B**

SKIP LOCKED

~~Job 001~~

ロック済みRowを飛ばす

Job 001

Token A / running

Job 002

Token B / running

`FOR UPDATE`によって、取得対象のRowに対してRow-level Lockが獲得される。

Worker Bが同じRowを取得しようとしても、Worker Aがロックしているため取得できない。

通常ならWorker BはLockの解放を待つが、`SKIP LOCKED`を指定することで、そのRowを飛ばして別のJobを探せる。

その後、UPDATEによってJobの状態を`running`に変更し、Claim TokenとLease Expiryを設定する。

### **なぜDB Lockを保持したまま仕事を実行しないのか**

以下のような構造は避ける。

```
BEGIN
  ↓
SELECT FOR UPDATE
  ↓
Plaid API Request
  ↓
数十秒待機
  ↓
UPDATE
  ↓
COMMIT
```

外部APIを待っている間もDatabase TransactionとLockが残ってしまうからである。

代わりに、JobをClaimする短いTransactionだけを実行してCommitする。

```
BEGIN
  ↓
Atomic Claim
  ↓
COMMIT
  ↓
Database Lock解放
  ↓
Plaid API Request
  ↓
仕事を実行
```

Transactionの終了後は、Jobに保存されたLeaseとClaim Tokenによって論理的な実行権を管理する。

Database LockとLeaseは別の仕組みである。

|Database Row Lock|Lease|
|---|---|
|PostgreSQLが管理する|ApplicationがDB上のデータとして管理する|
|Transaction終了時に解放|設定された期限まで有効|
|Atomic Claimなどに使用|長時間の外部処理に使用|
|DB内の競合を制御|複数Workerの実行権を制御|

## **5. Job State Machine**

Jobの状態を明確に定義することで、どの状態からどの状態へ移動できるかを管理する。

RUNNING中にWorkerが停止した場合は、Lease期限切れ後に新しいTokenで再Claimする。最大試行回数に達していればDEADへ移す。

|Status|意味|
|---|---|
|`queued`|実行待ち|
|`running`|Workerが実行権を取得済み|
|`succeeded`|仕事が正常に完了|
|`retry_wait`|一時的な失敗。再実行時刻まで待機|
|`blocked`|ユーザー操作や外部条件の解決が必要|
|`dead`|自動再実行を終了。調査が必要|

例えばBankOSの`ITEM_LOGIN_REQUIRED`は、銀行への再認証が必要な状態である。

同じ処理を何度Retryしても問題は解決しないため、`blocked`として管理し、再認証の完了後に明示的に再実行する設計が適している。

## **6. Retry Logic**

### **WHAT — 何を実現するのか**

処理が失敗した際に、条件に応じて安全に再実行する仕組み。

### **WHY — なぜ必要なのか**

分散システムでは、Applicationの実装が正しくても処理が失敗することがある。

例えば以下のような一時的な障害が存在する。

- Network Connection Failure
    
- External API Timeout
    
- Database Connection Failure
    
- Rate Limit
    
- Temporary Server Error
    

このような障害は時間が経過することで解消する可能性がある。

すべての失敗を永久的な失敗として扱うと、正常に完了できるはずの処理まで失われてしまう。

一方、すべての失敗を無条件にRetryすることも危険である。

### **Retryable ErrorとNon-retryable Error**

まず、エラーの性質を分類する必要がある。

|Error|対応方針|
|---|---|
|Network Timeout|安全に再実行できる処理ならRetry|
|Connection Reset|同上|
|HTTP 429|待機してRetry|
|HTTP 502 / 503 / 504|一時的な障害ならRetry|
|HTTP 400・不正な入力|原則Retryしない|
|ITEM_LOGIN_REQUIRED|Blocked|
|Revoked Item|原則Retryしない|
|Invalid Credentials|設定や認証の修復が必要|
|Lease Lost|現Workerの処理を停止|
|Unknown Commit Outcome|実際の状態を確認してから判断|

HTTP Status CodeだけでRetryの可否を判断してはいけない。

例えばHTTP Timeoutが発生しても、相手側では既に処理が成功している可能性がある。その操作が安全に再実行できるかも確認する必要がある。

### **基本的なRetry Logic**

```
async function executeWithRetry<T>(
  operation: () => Promise<T>,
  maxAttempts = 3,
): Promise<T> {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await operation();
    } catch (error) {
      const isLastAttempt = attempt === maxAttempts;

      if (isLastAttempt || !isRetryable(error)) {
        throw error;
      }
    }
  }

  throw new Error("Unreachable");
}
```

この例では`isRetryable()`は操作の性質も考慮して実装する分類関数とする。

しかし、このコードにはまだ問題がある。

Worker Processが停止すると、現在のAttempt数も失われる。また、失敗直後に再試行するため、外部サービスに負荷をかけ続ける可能性がある。

そのため、Production SystemではAttempt数とRetry予定時刻をJob Queueに保存する。

## **7. Exponential Backoff**

### **WHAT — 何を実現するのか**

処理が失敗するたびに、次回のRetryまでの待機時間を指数関数的に増加させる仕組み。

### **WHY — なぜ必要なのか**

例えばPlaid APIが障害によって利用できなくなった場合を考える。

1,000個のWorkerが失敗直後に一斉にRetryすると、障害中のPlaid APIにさらに負荷を与えてしまう。

外部サービスが復旧しようとしているにもかかわらず、Retryによって復旧を妨害する可能性がある。

このような負荷の増幅をRetry Stormと呼ぶ。

### **HOW — 計算方法**

基本的な計算式は以下のとおり。

\[ delay = baseDelay \times 2^{attempt-1} \]

ただし、待機時間が際限なく増加しないように上限を設ける。

\[ delay = \min(maxDelay,\ baseDelay \times 2^{attempt-1}) \]

例えば以下の設定とする。

```
const BASE_DELAY_MS = 1000;
const MAX_DELAY_MS = 60_000;

function calculateBackoff(attempt: number): number {
  return Math.min(
    MAX_DELAY_MS,
    BASE_DELAY_MS * 2 ** (attempt - 1),
  );
}
```

![Chart](data:image/png;base64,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)

### **Backoffのシミュレーター**

Base Delay

**1****秒**

Maximum Delay

**60****秒**

Maximum Attempts（初回を含む）

**5****回**

Retry 1

1秒

Retry 2

2秒

Retry 3

4秒

Retry 4

8秒

合計待機時間（処理時間を除く）

# **15****秒**

最大Attempt数が5の場合、初回実行が1回、Retryが最大4回となる。

### **Jitter**

Exponential Backoffだけでは、まだ問題が残る。

1,000個のWorkerが同時に失敗すれば、全員が同じBackoff時間を計算するため、再び同じ時刻にRetryしてしまう。

そこで、待機時間にランダム性を加える。

これをJitterと呼ぶ。

Full Jitterと呼ばれる方式では、計算されたBackoffを上限としてランダムな待機時間を生成する。

```
function calculateBackoffWithJitter(
  attempt: number,
): number {
  const upperBound = Math.min(
    60_000,
    1000 * 2 ** (attempt - 1),
  );

  return Math.floor(Math.random() * upperBound);
}
```

### **Durable Retry — 待機時間をDatabaseで管理する**

次のようにWorker内で待機する方法もある。

```
await sleep(30_000);
await retryOperation();
```

しかし、この状態でServer Processが停止すれば、予定していたRetryも失われる。

そこで、次回のRetry予定時刻をDatabaseに保存する。

```
UPDATE public.sync_jobs
SET
    status = 'retry_wait',

    available_at =
        clock_timestamp()
        + ($3::bigint * interval '1 millisecond'),

    last_error = $4,
    claim_token = NULL,
    lease_expires_at = NULL

WHERE id = $1
  AND claim_token = $2
  AND status = 'running'
  AND lease_expires_at > clock_timestamp()

RETURNING id;
```

例えば以下のような状態になる。

```
Job ID:          job-001
Status:          retry_wait
Attempts:        2
Available At:    12:00:30
Last Error:      PROVIDER_TIMEOUT
Claim Token:     NULL
Lease Expiry:    NULL
```

WorkerはこのJobのために30秒間待機する必要がない。

別のJobを実行し、12:00:30以降にいずれかのWorkerが再びClaimする。

これによって、Retryの予定がProcessのライフサイクルから独立する。

## **8. Dead Letter**

### **WHAT — 何を実現するのか**

自動Retryで解決できなかったJobを保存し、それ以上自動的に再実行しない仕組み。

一般的にはDead Letter Queue（DLQ）と呼ばれる。

### **WHY — なぜ必要なのか**

すべての障害が一時的なものとは限らない。

例えば、Job自体が不正なデータを持っている場合、100回Retryしても成功しない可能性が高い。

このような繰り返し失敗するJobはPoison Jobとも呼ばれる。

無限にRetryすると、正常なJobが実行される機会を奪い、システム全体のリソースを消費してしまう。

Maximum Attempts = 3 の例

1. **Attempt 1**
    
    Failure → Backoff
    
2. **Attempt 2**
    
    Failure → Longer Backoff
    
3. **Attempt 3**
    
    Failure → Retry Limit Reached
    
4. **Dead Letter**
    
    自動Retryを終了し、調査対象として保存
    

### **HOW — 具体的な実装**

PostgreSQLでJob Queueを実装する場合、必ずしも別のDead Letter Tableを作成する必要はない。

既存のJobに`dead`という状態を持たせるだけでも実現できる。

```
UPDATE public.sync_jobs
SET
    status = 'dead',
    last_error = $3,
    claim_token = NULL,
    lease_expires_at = NULL,
    completed_at = clock_timestamp()
WHERE id = $1
  AND claim_token = $2
  AND status = 'running'
  AND lease_expires_at > clock_timestamp()
RETURNING id;
```

管理者はDead Jobを検索できる。

```
SELECT
    id,
    plaid_item_id,
    attempts,
    last_error,
    created_at,
    completed_at
FROM public.sync_jobs
WHERE status = 'dead'
ORDER BY completed_at DESC;
```

重要なのは、Dead LetterになったJobを消さないこと。

失敗原因を調査し、必要な修正を行った後に、安全性を確認して再実行できるようにする。

また、`dead`は「外部処理が絶対に成功していない」という意味ではない。Commitや外部APIの結果が不明な場合は、再実行前に実際の状態を確認する必要がある。

## **9. Idempotency**

### **WHAT — 何を実現するのか**

同じ処理が複数回実行されても、意図した最終的な効果が重複しない性質。

数学的には、冪等な操作は以下のように表現できる。

\[ f(f(x)) = f(x) \]

### **WHY — なぜ必要なのか**

Retryを導入すると、同じ仕事が複数回実行される可能性が生まれる。

例えば以下の状況を考える。

Server側では処理が成功しているが、ClientはResponseを受け取っていない。

Clientからすると成功したのか失敗したのか分からないため、Retryする。

これをUnknown Outcome、Database Commitに関する場合はUnknown Commit Outcomeと呼ぶ。

Idempotencyが存在しなければ、Retryによって同じデータが二重に作成される可能性がある。

### **手法① Unique Constraint + Idempotency Key**

Clientが同期を依頼する際に、一意なRequest IDを生成する。

```
const idempotencyKey = crypto.randomUUID();
```

同じ依頼をRetryするときは、新しいKeyを生成せず、同じKeyを再利用する。

```
await fetch("/api/sync-jobs", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "Idempotency-Key": idempotencyKey,
  },
  body: JSON.stringify({
    itemId: "item-123",
  }),
});
```

Server側では以下のUnique Constraintによって重複を防止する。

```
UNIQUE (user_id, idempotency_key)
```

同じ依頼が同時に送られても、PostgreSQLがUnique Constraintを強制するため、同じKeyを持つJobは2件作成されない。

```
INSERT INTO public.sync_jobs (
    user_id,
    plaid_item_id,
    idempotency_key
)
VALUES ($1, $2, $3)

ON CONFLICT (user_id, idempotency_key)
DO NOTHING

RETURNING id;
```

競合によってINSERTされなかった場合は、既存Jobを取得する。

```
const inserted = await enqueueSyncJob(
  userId,
  itemId,
  idempotencyKey,
);

if (inserted) {
  return inserted;
}

const existing = await db.query(
  `
  SELECT id, plaid_item_id, status
  FROM public.sync_jobs
  WHERE user_id = $1
    AND idempotency_key = $2
  `,
  [userId, idempotencyKey],
);

const job = existing.rows[0];

if (!job) {
  throw new Error("Job outcome could not be confirmed");
}

if (job.plaid_item_id !== itemId) {
  throw new Error("Idempotency key payload mismatch");
}

return job;
```

これは通常のREAD COMMITTED環境を想定し、INSERTとは別のSQL Statementで既存Jobを取得する例である。

同じIdempotency Keyを別の操作に使用した場合は拒否する必要がある。より複雑なJob Payloadでは、正規化したPayloadのFingerprintなどを保存して比較する方法もある。

### **手法② Upsert**

同じPlaid Transactionを複数回取得しても、同じ外部識別子に対するRowが重複しないようにする。

```
INSERT INTO transactions (
    provider_transaction_id,
    amount,
    description
)
VALUES (
    'transaction-123',
    1000,
    'Coffee'
)

ON CONFLICT (provider_transaction_id)
DO UPDATE SET
    amount = EXCLUDED.amount,
    description = EXCLUDED.description;
```

これは概念的な例であり、実際にはProvider Transaction IDの一意性の範囲、ユーザーやItemの所有関係、手動設定されたCategoryの保護などを考慮する必要がある。

同じデータを反映する場合は冪等になるが、古いSnapshotで新しいデータを上書きする問題までは防げない。

そのためFencingやCursor検証も必要になる。

### **手法③ Atomic Transaction + Cursor**

BankOSで既に学んだ仕組み。

```
BEGIN

  Validate Lease Token

  Validate Expected Cursor

  Insert / Update Transactions

  Apply Removed Transactions

  Update Cursor

COMMIT
```

Transactionの変更とCursorの更新をAtomicに実行する。

途中で失敗した場合、変更全体がRollbackされ、Cursorは更新されない。

次回の同期では最後に正常CommitされたCursorから再実行できる。

### **手法④ External APIのIdempotency Key**

外部APIへのPOST Requestなど、Database外で副作用を発生させる場合には、相手側のIdempotency機能も必要になることがある。

以前のExplain It BackのNotification Workerでは、OneSignalへの通知送信においてIdempotency KeyをDatabaseに保存し、再送信時にも同じKeyを利用する仕組みを実装した。

```
await sendNotification({
  userId: reminder.userId,
  idempotencyKey: reminder.idempotencyKey,
});
```

外部サービス側がIdempotency Keyをサポートしている場合、そのサービスの保証範囲内で重複実行を防止できる。

ただし、すべての外部APIがIdempotency Keyをサポートしているわけではない。Keyの有効期限や適用対象もAPIごとに異なる。

### **Idempotencyの適用範囲**

|レイヤー|防止する重複|
|---|---|
|Job Queue|同じ依頼の二重登録|
|Worker Claim|同時に同じJobの実行権を持つこと|
|Database Upsert|同じレコードの二重登録|
|Atomic Commit|部分的な保存による不整合|
|External API Idempotency|外部サービスでの副作用の重複|

Idempotencyは、Workerが物理的に1回しか実行されないことを保証するものではない。

**複数回実行される可能性があっても、最終的な効果を安全に保つための設計である。**

## **10. Crash Recovery**

### **WHAT — 何を実現するのか**

WorkerやServer Processが異常終了しても、未完了の仕事を別のWorkerが回収し、処理を継続できる仕組み。

### **WHY — なぜ必要なのか**

例えば以下の状態でWorker Aが停止したとする。

```
Job ID:          job-001
Status:          running
Claim Token:     token-A
Lease Expiry:    12:02:00
Attempts:        1
```

Worker Aは、もはやJobを完了できない。

しかし、Jobの状態は`running`のまま残っている。

単純に`queued`のJobだけを検索するWorkerでは、このJobが永久に実行されなくなってしまう。

この問題を解決するためにLease Expirationを利用する。

### **Crash Recovery Simulator**

Job Lease TTL：120秒 / Worker Aが0秒時点でClaim

Worker AがCrashする時刻

**25****秒**

現在の経過時間

## **0****秒**

Worker A

Running

Job Claim Token

token-A

Worker B

Waiting

Worker Aが仕事を実行中。

期限切れ時にWorker Bが直ちにClaimできると仮定したシミュレーション。実際にはPolling Intervalなどによる遅延がある。

### **HOW — Expired Leaseの回収**

Atomic Claimの検索条件に、期限切れになった`running` Jobも含める。

```
WHERE
    (
        status IN ('queued', 'retry_wait')
        AND available_at <= clock_timestamp()
    )
    OR
    (
        status = 'running'
        AND lease_expires_at <= clock_timestamp()
    )
```

Worker Bが期限切れJobをClaimすると、以下の状態になる。

```
Job ID:          job-001
Status:          running
Claim Token:     token-B
Lease Expiry:    12:04:00
Attempts:        2
```

Job IDは同じだが、Claim Tokenは新しいものに変わる。

### **問題：Worker Aが実際には停止していなかった場合**

Lease Expiryが切れたからといって、Worker Aが確実に停止しているとは限らない。

単にNetwork Requestの応答を待っているだけかもしれない。

Worker Bが仕事を完了した後、Worker Aが遅れて処理を再開する可能性もある。

ここでFencingが必要になる。

### **Job完了時のFencing**

```
UPDATE public.sync_jobs
SET
    status = 'succeeded',
    claim_token = NULL,
    lease_expires_at = NULL,
    completed_at = clock_timestamp()
WHERE id = $1
  AND claim_token = $2
  AND status = 'running'
  AND lease_expires_at > clock_timestamp()
RETURNING id;
```

TypeScript側では、更新されたRow数を確認する。

```
const result = await db.query(sql, [
  job.id,
  job.claim_token,
]);

if (result.rowCount !== 1) {
  throw new Error("Job lease lost");
}
```

古いWorkerが持っているTokenと、Databaseに保存されている現在のTokenが一致しないため、古いWorkerによるJobの完了処理が拒否される。

同じToken検証は、失敗記録、Retry予約、Dead Letterへの移動にも必要。

これは以前BankOSで実装したStale Worker Protectionと同じ設計思想である。

### **最大Attempt数に達したJobの回収**

Workerが最後のAttemptでCrashした場合、通常のClaim条件では`attempts < max_attempts`を満たさないため、永久に`running`に残る可能性がある。

そのため、WorkerやSchedulerが期限切れのJobを調査し、Retry上限に達したものをDead Letterへ移す処理も必要になる。

```
UPDATE public.sync_jobs
SET
    status = 'dead',
    claim_token = NULL,
    lease_expires_at = NULL,
    last_error = 'LEASE_EXPIRED_MAX_ATTEMPTS',
    completed_at = clock_timestamp()
WHERE status = 'running'
  AND lease_expires_at <= clock_timestamp()
  AND attempts >= max_attempts;
```

このJobについても、実際の同期処理が成功していた可能性を考慮し、再実行する前に状態を確認する。

## **11. すべてのConceptを組み合わせたWorker実装**

ここまでの仕組みを組み合わせると、Workerは以下の構造になる。

### **11.1 Jobの型定義**

```
type Job = {
  id: string;
  user_id: string;
  plaid_item_id: string;
  status: "running";
  attempts: number;
  max_attempts: number;
  claim_token: string;
  lease_expires_at: string;
};

type JobOutcome =
  | { kind: "success" }
  | { kind: "retry"; code: string }
  | { kind: "blocked"; code: string }
  | { kind: "dead"; code: string };
```

### **11.2 Atomic Claim**

```
async function claimJob(): Promise<Job | null> {
  const result = await db.query(`
    WITH candidate AS (
        SELECT id
        FROM public.sync_jobs
        WHERE attempts < max_attempts
          AND (
              (
                  status IN ('queued', 'retry_wait')
                  AND available_at <= clock_timestamp()
              )
              OR
              (
                  status = 'running'
                  AND lease_expires_at <= clock_timestamp()
              )
          )
        ORDER BY available_at, created_at, id
        FOR UPDATE SKIP LOCKED
        LIMIT 1
    )
    UPDATE public.sync_jobs AS j
    SET
        status = 'running',
        attempts = j.attempts + 1,
        claim_token = gen_random_uuid(),
        lease_expires_at =
            clock_timestamp() + interval '2 minutes'
    FROM candidate
    WHERE j.id = candidate.id
    RETURNING j.*
  `);

  return result.rows[0] ?? null;
}
```

### **11.3 Execute Job**

既存のBankOSの同期処理を、Job Workerから利用できる形に変換する。

```
async function executeJob(job: Job): Promise<JobOutcome> {
  try {
    const result = await executePlaidSync({
      userId: job.user_id,
      itemId: job.plaid_item_id,
    });

    switch (result.status) {
      case "succeeded":
        return { kind: "success" };

      case "busy":
        return {
          kind: "retry",
          code: "ITEM_BUSY",
        };

      case "login_required":
        return {
          kind: "blocked",
          code: "ITEM_LOGIN_REQUIRED",
        };

      case "revoked":
        return {
          kind: "dead",
          code: "ITEM_REVOKED",
        };

      case "commit_unknown":
        return {
          kind: "blocked",
          code: "COMMIT_OUTCOME_UNKNOWN",
        };

      default:
        return {
          kind: "blocked",
          code: "UNKNOWN_OUTCOME",
        };
    }
  } catch (error) {
    return classifySyncError(error);
  }
}
```

`executePlaidSync()`は既存の`syncPlaidItem()`などを包むAdapterの想定であり、実際のBankOSの関数名や戻り値をそのまま再現したものではない。

`classifySyncError()`も、既存のエラー分類と各操作の安全な再実行条件に基づいて実装する必要がある。

### **11.4 Jobの最終状態を保存する**

```
async function finishJob(
  job: Job,
  outcome: JobOutcome,
) {
  let status: string;
  let delay = 0;
  let errorCode: string | null = null;

  if (outcome.kind === "success") {
    status = "succeeded";
  } else {
    errorCode = outcome.code;

    if (outcome.kind === "retry") {
      if (job.attempts >= job.max_attempts) {
        status = "dead";
      } else {
        status = "retry_wait";

        delay = calculateBackoffWithJitter(
          job.attempts,
        );
      }
    } else {
      status = outcome.kind;
    }
  }

  const result = await db.query(
    `
    UPDATE public.sync_jobs
    SET
        status = $3,
        available_at =
            clock_timestamp()
            + ($4::bigint * interval '1 millisecond'),
        last_error = $5,
        claim_token = NULL,
        lease_expires_at = NULL,
        completed_at = CASE
            WHEN $3 IN ('succeeded', 'dead')
            THEN clock_timestamp()
            ELSE NULL
        END
    WHERE id = $1
      AND claim_token = $2
      AND status = 'running'
      AND lease_expires_at > clock_timestamp()
    RETURNING id
    `,
    [
      job.id,
      job.claim_token,
      status,
      delay,
      errorCode,
    ],
  );

  return result.rowCount === 1;
}
```

Retryの判断、最大試行回数、Backoff、Dead Letter、Fencingを組み合わせた処理。

実行権を失った場合は0 rowsとなるため、古いWorkerがJobの状態を変更することはできない。

### **11.5 Worker Loop**

```
import { setTimeout as sleep } from "node:timers/promises";

async function runWorker(signal: AbortSignal) {
  while (!signal.aborted) {
    let job: Job | null;

    try {
      job = await claimJob();
    } catch {
      // Queue自体への接続障害
      await sleep(1000);
      continue;
    }

    if (!job) {
      await sleep(1000);
      continue;
    }

    const outcome = await executeJob(job);

    try {
      const updated = await finishJob(job, outcome);

      if (!updated) {
        console.warn("Job lease lost", job.id);
      }
    } catch {
      // 完了状態の保存結果が不明。
      // 直ちに仕事を再実行したり、
      // 無条件にFAILEDへ変更したりしない。
      console.error("Job finalization unconfirmed", job.id);

      await sleep(1000);
    }
  }
}
```

このWorkerは以下の処理を繰り返す。

1. 実行可能なJobを検索する
    
2. Atomic Claimによって実行権を取得する
    
3. Jobを実行する
    
4. 実行結果を分類する
    
5. 現在のClaim Tokenを検証する
    
6. 成功・Retry・Blocked・Dead Letterを保存する
    
7. 次のJobを検索する
    

これは基本構造を理解するためのWorker Loopである。

実運用では、Graceful Shutdown、Cancellation、Database Timeout、Overall Deadline、期限切れJobの回収、Rate Limit、Pollingの負荷調整、Observabilityなども追加する必要がある。

## **12. 具体的なExecution Trace**

実際に一つのJobが失敗、Retry、Crash Recoveryを経て成功するまで、Database上の状態がどのように変化するかを見てみる。

Execution Step 1 / 7

12:00:00

## **QUEUED**

ユーザーが同期ボタンを押す。API ServerがJobをINSERTし、Commitして202 Acceptedを返す。

PostgreSQL — sync_jobs

id

job-001

status

queued

attempts

0

claim_token

NULL

lease_expires_at

NULL

available_at

12:00:00

last_error

NULL

Previous

Next

この例ではWorker A、B、Cという異なるWorkerが同じJobを実行している。

しかし、Jobの状態と実行権はDatabase上で管理されているため、特定のWorker Processに依存する必要がない。

## **13. At-most-once / At-least-once / Exactly-once**

Durable Job Queueを理解するうえで重要なのがDelivery Semanticsという概念。

仕事が何回実行される可能性があるのかを表す。

### **At-most-once**

最大1回実行する。

```
JobをQueueから削除
        ↓
Jobを実行
```

Queueから削除した直後にWorkerがCrashすると、仕事が失われる。

重複実行は抑えられるが、仕事が一度も実行されない可能性がある。

### **At-least-once**

失敗やCrashが発生した場合に仕事を再実行できる方式。

```
JobをClaim
        ↓
Jobを実行
        ↓
成功を確認
        ↓
Jobを完了状態に変更
```

仕事の実行が成功した直後、Jobの完了状態を保存する前にWorkerがCrashした場合、同じ仕事が再実行される可能性がある。

今回のJob Queueはこの方式を基本とする。

ただし、実際の完了は最大試行回数、Workerの稼働、障害の解消などに依存する。

### **Exactly-once**

仕事の論理的な効果を正確に1回だけ発生させることを目指す。

異なるDatabaseや外部サービスにまたがる処理では、単純にExactly-onceを保証することは難しい。

そこで、現実的にはAt-least-once方式のJob QueueとIdempotencyを組み合わせる。

**At-most-once**

0

1

2

3

4+

仕事を失う可能性がある

**At-least-once**

0

1

2

3

4+

同じ仕事が再実行される可能性がある

**Exactly-once**

0

1

2

3

4+

論理的な効果を1回にする

数字は理想化された実行回数または論理的効果の回数を示す。

重要なのは、**重複した実行自体を完全になくすことより、重複した実行によってデータが破壊されないようにすること**である。

## **14. BankOSにおける2種類のLease**

Job Queueを導入する場合、BankOSでは2種類のLeaseを区別する必要がある。

これは特に重要な設計ポイントである。

**Job Lease**

sync_jobs.claim_token / lease_expires_at

Job 001をどのWorkerが実行するかを管理する。

Workerが同期処理を開始

**Plaid Item Lease**

plaid_items.sync_lock_token / sync_lock_expires_at

同じPlaid Itemを複数の同期処理が同時に更新することを防ぐ。

**Fenced Atomic Commit**

Item Lease Token + Expected Cursor

TransactionとCursorを安全に更新する。

### **なぜ2種類必要なのか**

例えば以下の2つのJobが存在するとする。

```
Job A → Sync Item 123
Job B → Sync Item 123
```

Job AとJob Bは別々のJobなので、Job Leaseだけでは両方が同時に実行される可能性がある。

```
Worker A claims Job A
Worker B claims Job B

Both jobs target Item 123
```

しかし、Plaid Item Leaseが存在することで、同じItemに対する正規の同期実行権は一つに制限できる。

|Lease|保護するResource|
|---|---|
|Job Lease|Job自体|
|Item Lease|Plaid Itemの同期処理|

また、Job TokenによるFencingだけでは、金融データへの古い書き込みまでは防げない。

金融データをCommitする際には、既存のItem Lease TokenとCursor検証が引き続き必要になる。

Job Leaseの期限とItem Leaseの期限、Provider Timeout、Overall Deadlineも矛盾しないように設計する必要がある。

## **15. BankOSとExplain It Backで実際に学んだ仕組み**

### **Explain It Back — Notification Worker**

以前実装したNotification Workerでは、今回説明したJob Queueに近い構造を採用していた。

```
Scheduler
    ↓
getUsersWithDueReviews()
    ↓
createReminder()
    ↓
claimReminder()
    ↓
sendReviewReminder()
    ↓
finishReminder()
```

失敗時には`markReminderFailed()`によって失敗状態を保存する。

当時の設計では、2分間のClaim Lease、最大3回のAttempt、失敗後30分間のCooldownを使用していた。

これは固定時間のBackoffであり、Exponential Backoffを実装したという意味ではない。

また、通知送信時には永続化されたIdempotency Keyを利用し、完了・失敗更新時にはClaim Tokenを検証することでStale Worker Protectionを行っていた。

### **BankOS — Transaction Synchronization**

BankOSでは以下の仕組みを既に実装している。

|実装|役割|
|---|---|
|`aquireSyncLease()`|Itemの同期実行権を取得|
|`unlockLease()`|Tokenを確認してLeaseを解放|
|`sync_lock_token`|古いWorkerと新しいWorkerを識別|
|`sync_lock_expires_at`|Item Leaseの期限管理|
|`commit_plaid_sync`|Fenced Atomic Transaction Commit|
|`commit_plaid_accounts`|Account更新時のFencing|
|`record_plaid_sync_failure`|安全な失敗記録|
|Cursor|同期済みの位置を保持|
|Pagination Mutation Retry|必要な場合にPaginationを最初から再取得|

現在までに、BankOSでは「同期処理を安全に実行する仕組み」を中心に構築してきた。

Job Queueを導入することで、その上に「同期処理を永続的に管理し、失敗時やCrash時にも回復させる仕組み」を追加できる。

## **16. Production Systemとして考慮すべき追加課題**

基本的なJob Queueを実装しただけでは、Production-readyとは言えない。

|Concept|解決する問題|
|---|---|
|Request Timeout|個々の外部APIが終了しない|
|Overall Deadline|Job全体が終了しない|
|Cancellation|不要になった通信が継続する|
|Retry Budget|Retryによる処理時間・負荷の増大|
|Heartbeat|長時間Jobの実行権が途中で失効する|
|Backpressure|Jobの発生速度が処理能力を上回る|
|Concurrency Limit|Workerによる外部APIへの過剰アクセス|
|Graceful Shutdown|正常停止時に実行中Jobを放置する|
|Lost Wakeup Prevention|新しい同期依頼を取りこぼす|
|Observability|Jobの失敗・停滞を検知できない|

### **Lost Wakeup Prevention**

例えば、既に同じItemの同期Jobが実行中であるため、新しく届いた同期依頼を無視する設計にした場合を考える。

```
Worker A starts synchronization
        ↓
New transaction arrives at Plaid
        ↓
New webhook / sync request arrives
        ↓
Ignored because a job is already running
        ↓
Worker A finishes
```

Worker Aが新しい変更を取得できていなければ、その変更を同期する機会が失われる可能性がある。

そのため、複数の同期依頼を一つのJobにまとめる場合は、`requested_version`や`dirty`フラグなどを使って、実行中に新しい依頼が発生したことを保存する必要がある。

完了時に未処理の依頼が残っていれば、再度Jobを実行可能な状態へ戻す。

今回の基本設計では依頼ごとのJobを保存しているため、このようなJobの集約は行っていない。

## **17. Verification — どうやって正しく機能することを証明するのか**

これまでBankOSで実践してきたように、コードが動くことだけではなく、異常系でも各Invariantが維持されることを検証する必要がある。

|Test Case|検証するInvariant|
|---|---|
|2 Workerが同時にClaim|同じJobを同時に取得しない|
|同じIdempotency Keyで同時登録|Jobが1件しか作られない|
|同じKeyで異なるPayload|誤った依頼として拒否|
|Provider API Timeout|Retry時刻がDBに保存される|
|Backoff期間中のClaim|実行されない|
|Maximum Attempts到達|Dead Letterへ移動する|
|ITEM_LOGIN_REQUIRED|無限RetryせずBlockedになる|
|Worker Process Crash|Lease期限切れ後に回収できる|
|古いWorkerが復帰|古いTokenによる状態更新を拒否|
|DB Commit後にWorkerがCrash|Retryしても金融データが重複しない|
|Retry予約後にServer再起動|Retry予定が失われない|
|最終Attempt中にCrash|永久にrunningとして残らない|
|異なるJobが同じItemを同期|Item Leaseによって競合を防ぐ|

特にRace ConditionやCrash Recoveryは、Mockだけでは十分に検証できない。

実際のPostgreSQLに対して複数Connectionを作成し、Worker Processの強制終了、Lease Expiration、Tokenの更新などを再現するIntegration Testも必要になる。

## **18. まとめ**

**Job Queue**

仕事を永続化し、失われないようにする。

**Worker**

Queueから仕事を取得して実行する。

**Atomic Claim**

複数Workerによる実行権の競合を防ぐ。

**Retry**

一時的な障害から回復する。

**Exponential Backoff**

再実行の間隔を増やし、負荷の増幅を抑える。

**Jitter**

複数WorkerのRetry時刻を分散する。

**Dead Letter**

解決できない失敗を隔離して保存する。

**Idempotency**

再実行による重複した副作用を防ぐ。

**Lease**

Workerの実行権に有効期限を設ける。

**Fencing**

実行権を失った古いWorkerの書き込みを防ぐ。

**Crash Recovery**

停止したWorkerの仕事を別のWorkerが回収する。

**Atomic Transaction**

部分的なデータ更新を防ぐ。

**Cursor**

最後に正常完了した同期位置を保持する。

最終的に目指しているのは、Failureを完全になくすことではない。

外部API、Network、Database、Server Processはいつか失敗するという前提で設計し、Failureが発生しても以下を維持できるシステムを構築することである。

- 仕事が失われない（Durability）
    
- データが壊れない（Correctness）
    
- 重複した副作用が発生しない（Idempotency）
    
- 障害後に仕事を再開できる（Recoverability）
    
- 障害がシステム全体へ拡大しない（Resilience）
    

これがReliable Backend Systemの基本的な設計思想である。

なお、今回の設計例ではPostgreSQLをJob Queueとして利用する方式を選択した。既存のBankOSがPostgreSQLを利用しており、Transaction、Lock、Unique Constraintなど、これまで学習した仕組みをそのまま活用できるためである。

実際のProduction実装ではRedisベースのBullMQ、AWS SQS、RabbitMQなどを利用する選択肢もあるが、これらを利用した場合でも、Retry、Idempotency、Lease、Crash Recoveryといった根本的な設計上の問題は残る。