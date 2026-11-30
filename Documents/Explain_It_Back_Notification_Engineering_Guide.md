# Explain It Back — Complete Notification Backend Engineering Guide

**Project:** Explain It Back (RevenueCat Shipaton)  
**Scope:** Due-review push reminders, from PostgreSQL schema to mobile delivery  
**Stack:** Bun · Express 5 · TypeScript · Prisma 7 · Supabase PostgreSQL · Clerk · OneSignal · Expo / React Native  
**Document date:** October 26, 2026  
**Audience:** Engineer 2, future teammates, and anyone learning how to build reliable background jobs

> **Read this first:** This document is a complete **reference implementation and teaching guide**, based on our development handoff—not a claim that every snippet is already present, tested, or deployed in the repository. `ReviewReminder` was migrated; `sendReviewReminder()`, `getUsersWithDueReviews()`, and `createReminder()` were implemented; `claimReminder()`, finish functions, orchestration, and scheduling were the next work. The repository itself was not available for inspection when this guide was written. Confirm the relation field names and project scripts against the real code before copying snippets. Never reset the shared database.

## 0. The entire system in 60 seconds

### What are we trying to achieve?

When a student has review questions due, remind them once per **UTC calendar day** with a push notification. Do so safely even if a scheduler runs more than once, two workers overlap, a process crashes, or a request to OneSignal times out.

### The core idea

There are **two different clocks and two different records**:

1. `ReviewSchedule` tracks **when each individual question becomes due**.
2. `ReviewReminder` tracks **whether the user's daily reminder has been processed**.

The mobile app does **not** call `createReminder()` when an answer is submitted. Answer submission updates `ReviewSchedule`. Later, an independent scheduled worker discovers due questions and creates/processes the daily reminder.

```mermaid
flowchart TD
    A[Student submits answer] --> B[Evaluate answer]
    B --> C[Update ReviewSchedule]
    D[External hourly scheduler] --> E[Run reminder worker]
    E --> F[Find users with due reviews]
    F --> G[Create or load daily ReviewReminder]
    G --> H[Atomically claim row]
    H --> I{Claim succeeded?}
    I -- No --> J[Skip]
    I -- Yes --> K[POST to OneSignal]
    K --> L[Record SENT or FAILED]
    K --> M[APNs or FCM]
    M --> N[Student device]
    C -. Question becomes due .-> F
```

The dotted arrow is **not a function call**. It means the scheduled query can later discover the due database record.

### What calls what?

```text
Scheduler (outside Express)
  -> bun scripts/run-due-review-reminders.ts
      -> sendDueReviewReminders()              // orchestrator
          -> getUsersWithDueReviews(now)       // READ ReviewSchedule
          -> for each user:
              -> createReminder(...)           // INSERT or FETCH daily row
              -> claimReminder(...)            // conditional UPDATE
              -> if no claim: skip
              -> sendReviewReminder(...)       // HTTP POST to OneSignal
              -> markReminderSent(...)         // conditional UPDATE on success
              -> OR markReminderFailed(...)    // conditional UPDATE on failure
```

Nothing in the above runs merely because its function is defined. The **scheduler starts a process**; the process **calls the orchestrator**; the orchestrator **calls each helper**.

---

## 1. Requirements, boundaries, and implementation status

### MVP requirements

- Send **at most one logical daily reminder per user per UTC day**, even for 20 due questions.
- Run the scan hourly, but begin dispatch only at or after **16:00 UTC**.
- Do not send when there are no due reviews.
- Allow bounded retries after failure: at most three claims; wait at least 30 minutes after a recorded failure.
- Recover a `PROCESSING` job after its two-minute lease expires.
- Prevent simultaneous workers from claiming the same reminder at the same instant.
- Prevent a stale worker from overwriting a newer worker's result.
- Reuse the **same OneSignal idempotency key** for every retry of one daily reminder.
- Never hold a PostgreSQL transaction open while performing an external HTTP request.
- Support a **read-only dry run** that does not create, claim, or mark reminder rows.
- Never expose a publicly callable, unprotected notification-trigger endpoint.

### What was completed according to the handoff?

| Component | Handoff status | Confidence / next action |
|---|---|---|
| `ReviewSchedule` and review submission workflow | Implemented, tested | Already used by the review backend |
| `ReviewReminder` Prisma model and migration | Migrated | Do **not** recreate or reset |
| `sendReviewReminder()` | Implemented; mocked HTTP tests passed | Real device delivery unverified |
| `getUsersWithDueReviews()` | Implemented | Dedicated PostgreSQL aggregation test unconfirmed |
| `createReminder()` | Implemented | Dedicated database test unconfirmed |
| `claimReminder()` | Planned | Implement and test atomic concurrency |
| `markReminderSent()` / `markReminderFailed()` | Planned | Implement token-guarded completion |
| `sendDueReviewReminders()` | Planned | Implement orchestration and fake-sender tests |
| Scheduled entry point and hourly scheduler | Planned | Deploy and monitor |
| Expo device registration / actual push | Not verified | Coordinate with mobile developer |

### Component responsibility map

| Component | Owns | Does **not** own |
|---|---|---|
| Express API | Authenticated review requests | Starting the hourly job |
| Review service | Evaluation and future review time | Sending push notifications |
| PostgreSQL | Durable rows, constraints, row-level update coordination | HTTP delivery |
| Prisma Client | Type-safe database query construction | Cross-server coordination by itself |
| Scheduler | *When* to start the job | Per-user business decisions |
| Orchestrator | *Which steps* execute and in what order | Atomicity of SQL statements |
| OneSignal sender | Build HTTP request, interpret HTTP response | Selecting due users |
| OneSignal / APNs / FCM | Message acceptance and push delivery infrastructure | Our database's reminder state |
| Expo app | Device subscription, user linkage, permissions, navigation | Server-side reminder scheduling |

---

## 2. Database design — `ReviewSchedule` versus `ReviewReminder`

### Existing relationships

```text
User
  └─ Explanation
       └─ KnowledgeGap
            └─ ReviewQuestion
                 ├─ ReviewAttempt (many)
                 └─ ReviewSchedule (one)

User
  └─ ReviewReminder (many; at most one per UTC date)
```

Imagine one student has three questions due today. There are three corresponding `ReviewSchedule` rows, but **only one** daily `ReviewReminder` row.

### Prisma schema

The schema below was reported as already migrated. It is shown for understanding, **not** as a request to run another migration.

```prisma
enum ReviewReminderStatus {
  PENDING
  PROCESSING
  SENT
  FAILED
}

model ReviewReminder {
  id             String               @id @default(uuid())
  userId         String
  reminderDate   DateTime             @db.Date
  idempotencyKey String               @unique @default(uuid())
  dueCount       Int
  status         ReviewReminderStatus @default(PENDING)

  claimToken     String?
  leaseExpiresAt DateTime?
  attempts       Int                  @default(0)

  onesignalId    String?
  lastError      String?              @db.Text
  sentAt         DateTime?

  createdAt      DateTime             @default(now())
  updatedAt      DateTime             @updatedAt

  user User @relation(
    fields: [userId],
    references: [id],
    onDelete: Cascade
  )

  @@unique([userId, reminderDate])
  @@index([status, leaseExpiresAt])
}

// In the existing User model:
// reviewReminders ReviewReminder[]
```

### Every column, in plain English

| Column | Example | Why it exists |
|---|---|---|
| `id` | `f24...` | Stable identity of this daily reminder row |
| `userId` | Clerk-linked app user ID | Who should be reminded |
| `reminderDate` | `2026-10-26` | Which UTC day this reminder belongs to |
| `dueCount` | `3` | Number of due questions **at row creation time** |
| `status` | `PROCESSING` | State machine: pending, being worked on, accepted, or failed |
| `claimToken` | Worker-generated UUID | Proof that a worker owns the **current claim attempt** |
| `leaseExpiresAt` | Two minutes after claim | Time after which abandoned processing can be reclaimed |
| `attempts` | `2` | Number of claims made so far; bounded by policy |
| `idempotencyKey` | Stable UUID | OneSignal identity of this **logical notification** across retries |
| `onesignalId` | ID from OneSignal | Records the accepted message for later investigation |
| `lastError` | `OneSignal HTTP 503` | Latest error; useful for retries and debugging |
| `sentAt` | UTC timestamp | When we recorded successful provider acceptance |
| `createdAt` | UTC timestamp | When the row first appeared |
| `updatedAt` | UTC timestamp | Last modification; also used as the failed-retry cooldown clock |

### Why the constraints matter

```prisma
@@unique([userId, reminderDate])
```

This is a **database-enforced invariant**: there cannot be two records for the same user and UTC date, no matter how many application processes race. A code-only `if (!exists) create()` check would not enforce this across processes.

```prisma
idempotencyKey String @unique @default(uuid())
```

Every *different* daily reminder gets its own key. Retrying the *same* row retains the original key.

### UTC date normalization

An arbitrary timestamp like `2026-10-26T19:45:00.000Z` is converted to midnight of that **UTC date**:

```ts
const reminderDate = new Date(
  Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), now.getUTCDate()),
);
```

Because `reminderDate` is PostgreSQL `DATE`, it represents a calendar date, not a timezone-aware instant. Prisma represents it as a JavaScript `Date` object; we deliberately normalize consistently to UTC.

**Product tradeoff:** A UTC day is not the student's local day. For this hackathon MVP we explicitly chose UTC. Later, add user timezone/preferences and define a local-day scheduling policy instead of silently mixing the two models.

---

## 3. State machine and safety invariants

```mermaid
stateDiagram-v2
    [*] --> PENDING: createReminder
    PENDING --> PROCESSING: claim
    PROCESSING --> SENT: provider accepted + matching token
    PROCESSING --> FAILED: send failed + matching token
    FAILED --> PROCESSING: cooldown elapsed; attempts < 3
    PROCESSING --> PROCESSING: expired lease; new token
    SENT --> [*]
```

An expired `PROCESSING` state does **not** magically change to `FAILED`. A later worker can reclaim it through a conditional update.

### The invariants we want

1. **Daily uniqueness:** `(userId, reminderDate)` maps to at most one row.
2. **Claim exclusivity:** Only one worker can win the same atomic claim transition at a time.
3. **Bounded attempts:** `attempts` never increases beyond three through `claimReminder()`.
4. **Stale-worker fencing:** Only a worker holding the *current* `claimToken` can finalize the reminder.
5. **Retry identity:** All attempts for the same row reuse `idempotencyKey`.
6. **Terminal success:** Once status is `SENT`, no later claim is allowed.
7. **External call boundary:** No OneSignal HTTP call happens while a database transaction holds a lock.

### Three different identities

| Identity | Lifetime | Role |
|---|---|---|
| `ReviewReminder.id` | Whole database row | Which daily reminder is this? |
| `claimToken` | One processing attempt | Which worker is permitted to finish it? |
| `idempotencyKey` | All attempts of one logical send | Should OneSignal treat this retry as the same message? |

They are deliberately **not interchangeable**.

---

## 4. Recommended file organization

These paths are the structure used in our handoff and its planned extensions:

```text
src/
  lib/
    prisma.ts
  features/
    review/
      notifications/
        getUsersWithDueReviews.ts
        createReminder.ts
        claimReminder.ts
        finishReminder.ts
        sendReviewReminder.ts
        sendDueReviewReminders.ts
scripts/
  run-due-review-reminders.ts
```

**Why split these files?** Each helper answers one precise question and can be tested separately. The orchestrator keeps the *order of operations* visible. A single 400-line function would hide responsibilities and make failure isolation harder.

All import paths below use the handoff's `.js` extension convention for TypeScript ESM. Adapt to actual generated-client imports and relation names; do not create a second Prisma client just for notifications.

---

## 5. Function 1 — `getUsersWithDueReviews()`

### Goal

Turn **due question records** into one item per **user** with a count. This is the scheduled worker's starting set.

**Trigger:** The orchestrator calls it when an hourly run begins after the delivery threshold.

**Input:** `now: Date`  
**Output:** `[{ userId, dueCount }]`  
**Side effects:** Database **read only**.

### Reference code

```ts
// src/features/review/notifications/getUsersWithDueReviews.ts
import { prisma } from "../../../lib/prisma.js";

export type DueUser = {
  userId: string;
  dueCount: number;
};

export async function getUsersWithDueReviews(now: Date): Promise<DueUser[]> {
  if (!(now instanceof Date) || Number.isNaN(now.getTime())) {
    throw new Error("Invalid current time");
  }

  const dueSchedules = await prisma.reviewSchedule.findMany({
    where: {
      nextReviewAt: { lte: now },
    },
    select: {
      reviewQuestion: {
        select: {
          knowledgeGap: {
            select: {
              explanation: {
                select: { userId: true },
              },
            },
          },
        },
      },
    },
  });

  const countByUser = new Map<string, number>();

  for (const schedule of dueSchedules) {
    const userId =
      schedule.reviewQuestion.knowledgeGap.explanation.userId;

    countByUser.set(userId, (countByUser.get(userId) ?? 0) + 1);
  }

  return [...countByUser].map(([userId, dueCount]) => ({
    userId,
    dueCount,
  }));
}
```

> **Schema compatibility note:** The relation properties `reviewQuestion`, `knowledgeGap`, and `explanation`, and the scalar `nextReviewAt`, reflect the relationship described in the handoff. Confirm the actual Prisma relation field names before using this exact query. The underlying idea and grouping algorithm are independent of those names. Your existing function may already use a different, tested query—keep it if correct.

### Example trace

| Question | Owner | Next review time | Due now? |
|---|---|---|---|
| Q1 | Takaki | 09:00 UTC | Yes |
| Q2 | Takaki | 13:00 UTC | Yes |
| Q3 | Kazi | 14:00 UTC | Yes |
| Q4 | Takaki | Tomorrow | No |

Result:

```ts
[
  { userId: "takaki-user-id", dueCount: 2 },
  { userId: "kazi-user-id", dueCount: 1 },
]
```

### Under the hood

Prisma translates relational traversal into SQL reads. PostgreSQL filters schedules using `nextReviewAt <= now` and follows foreign-key relationships. JavaScript then groups the returned owners in memory. This is easy to understand and suitable for a small hackathon dataset. For a large production database, perform aggregation in SQL with an appropriate index and paginate/batch results to avoid fetching all due rows into memory.

---

## 6. Function 2 — `createReminder()`

### Goal

Ensure a durable daily notification record exists, or return the existing record without resetting its state.

**Trigger:** The orchestrator calls it **for each user found by Function 1**. It is **not** called from answer submission.

**Input:** `userId`, `dueCount`, `now`  
**Output:** The reminder database row  
**Side effects:** May create **one** row.

### Reference code

```ts
// src/features/review/notifications/createReminder.ts
import { prisma } from "../../../lib/prisma.js";

export async function createReminder(
  userId: string,
  dueCount: number,
  now: Date,
) {
  if (!userId.trim()) throw new Error("User ID is required");

  if (!Number.isInteger(dueCount) || dueCount <= 0) {
    throw new Error("Due count must be a positive integer");
  }

  if (!(now instanceof Date) || Number.isNaN(now.getTime())) {
    throw new Error("Now must be a valid date");
  }

  const reminderDate = new Date(
    Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), now.getUTCDate()),
  );

  try {
    return await prisma.reviewReminder.upsert({
      where: {
        userId_reminderDate: { userId, reminderDate },
      },
      update: {},
      create: { userId, reminderDate, dueCount },
    });
  } catch (error) {
    // Defensive recovery if competing first-time inserts cause a P2002.
    if (
      typeof error === "object" &&
      error !== null &&
      "code" in error &&
      error.code === "P2002"
    ) {
      const existing = await prisma.reviewReminder.findUnique({
        where: {
          userId_reminderDate: { userId, reminderDate },
        },
      });
      if (existing) return existing;
    }

    throw error;
  }
}
```

### Why `upsert()` and `update: {}`?

Conceptually:

```text
No daily row -> create PENDING row with new idempotencyKey
Daily row exists -> return it unchanged
```

The empty update is intentional. A subsequent hourly run must **not**:

- reset `SENT` to `PENDING`,
- wipe the claim token of a current worker,
- reset `attempts`,
- generate a fresh OneSignal idempotency key, or
- silently overwrite the original `dueCount` snapshot.

The unique constraint is the ultimate protection against duplicate daily rows. The `P2002` branch is defensive; PostgreSQL-native upsert paths often resolve concurrency without surfacing it.

---

## 7. Function 3 — `claimReminder()`

### Goal

Grant **one worker** permission to process a reminder using one atomic, conditional database update.

**Trigger:** The orchestrator calls it immediately after obtaining the daily reminder row.

**Input:** `reminderId`, `now`  
**Output:** A new `claimToken` if successful, otherwise `null`  
**Side effects:** Changes status to `PROCESSING`, increments attempts, establishes a lease.

### Reference code

```ts
// src/features/review/notifications/claimReminder.ts
import { randomUUID } from "node:crypto";
import { prisma } from "../../../lib/prisma.js";

const LEASE_MS = 2 * 60 * 1000;
const RETRY_DELAY_MS = 30 * 60 * 1000;
const MAX_ATTEMPTS = 3;

export async function claimReminder(
  reminderId: string,
  now: Date,
): Promise<string | null> {
  if (!reminderId.trim()) throw new Error("Reminder ID is required");

  if (!(now instanceof Date) || Number.isNaN(now.getTime())) {
    throw new Error("Invalid claim time");
  }

  const claimToken = randomUUID();
  const leaseExpiresAt = new Date(now.getTime() + LEASE_MS);
  const retryBefore = new Date(now.getTime() - RETRY_DELAY_MS);

  const result = await prisma.reviewReminder.updateMany({
    where: {
      id: reminderId,
      attempts: { lt: MAX_ATTEMPTS },
      OR: [
        { status: "PENDING" },
        {
          status: "FAILED",
          updatedAt: { lte: retryBefore },
        },
        {
          status: "PROCESSING",
          leaseExpiresAt: { lt: now },
        },
      ],
    },
    data: {
      status: "PROCESSING",
      claimToken,
      leaseExpiresAt,
      attempts: { increment: 1 },
      lastError: null,
    },
  });

  return result.count === 1 ? claimToken : null;
}
```

### Why `updateMany()` for one row?

Prisma `updateMany()` supports arbitrary conditional filters and returns `{ count }`. We supply a **unique ID**, so at most one row qualifies. `count === 1` means this request successfully changed that row; `count === 0` means the reminder was unavailable (already sent, active lease, cooldown, max attempts, or nonexistent). `count === 0` is a legitimate **skip**, not automatically an exception.

### Conceptual SQL

The exact SQL generated by Prisma may differ, but its key operation is approximately:

```sql
UPDATE "ReviewReminder"
SET
  "status" = 'PROCESSING',
  "claimToken" = $token,
  "leaseExpiresAt" = $lease_end,
  "attempts" = "attempts" + 1,
  "lastError" = NULL,
  "updatedAt" = $updated_time
WHERE "id" = $reminder_id
  AND "attempts" < 3
  AND (
    "status" = 'PENDING'
    OR ("status" = 'FAILED' AND "updatedAt" <= $retry_before)
    OR ("status" = 'PROCESSING' AND "leaseExpiresAt" < $now)
  );
```

### Two workers, one row: execution trace

```text
Initial database: status=PENDING, attempts=0

Worker A issues conditional UPDATE
Worker B issues same conditional UPDATE

PostgreSQL: A gets the row lock
  A rechecks/matches WHERE, writes PROCESSING, attempts=1, commits
  A receives count=1, gets token A

PostgreSQL: B waits if necessary, then sees the updated row
  B's WHERE no longer matches (status is PROCESSING, lease not expired)
  B receives count=0, gets null

Worker A continues to OneSignal
Worker B must skip
```

PostgreSQL coordinates concurrent row updates; Prisma simply submits the query. A `findUnique()` followed by a separate unconditional `update()` would be vulnerable to a race between the operations.

### Why an expiring lease?

Without a lease, a worker killed after claiming would leave a reminder stuck in `PROCESSING` forever. The lease permits a **new** worker to reclaim it after two minutes. For this policy, configure the OneSignal HTTP timeout to be comfortably shorter than the two-minute lease. A lease is not a guarantee that a slow old worker has stopped executing.

### Why attempt count is incremented in SQL

`attempts: { increment: 1 }` instructs the database to increment the stored value. It avoids a separate read of the old count followed by a potentially stale write.

---

## 8. Function 4 — `sendReviewReminder()`

### Goal

Convert one reminder into a OneSignal REST request addressed to the correct authenticated user. This function only speaks HTTP; it does **not** write `ReviewReminder` state.

**Trigger:** The orchestrator calls it **only when `claimReminder()` returns a token**.

**Input:** `userId`, `dueCount`, `idempotencyKey`  
**Output:** OneSignal notification ID  
**Side effects:** External HTTP request; may send a push notification.

### Reference code

The existing sender was already implemented and mock-tested. This complete reference uses its documented interface:

```ts
// src/features/review/notifications/sendReviewReminder.ts
export async function sendReviewReminder(
  userId: string,
  dueCount: number,
  idempotencyKey: string,
): Promise<string> {
  if (!userId.trim()) throw new Error("User ID is required");
  if (!Number.isInteger(dueCount) || dueCount <= 0) {
    throw new Error("Due count must be positive");
  }

  const uuidPattern =
    /^[0-9a-f]{8}-[0-9a-f]{4}-[1-8][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;
  if (!uuidPattern.test(idempotencyKey)) {
    throw new Error("Idempotency key must be a UUID");
  }

  const appId = process.env.ONESIGNAL_APP_ID;
  const apiKey = process.env.ONESIGNAL_REST_API_KEY;
  if (!appId || !apiKey) {
    throw new Error("OneSignal credentials are missing");
  }

  const response = await fetch("https://api.onesignal.com/notifications", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Key ${apiKey}`,
    },
    signal: AbortSignal.timeout(15_000),
    body: JSON.stringify({
      app_id: appId,
      idempotency_key: idempotencyKey,
      include_aliases: { external_id: [userId] },
      target_channel: "push",
      headings: { en: "Time to review" },
      contents: {
        en: `You have ${dueCount} questions ready to review.`,
      },
    }),
  });

  if (!response.ok) {
    throw new Error(`OneSignal HTTP ${response.status}`);
  }

  const body: unknown = await response.json().catch(() => null);
  const id =
    body && typeof body === "object" && "id" in body
      ? body.id
      : undefined;

  if (typeof id !== "string" || !id.trim()) {
    throw new Error("OneSignal did not return a notification ID");
  }

  return id;
}
```

> Confirm environment variable names with the existing `.env.example`. The example names above are illustrative; do not overwrite a working, tested implementation merely to match them.

### HTTP exchange

```http
POST /notifications HTTP/1.1
Host: api.onesignal.com
Authorization: Key [secret]
Content-Type: application/json

{
  "app_id": "your-onesignal-app-id",
  "idempotency_key": "9fd01a31-30e0-49e1-9a37-8e758828221e",
  "include_aliases": { "external_id": ["user_123"] },
  "target_channel": "push",
  "headings": { "en": "Time to review" },
  "contents": { "en": "You have 3 questions ready to review." }
}
```

### What happens after the HTTP request?

1. Bun's `fetch()` uses the network stack to send an HTTPS request to OneSignal.
2. OneSignal validates the app, API key, audience, payload, and idempotency key.
3. If accepted with a notification `id`, OneSignal has **created/accepted** the message.
4. OneSignal forwards push through Apple Push Notification service (APNs) and/or Firebase Cloud Messaging (FCM), depending on the subscribed devices.
5. The phone's OS controls actual presentation; notification permissions, connectivity, and subscription state matter.

**Important:** HTTP 200 plus OneSignal `id` means provider **acceptance**, **not guaranteed receipt on the phone**. An HTTP 200 without `id` may mean no valid subscribed recipient; we treat that as a failure in this MVP so it is visible.

### Why stable idempotency matters

The worker can send a request, but the response can be lost. It cannot tell whether OneSignal accepted it. On retry, reuse the **same `idempotencyKey` from the database row**, not a new UUID. OneSignal documents a **30-day** retention period for notification idempotency keys. After the window, exactly-once behavior is no longer assured. Never rely on this as an indefinite guarantee.

---

## 9. Function 5 — `markReminderSent()` and `markReminderFailed()`

### Goal

Record the outcome, **but only if the caller still owns the claim**.

**Trigger:** The orchestrator calls one completion function after the OneSignal request resolves or fails.

### Reference code

```ts
// src/features/review/notifications/finishReminder.ts
import { prisma } from "../../../lib/prisma.js";

export async function markReminderSent(
  reminderId: string,
  claimToken: string,
  onesignalId: string,
  now: Date,
): Promise<boolean> {
  if (!reminderId.trim() || !claimToken.trim() || !onesignalId.trim()) {
    throw new Error("Reminder ID, claim token, and OneSignal ID required");
  }
  if (!(now instanceof Date) || Number.isNaN(now.getTime())) {
    throw new Error("Invalid time");
  }

  const result = await prisma.reviewReminder.updateMany({
    where: {
      id: reminderId,
      status: "PROCESSING",
      claimToken,
    },
    data: {
      status: "SENT",
      onesignalId,
      sentAt: now,
      lastError: null,
      claimToken: null,
      leaseExpiresAt: null,
    },
  });

  return result.count === 1;
}

export async function markReminderFailed(
  reminderId: string,
  claimToken: string,
  errorMessage: string,
  now: Date,
): Promise<boolean> {
  if (!reminderId.trim() || !claimToken.trim()) {
    throw new Error("Reminder ID and claim token required");
  }
  if (!(now instanceof Date) || Number.isNaN(now.getTime())) {
    throw new Error("Invalid time");
  }

  const result = await prisma.reviewReminder.updateMany({
    where: {
      id: reminderId,
      status: "PROCESSING",
      claimToken,
    },
    data: {
      status: "FAILED",
      lastError: errorMessage.slice(0, 2_000),
      claimToken: null,
      leaseExpiresAt: null,
      updatedAt: now,
    },
  });

  return result.count === 1;
}
```

> Production hardening: sanitize logged errors and decide a consistent policy for non-retryable 4xx errors. `markReminderFailed()` explicitly sets `updatedAt` to the injected clock value, making the 30-minute cooldown deterministic in tests. In production, synchronize worker clocks; a database-time policy is another option when clock skew matters.

### The stale-worker problem

```text
12:00 Worker A claims, token=A, lease ends at 12:02
12:03 Worker B reclaims, token=B
12:04 Worker A's old HTTP operation returns success
12:04 Worker A attempts markReminderSent(id, A, ...)
      UPDATE ... WHERE claimToken='A' -> 0 rows
      A cannot overwrite the newer claim
12:04 Worker B later finishes with token=B -> 1 row
```

The token acts as a *fencing value* for changes to this database row. It does not physically terminate Worker A or stop Worker A from contacting OneSignal. For that reason we also have the **separate OneSignal idempotency key**.

### Why no transaction around `fetch()`?

A SQL transaction holding a row lock during a network call could block other workers for seconds or minutes. We instead make three short durable transitions:

```text
Atomic DB claim -> HTTP request -> Atomic DB completion
```

This is more available but introduces the well-known distributed-systems problem: the external request and our database update **cannot be made one ordinary ACID transaction**. Persisted idempotency, retries, and explicit states handle that gap.

---

## 10. Function 6 — `sendDueReviewReminders()` (the orchestrator)

### Goal

Make the **whole sequence** happen in the correct order. If one user's notification fails, keep processing the remaining users.

**Trigger:** The scheduled entry script calls this function.  
**Input:** Optional dry-run flag, clock, and injected collaborators for tests.  
**Output:** Summary of the run.  
**Side effects:** Only in live mode—database mutations and OneSignal calls.

### Reference code

```ts
// src/features/review/notifications/sendDueReviewReminders.ts
import { getUsersWithDueReviews } from "./getUsersWithDueReviews.js";
import { createReminder } from "./createReminder.js";
import { claimReminder } from "./claimReminder.js";
import { sendReviewReminder } from "./sendReviewReminder.js";
import {
  markReminderSent,
  markReminderFailed,
} from "./finishReminder.js";

const realDeps = {
  getUsersWithDueReviews,
  createReminder,
  claimReminder,
  sendReviewReminder,
  markReminderSent,
  markReminderFailed,
};

type Deps = typeof realDeps;

export type ReminderRunOptions = {
  dryRun?: boolean;
  now?: () => Date;
  deps?: Partial<Deps>;
};

function safeError(error: unknown): string {
  // Avoid logging full HTTP headers or secrets from unknown error objects.
  return error instanceof Error ? error.message : "Unknown reminder error";
}

export async function sendDueReviewReminders(
  options: ReminderRunOptions = {},
) {
  const deps: Deps = { ...realDeps, ...options.deps };
  const clock = options.now ?? (() => new Date());
  const dryRun = options.dryRun ?? false;

  const users = await deps.getUsersWithDueReviews(clock());

  const summary = {
    candidates: users.length,
    claimed: 0,
    sentRecorded: 0,
    skipped: 0,
    failed: 0,
    dryRun,
  };

  for (const { userId, dueCount } of users) {
    // Important: dry-run does NOT mutate reminder rows or send HTTP.
    if (dryRun) {
      console.info("[DRY RUN] due-review reminder", { userId, dueCount });
      continue;
    }

    try {
      const reminder = await deps.createReminder(userId, dueCount, clock());
      const token = await deps.claimReminder(reminder.id, clock());

      if (token === null) {
        summary.skipped++;
        continue;
      }

      summary.claimed++;

      try {
        // Use the persisted snapshot and persisted idempotency key.
        const notificationId = await deps.sendReviewReminder(
          reminder.userId,
          reminder.dueCount,
          reminder.idempotencyKey,
        );

        const recorded = await deps.markReminderSent(
          reminder.id,
          token,
          notificationId,
          clock(),
        );

        if (recorded) {
          summary.sentRecorded++;
        } else {
          // A stale worker may have lost its claim in the meantime.
          console.warn("Reminder completion token no longer current", {
            reminderId: reminder.id,
          });
          summary.skipped++;
        }
      } catch (sendOrCompletionError) {
        try {
          const recorded = await deps.markReminderFailed(
            reminder.id,
            token,
            safeError(sendOrCompletionError),
            clock(),
          );

          if (!recorded) {
            console.warn("Failed to record failure: stale claim", {
              reminderId: reminder.id,
            });
          }
        } catch (databaseError) {
          // Leave the PROCESSING lease to expire if the database is unavailable.
          console.error("Unable to persist reminder failure", {
            reminderId: reminder.id,
            error: safeError(databaseError),
          });
        }

        summary.failed++;
        console.error("Reminder sending/completion failed", {
          reminderId: reminder.id,
          error: safeError(sendOrCompletionError),
        });
      }
    } catch (setupOrClaimError) {
      // Do not abort the whole batch because of one user's row.
      summary.failed++;
      console.error("Could not prepare/claim reminder", {
        userId,
        error: safeError(setupOrClaimError),
      });
    }
  }

  return summary;
}
```

### Why inject `deps` and `now`?

**Dependency injection** here is simply passing alternate functions to a function. In tests, replace `sendReviewReminder` with a fake returning a fixed ID, so **no real push** is sent. Replace `now()` with a fixed clock to test exact retry boundaries. The production defaults still call real code.

### One important subtlety

Suppose `sendReviewReminder()` succeeds, but `markReminderSent()` encounters a transient database error. The outer inner `catch` attempts to mark `FAILED`. A later retry uses the **same** OneSignal key, avoiding a new logical provider request during its retention period. If even failure persistence fails, the row remains `PROCESSING` and becomes eligible after its lease expires.

The `sentRecorded` metric counts successfully persisted `SENT` states, **not proven phone deliveries**.

### MVP simplification and known limitation

This orchestrator begins each hourly run by scanning **currently due questions**. It therefore retries existing reminders only for users still returned by that scan. If a previously failed user's questions stop being due, the failed reminder may remain unprocessed. That is often acceptable for a reminder—there is no point notifying them about work already completed—but it should be understood. A future durable queue can scan eligible `ReviewReminder` rows separately, and recheck due counts before sending.

---

## 11. Function 7 — the scheduled entry point

### Goal

Start a worker **without** an incoming HTTP request, enforce the UTC delivery window, and exit with an observable status.

### Reference code

```ts
// scripts/run-due-review-reminders.ts
import { prisma } from "../src/lib/prisma.js";
import { sendDueReviewReminders } from
  "../src/features/review/notifications/sendDueReviewReminders.js";

async function main() {
  const now = new Date();

  // 16:00 UTC or later. Early scheduler runs exit without doing work.
  if (now.getUTCHours() < 16) {
    console.info("Reminder window not open yet", {
      timestamp: now.toISOString(),
    });
    return;
  }

  // Safe default: real delivery requires an explicit "false".
  const dryRun = process.env.NOTIFICATION_DRY_RUN !== "false";

  const summary = await sendDueReviewReminders({ dryRun });
  console.info("Due review reminder run completed", summary);

  if (summary.failed > 0) {
    process.exitCode = 1; // Visible to the scheduler / monitoring system.
  }
}

try {
  await main();
} catch (error) {
  console.error("Reminder job failed", error);
  process.exitCode = 1;
} finally {
  await prisma.$disconnect();
}
```

> **Operational consideration:** A nonzero exit on *any* per-user failure alerts operators, but may also make scheduled-job dashboards appear noisy during transient push failures. For this MVP it is a reasonable, explicit decision. Retries remain controlled by rows and cooldowns, not by a process-level tight retry loop.

### How to schedule it

Any **trusted** scheduler that invokes the Bun script hourly is sufficient: deployment-platform Cron, a VM cron daemon, or a GitHub Actions scheduled workflow. The script itself enforces the `>= 16 UTC` condition.

Conceptual cron expression:

```cron
0 * * * *  # once per hour, at minute 00
```

For a shell-based deployment, the essential operation is:

```bash
bun scripts/run-due-review-reminders.ts
```

The scheduler must provide the same secure database connectivity and OneSignal environment configuration as the deployed backend. Do not expose those secrets to the mobile client or commit them to Git. Run Prisma client generation as required by the existing project build/deployment process.

**Why a separate script instead of an Express route?** We need scheduled service-to-service execution with privileged access. A public endpoint would introduce an unnecessary authorization and abuse surface. Express continues serving student requests independently.

---

## 12. Actual end-to-end example — one UTC day

Imagine Takaki has three review schedules due by October 26 at 16:00 UTC.

| UTC time | Event | Database / external result |
|---|---|---|
| Previous day | Student submitted an answer | Review service stored `nextReviewAt` |
| 16:00 | Scheduler starts Bun script | Independent background process begins |
| 16:00:01 | `getUsersWithDueReviews()` | Returns `{userId: Takaki, dueCount: 3}` |
| 16:00:01 | `createReminder()` | Inserts one `PENDING` row for Oct 26 |
| 16:00:01 | `claimReminder()` | Updates to `PROCESSING`, `attempts=1`, sets token+lease |
| 16:00:02 | `sendReviewReminder()` | HTTPS POST with **persisted** idempotency key |
| 16:00:03 | OneSignal responds with ID | Provider accepted notification |
| 16:00:03 | `markReminderSent()` | Status `SENT`, stores ID and `sentAt` |
| 17:00 | Scheduler runs again | Same daily row returned; claim fails because `SENT` |
| Next UTC day | If still due | **New** daily reminder row can be created |

### Failure trace: OneSignal returns HTTP 503

```text
16:00:02  Attempt 1 claimed, attempts=1
16:00:03  HTTP 503; mark FAILED; updatedAt=16:00:03
16:10     If rerun, claim not eligible: cooldown < 30 min
17:00     Attempt 2 claimed, attempts=2, NEW claimToken
17:00     HTTP request uses SAME idempotencyKey as attempt 1
17:00     OneSignal accepts; mark SENT
```

### Crash trace: worker dies after claiming

```text
16:00  Worker A claims; leaseExpiresAt=16:02
16:01  Worker A process crashes; no completion update
16:02  Lease is now expired (strict '<' means after timestamp)
17:00  Next hourly job reclaims the row; attempts increases
17:00  Worker B sends using original idempotencyKey
17:00  Worker B records SENT if it still owns the claim
```

### The important limitation: no exactly-once guarantee

At the application/database level, the unique row prevents creating duplicate **daily reminder records**. Conditional claims prevent **simultaneous current claims**. OneSignal idempotency reduces duplicate **provider-side sends** within its documented retention period. None of these can absolutely guarantee that a phone displays exactly one notification under arbitrary failures, device behavior, or a retry after the provider's retention window.

The realistic guarantee is: **bounded, recoverable, best-effort notification processing with duplicate protection**, not mathematical exactly-once delivery.

---

## 13. React Native / Expo: completing the last mile

Even perfect backend code cannot notify a phone that has not registered with OneSignal.

The mobile teammate must:

1. Configure the OneSignal application and platform push credentials (APNs for iOS, FCM for Android).
2. Integrate the official OneSignal React Native SDK in a build environment that supports its native modules (check the current Expo integration instructions).
3. Initialize the SDK with the **public OneSignal App ID**.
4. Ask for push-notification permission at an appropriate moment, and handle denial gracefully.
5. After Clerk sign-in or restored authenticated session, call `OneSignal.login(appUserId)` so the SDK's `external_id` matches exactly the backend `User.id` sent in `include_aliases.external_id`.
6. On logout or account switch, update the OneSignal identity (`logout()` / `login()` as appropriate).
7. Handle notification taps to navigate to the review screen.
8. Validate on a real opted-in test device.

Conceptual React Native integration (adapt imports/Expo config to current SDK):

```ts
// Pseudocode around the authenticated application lifecycle.
import { OneSignal } from "react-native-onesignal";

OneSignal.initialize(PUBLIC_ONESIGNAL_APP_ID);

// Only after the app knows the authenticated user identity:
OneSignal.login(appUserId); // MUST match backend User.id

// When user chooses to opt in (usually after explanation/UI):
await OneSignal.Notifications.requestPermission(false);

// On sign-out:
OneSignal.logout();
```

Do not send the **OneSignal REST API key** to React Native. Only the server uses it.

**Identity pitfall:** If the database's `User.id` is a generated internal UUID but the mobile SDK logs in with a Clerk `user_...` ID, alias targeting fails. Define and verify one canonical identifier mapping. The code above uses `appUserId`, meaning the identifier actually persisted in our User table.

---

## 14. Testing strategy — validate each boundary

### A. Safe testing rules

- Use a dedicated test database when possible.
- If temporarily testing in shared Supabase PostgreSQL, insert **uniquely named test users and records** and delete **only your own fixture rows**. Never run unscoped `deleteMany()`, `TRUNCATE`, `migrate reset`, or schema resets.
- Mock OneSignal `fetch()` in backend tests. **Do not** contact the real provider from automated integration tests.
- Keep the scheduled worker in `NOTIFICATION_DRY_RUN=true` until the real device test is planned.
- Test UTC boundaries with fixed timestamps, not your laptop's local timezone.
- Keep **actual tests** distinct from *hypothetical expected outcomes* in reports.

### B. Database test matrix

| Scenario | Expected result |
|---|---|
| No daily reminder exists | `createReminder()` creates `PENDING`, attempts 0 |
| Row already exists today | Returns exact existing row; key/status not reset |
| Two first-time creates | Only one `(userId, date)` row persists |
| `PENDING` claim | Returns token, status `PROCESSING`, attempts 1 |
| Two concurrent claims | Exactly one non-null token |
| Active `PROCESSING` lease | Returns `null` |
| Expired `PROCESSING` lease | New token and incremented attempts |
| `FAILED`, cooldown not elapsed | Returns `null` |
| `FAILED`, cooldown elapsed | Succeeds if attempts < 3 |
| Any row with attempts 3 | Returns `null` |
| `SENT` claim | Returns `null` |
| Finish with wrong/old token | No update (`false`) |
| Finish with correct token | Status updated, token/lease cleared |
| Timeout after provider acceptance | Retry reuses stored idempotency key |
| Dry run | No inserts, claims, completion updates, or network requests |
| User A due, User B not due | Only A appears in due scan |
| One user's send fails | Orchestrator continues processing next user |

### C. Concrete concurrency test shape (Bun)

The helper `makeReminderFixture()` must be implemented using **your actual User schema** and a safe test user; avoid inventing a production user ID.

```ts
import { test, expect } from "bun:test";
import { prisma } from "../src/lib/prisma.js";
import { claimReminder } from
  "../src/features/review/notifications/claimReminder.js";
import { makeReminderFixture } from "./helpers/reminderFixture.js";

test("two competing claims produce exactly one winner", async () => {
  const fixture = await makeReminderFixture({
    status: "PENDING",
    attempts: 0,
  });

  try {
    const now = new Date("2026-10-26T16:00:00.000Z");
    const claims = await Promise.all([
      claimReminder(fixture.reminderId, now),
      claimReminder(fixture.reminderId, now),
    ]);

    expect(claims.filter((token) => token !== null)).toHaveLength(1);

    const stored = await prisma.reviewReminder.findUniqueOrThrow({
      where: { id: fixture.reminderId },
    });

    expect(stored.status).toBe("PROCESSING");
    expect(stored.attempts).toBe(1);
    expect(stored.claimToken).toBe(claims.find(Boolean));
  } finally {
    await fixture.cleanup(); // Delete only rows created by this fixture.
  }
});
```

**What the test proves:** Two JavaScript promises execute competing **database statements**. PostgreSQL—not an in-process mutex—ensures a single conditional transition. To test truly separate processes or hosts, run the workers in distinct Bun processes against the same isolated database.

### D. OneSignal sender mock test

The existing implementation reportedly already passed similar tests. A mock should capture the request and assert:

```ts
const body = JSON.parse(String(requestInit.body));

expect(body.include_aliases.external_id).toEqual([userId]);
expect(body.target_channel).toBe("push");
expect(body.idempotency_key).toBe(idempotencyKey);
expect(requestInit.headers).toMatchObject({
  Authorization: `Key ${apiKey}`,
});
```

Also test non-2xx responses, timeouts, missing credentials, invalid UUID, and success responses without `id`.

### E. Fake-sender orchestration test

Use injected dependencies to make the orchestration deterministic:

```ts
let calls = 0;

const fakeSend = async (
  _userId: string,
  _dueCount: number,
  _key: string,
): Promise<string> => {
  calls++;
  return "fake-notification-id";
};

const result = await sendDueReviewReminders({
  now: () => new Date("2026-10-26T16:00:00.000Z"),
  deps: { sendReviewReminder: fakeSend },
});

// In a fixture containing one newly due, claimable user:
// expect(calls).toBe(1);
// expect(result.sentRecorded).toBe(1);
```

The fake proves the control flow without reaching OneSignal. If the other dependencies are real Prisma functions, it is an **integration test** and still needs isolated database fixtures.

---

## 15. Deployment and operational checklist

### Required environment and permissions

The precise names depend on your existing configuration; conceptually:

```dotenv
# Server-side only — never put this in the mobile bundle
DATABASE_URL=...                 # existing Prisma database connection
ONESIGNAL_APP_ID=...             # OneSignal app identifier
ONESIGNAL_REST_API_KEY=...       # secret REST API key
NOTIFICATION_DRY_RUN=true       # default during development
```

Remember that Prisma 7 in this repository uses a custom `prisma7.config.ts`; use its existing commands and database wiring rather than assuming an older Prisma CLI shape.

### Launch checklist

- [ ] Confirm the `ReviewReminder` migration matches existing shared PostgreSQL history.
- [ ] Confirm `User.id` matches OneSignal SDK `external_id` after sign-in.
- [ ] Confirm `getUsersWithDueReviews()` query and ownership mapping with actual models.
- [ ] Test `createReminder()` duplicate behavior.
- [ ] Test `claimReminder()` with simultaneous processes.
- [ ] Test token-guarded finish operations.
- [ ] Test timeouts, provider rejection, cooldown, max attempts, and crash recovery.
- [ ] Ensure sender timeout is shorter than the two-minute lease.
- [ ] Run scheduler with `NOTIFICATION_DRY_RUN=true`; verify **zero writes**.
- [ ] Log run counts and failures without printing API keys or private response headers.
- [ ] Verify mobile OneSignal registration and explicit push permission on a real test device.
- [ ] Enable **live mode** only for a controlled first delivery.
- [ ] Check OneSignal returned ID, database `SENT`, and device notification separately.
- [ ] Configure alerting/review of persistent `FAILED` and max-attempt rows.

### Monitor these signals

- Job started versus job completed; last successful run.
- Number of due users scanned.
- Number of successfully claimed reminders.
- `SENT`, `FAILED`, and `PROCESSING` counts.
- Rows with expired leases or attempts >= 3.
- Provider HTTP errors and timeouts (sanitized).
- Device-level push subscription and delivery indicators, where available.

### Security considerations

- Keep OneSignal REST credentials and Supabase connection credentials only on trusted backend infrastructure.
- The notification job runs with privileged database access; do **not** create a public `/send-all-reminders` endpoint.
- The mobile app associates the device with the **authenticated** user's identifier; do not trust a user ID supplied by an arbitrary client for targeting.
- Respect user consent, opt-out, and platform permission requirements; a production system should store notification preferences.
- Avoid putting sensitive knowledge-gap content in lock-screen notification text. The MVP message only contains a due count.

---

## 16. Key design decisions and alternatives

| Decision | Why we chose it for MVP | Alternative / when to change |
|---|---|---|
| Database row per user per UTC day | Simple duplicate protection | Per-user local day with timezone preferences |
| PostgreSQL conditional `UPDATE` claim | Cross-process atomic coordination | Full queue service when throughput and priorities grow |
| Lease + token | Recover crashes; prevent stale DB completions | Renewal heartbeat for long tasks |
| Three claims + 30-minute delay | Simple bounded retry policy | Exponential backoff and error classification |
| OneSignal idempotency key persisted | Retry ambiguous network responses safely | Provider-specific delivery status reconciliation |
| Hourly external scheduler | No always-on custom job daemon needed | Event queue / managed scheduled tasks |
| Sequential per-user loop | Easy to reason about and safe for small MVP | Bounded concurrency with rate limiting for scale |
| UTC date and 16:00 UTC send threshold | Minimal timezone complexity | User local notification windows |
| Direct query for due schedules | Straightforward for small volume | SQL aggregation, batching, and proper indexes |

### Improvements worth making later, not prerequisites for MVP

1. **User preferences:** opt-in/out, quiet hours, per-user timezone, daily notification window.
2. **Retryable versus permanent errors:** do not spend all retry attempts on known-invalid credentials or unsubscribed recipients.
3. **Separate pending-reminder sweep:** retry rows even if due-review aggregation changes; revalidate freshness before sending.
4. **Scalability:** paginate due users, avoid unbounded memory growth, use worker concurrency limits.
5. **Visibility:** structured logs, metrics, and dashboards; operator actions for permanently failed reminders.
6. **Delivery reconciliation:** provider message analytics rather than equating accepted requests with delivered pushes.
7. **Graceful process shutdown:** finish work or let leases expire safely on deployment termination.

---

## 17. Implementation order from the current stopping point

**Do not restart the whole backend.** Continue from the actual handoff:

1. **`claimReminder.ts`** — Implement exactly one atomic conditional claim; test concurrency.
2. **`finishReminder.ts`** — Implement token-guarded `markReminderSent()` and `markReminderFailed()`; test stale tokens.
3. **`sendDueReviewReminders.ts`** — Wire helpers; use a fake OneSignal sender; test failure isolation and dry-run behavior.
4. **`scripts/run-due-review-reminders.ts`** — Enforce 16:00 UTC boundary and safe dry-run default.
5. **Scheduler deployment** — Set hourly external invocation, secrets, logs, and monitoring.
6. **Mobile OneSignal integration** — Coordinate with the Expo teammate to match authenticated user identity and get subscription permission.
7. **Final smoke test** — Dedicated opted-in test device, actual OneSignal ID, persisted `SENT` state, observed phone notification.

### Five questions to check whether you really understand the design

1. Why can `ReviewSchedule` not simply replace `ReviewReminder`?
2. What is unsafe about `findUnique()` followed by an unconditional `update()`?
3. If a worker dies after `claimReminder()`, what exact event makes the reminder eligible again?
4. If a timed-out HTTP request was actually accepted, what prevents a retry from creating a second logical OneSignal message?
5. Why must `markReminderSent()` verify the **current** claim token even if the HTTP request succeeded?

If you can reconstruct the answers from the database and process behavior rather than memorizing the code, you understand the core backend pattern.

---

## 18. Official references

These sources were checked when drafting this guide. They provide the authoritative API behavior; the code architecture and tradeoffs above are our design decisions.

- [Prisma ORM v7 — CRUD, `updateMany()`, upsert, atomic number operations](https://www.prisma.io/docs/orm/v7/prisma-client/queries/crud)
- [Prisma ORM v7 — Transactions](https://www.prisma.io/docs/orm/v7/prisma-client/queries/transactions)
- [PostgreSQL — Transaction isolation and concurrent UPDATE behavior](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL — UPDATE command and returned row count](https://www.postgresql.org/docs/current/sql-update.html)
- [OneSignal — Sending messages with the API](https://documentation.onesignal.com/reference/create-message)
- [OneSignal — Idempotent API requests (30-day notification keys)](https://documentation.onesignal.com/reference/idempotent-notification-requests)
- [OneSignal — Mobile SDK reference (`login`, subscriptions, permissions)](https://documentation.onesignal.com/docs/en/mobile-sdk-reference)
- [OneSignal — Rate limits and error handling](https://documentation.onesignal.com/reference/rate-limits)

---

**Final mental model:** `ReviewSchedule` decides **who needs review**; `ReviewReminder` remembers **the daily job's state**; `claimReminder()` chooses **which worker may act**; `sendReviewReminder()` asks **the provider to send**; `finishReminder.ts` records **what happened**; the orchestrator decides **the order**; the scheduler decides **when to start**; the phone can only receive if the mobile SDK linked an actual push subscription to that user.
