## **学ぶConcept**

| Concept                | 学習内容                  |
| ---------------------- | --------------------- |
| Error Classification   | 失敗を意味ごとに分類する          |
| Error Propagation      | Layer間でエラーを伝達する       |
| Error Boundary         | エラー処理を境界に集約する         |
| API Contract           | ClientとServer間の取り決め   |
| HTTP Semantics         | HTTP Statusの正しい意味     |
| Domain Error           | Application固有の失敗を表現する |
| Error Translation      | 内部Errorを外部向けに変換する     |
| Retry Policy           | 再試行の可否を判断する           |
| Information Hiding     | 内部情報や機密情報を隠す          |
| Backward Compatibility | 既存Clientを壊さず変更する      |

## Error Contractとは何か

Error Contractとは、Serverが処理に失敗した際に、どのような情報をClientへ返し、Clientがその情報をどのように解釈するかを定義したAPI Contractである。
BankOSでは従来、多くの異なる障害をHTTP 500と一般的なError Messageに変換していた。しかし、同じHTTP Statusでも、内部で発生した障害の原因、既に適用された変更、適切な復旧方法は異なる。
例えばAccount Commitが成功した後にTransaction Commitが失敗した場合、同期全体は成功していないが、Accountの更新は既に適用されている。

また、DatabaseがCommitした直後にResponseが失われた場合、Serverは処理が失敗したのか、成功したもののResponseだけが失われたのかを判断できない。
そこでBankOSでは、エラー原因を表すcode、復旧方法を表すaction、処理結果を表すoutcome、および各処理の進捗情報を構造化してClientへ返す。

これによってFrontendは、単にエラーを表示するだけでなく、最新データの再取得、再認証、新しい同期、結果不明の警告などを適切に実行できる。
重要なのは、Errorの発生と処理の失敗は必ずしも同じではないということである。

## まず今回のBankOSに関して以下の状況でエラーが起こる可能性がある
```markdown
1. **Authentication**
    ユーザーが誰であるか確認
    Session Missing / Invalid Session / Auth Timeout
    
2. **Request Validation**
    JSON・UUID・Request Bodyの確認
    Invalid JSON / Oversized Body / Missing Field
    
3. **Item & Secret Lookup**
    対象Itemの所有権・Access Token取得
    Not Found / DB Failure / Missing Secret
    
4. **Acquire Lease**
    同期の実行権を獲得
    Busy / Lease Rejected / Lease Unconfirmed
    
5. **Item Recovery Check**
    銀行接続状態を必要に応じて確認
    ITEM_LOGIN_REQUIRED / Invalid Provider Response
    
6. **Fetch Provider Data**
    PlaidからTransactionやAccount情報を取得
    Provider Timeout / API Error / Pagination Limit
    
7. **Account Commit**
    Account情報を原子的に更新
    Fencing Rejection / Commit Rejected / Commit Unknown
    
8. **Transaction Commit**
    TransactionとCursorを原子的に更新
    Commit Admission Failure / Commit Rejected / Commit Unknown
    
9. **Failure Recording / Lease Cleanup**
    必要な場合に失敗を記録し、Leaseを解放
    Recording Failure / Release Failure / Cleanup Timeout
    
10. **HTTP Response**
    結果をFrontendへ返す
    Root Deadline / Lost Response / Network Failure
    
通常の同期処理を基準とした図。refresh-accountsではAccount取得・CommitがTransaction取得より先に行われる。
```

## 下記が今まで実装したBankOSのエラーインスタンス
| Error Class                             | 発生する場所              | 意味                        |
| --------------------------------------- | ------------------- | ------------------------- |
| `DeadlineError`                         | Deadline管理          | 処理時間・処理予算の超過、Pagination異常 |
| `CommitAdmissionError`                  | Commit開始前           | 安全にCommitを開始できない          |
| `RequestBodyError`                      | Request Body読み取り    | 不正なJSON・サイズ超過・中断          |
| `LeaseAcquisitionRejectedError`         | Lease取得             | Lease取得が確実に拒否された          |
| `LeaseAcquisitionUnconfirmedError`      | Lease取得             | Leaseを取得できたか不明            |
| `AccountFencingRejectedError`           | Account Commit      | 古いWorkerなどによる更新が拒否された     |
| `AccountCommitUnconfirmedError`         | Account Commit      | Account更新結果が不明            |
| `SyncCommitUnconfirmedError`            | Transaction Commit  | Transaction更新結果が不明        |
| `DatabaseOutcomeUnconfirmedError`       | DB操作                | DB操作の結果・応答を確定できない         |
| `ItemStillRequiresLoginError`           | Item Recovery Check | 銀行接続の再認証が必要               |
| `SyncFailureError`                      | 同期処理全体              | 元のエラーと同期状況をまとめる           |
| `WebhookVerificationUnavailable`        | Webhook認証           | 署名検証に必要な情報を取得・確認できない      |
| `WebhookVerificationConfigurationError` | Webhook認証           | Server側の設定異常              |
| `WebhookKeyRejected`                    | Webhook認証           | 検証Keyが無効・期限切れ             |

`SyncFailureError`**は独立した障害原因ではなく、他のErrorを追加情報とともに包むためのError Class**



## 実装のしかた
- **Custome Error Classを作成する**
= エラーによってよりスペシフィックなエラーをさくせいすることができる
```typescript
export class DeadlineError extends Error {
  public readonly code: DeadlineCode;

  constructor(code: DeadlineCode) {
    super(code);

    this.code = code;
    this.name = "DeadlineError";
  }
}
```

- **instanceOfによる判断**
```typescript
function inspectError(error: unknown) {
  if (error instanceof DeadlineError) {
    console.log(error.code);
  }
}
```

```typescript
import "server-only";
import { DeadlineError } from "./deadline";
import { SyncFailureError } from "./syncFailureError";
import { SyncCommitUnconfirmedError } from "./db";
import { AccountCommitUnconfirmedError } from "./rpcCommitOutcome";

export type FailureCode =
| "UNAUTHENTICATED"
| "AUTH_UNAVAILABLE"
| "PROVIDER_TIMEOUT"
| "SYNC_OUTCOME_UNCONFIRMED"
| "INTERNAL_ERROR";

export type FailureAction =
| "retry"
| "check_status"
| "reconnect"
| "sign_in"
| "none";

export type FailureOutcome = "not_applied" | "unknown" | "partial";

export type ClassifiedFailure = {
code: FailureCode;
action: FailureAction;
outcome?: FailureOutcome;
};

export function classifySyncFailure(
error: unknown,

): ClassifiedFailure | undefined {
const syncFailure = error instanceof SyncFailureError ? error : undefined;
const originalError =
syncFailure !== undefined ? syncFailure.originalError : error;

const accountStatus = syncFailure?.accountRefreshStatus;
// 1. Commit outcome is unconfirmed.
if (
originalError instanceof SyncCommitUnconfirmedError ||
originalError instanceof AccountCommitUnconfirmedError
) {
return {
code: "SYNC_OUTCOME_UNCONFIRMED",
action: "retry",
outcome: accountStatus === "succeeded" ? "partial" : "unknown",
};
}

// Existing fencing/recovery branches must be preserved.
if (syncFailure?.recordingStatus === "skipped") {
	return undefined;
}

// 2. Provider timeout inside the known sync failure path.
if (
syncFailure !== undefined &&
originalError instanceof DeadlineError &&
originalError.code === "PROVIDER_TIMEOUT"
) {
return {
code: "PROVIDER_TIMEOUT",
action: "retry",
outcome:
accountStatus === "succeeded"
? "partial"
: accountStatus === "unconfirmed"
? "unknown"
: "not_applied",
};
}

// Other errors are not classified yet.
return undefined;
}
```

上記で必要なエラーを分ける

下記がHTTPのreturn typeを作成する
```typescript
import "server-only";
import { NextResponse } from "next/server";
import type {
ClassifiedFailure,
FailureCode,
} from "@/features/plaid/server/failure";

type HttpErrorDefinition = { status: number; message: string };
type LegacyErrorOptions = {
	error: string | { message: string };
	success?: false;
};

const HTTP_ERROR_MAP: Record<FailureCode, HttpErrorDefinition> = {
	UNAUTHENTICATED: { status: 401, message: "Please sign in to continue." },
	AUTH_UNAVAILABLE: {
	  status: 503,
	  message: "Authentication is temporarily unavailable.",
	},
	PROVIDER_TIMEOUT: {
		status: 504,
		message: "The bank data request timed out.",
	},
	SYNC_OUTCOME_UNCONFIRMED: {
		status: 503,
		message:
		  "The sync outcome could not be confirmed. Some changes may already have been saved.",
	},
	INTERNAL_ERROR: { status: 500, message: "An unexpected error occurred." },
};

export function errorResponse(
failure: ClassifiedFailure,
legacy: LegacyErrorOptions,
): NextResponse {
	const definition = HTTP_ERROR_MAP[failure.code];
	
	return NextResponse.json(
		{
			error: legacy.error,
			success: legacy.success,
			code: failure.code,
			message: definition.message,
			action: failure.action,
			outcome: failure.outcome,
			accountRefreshStatus: failure.accountRefreshStatus,
			transactionOutcome: failure.transactionOutcome,
		},
	    { status: definition.status },
	);
}
```

## Authenticationのエラー
supabaseを使用しているので、supabaseのクラス分けを使用して、より細かいauthetication errorにする
```typescript
import "server-only";
import {
isAuthApiError,
isAuthSessionMissingError,
isAuthRetryableFetchError,
} from "@supabase/supabase-js";

import { createClient } from "@/lib/supabase/server";

import { DeadlineError, preparation } from "@/features/plaid/server/deadline";

import type { ClassifiedFailure } from "@/features/plaid/server/failure";

  

type AuthFailureCode =

| "UNAUTHENTICATED"

| "AUTH_UNAVAILABLE"

| "INTERNAL_ERROR";

  

type ClassifiedAuthFailure = ClassifiedFailure & { code: AuthFailureCode };

  

export class ApiAuthError extends Error {

constructor(

public readonly failure: ClassifiedAuthFailure,

cause?: unknown,

) {

super("API authentication failed", { cause });

  

this.name = "ApiAuthError";

}

}

  

const INVALID_SESSION_CODES = new Set<string>([

"bad_jwt",

"session_not_found",

"session_expired",

"refresh_token_not_found",

"user_not_found",

]);

  

export function classifyAuthFailure(error: unknown): ClassifiedAuthFailure {

// 1. No authenticated session.

if (isAuthSessionMissingError(error)) {

return {

code: "UNAUTHENTICATED",

action: "sign_in",

outcome: "not_applied",

};

}

  

// 2. Temporary authentication infrastructure failure.

if (

isAuthRetryableFetchError(error) ||

(error instanceof DeadlineError &&

(error.code === "DATABASE_TIMEOUT" ||

error.code === "SYNC_DEADLINE_EXCEEDED"))

) {

return {

code: "AUTH_UNAVAILABLE",

action: "retry",

outcome: "not_applied",

};

}

  

// 3. Authentication API returned an error.

if (isAuthApiError(error)) {

const { code, status } = error;

  

if (code !== undefined && INVALID_SESSION_CODES.has(code)) {

return {

code: "UNAUTHENTICATED",

action: "sign_in",

outcome: "not_applied",

};

}

  

if (

status === 429 ||

status === 500 ||

status === 502 ||

status === 503 ||

status === 504

) {

return {

code: "AUTH_UNAVAILABLE",

action: "retry",

outcome: "not_applied",

};

}

}

  

// 4. Unexpected or unsupported authentication error.

return { code: "INTERNAL_ERROR", action: "none", outcome: "not_applied" };

}

  

export async function requireApiUser() {

try {

return await preparation(async () => {

const supabase = await createClient();

  

const {

data: { user },

error,

} = await supabase.auth.getUser();

  

if (error) {

throw error;

}

  

if (!user) {

throw new Error("Authentication returned no user");

}

  

return { supabase, user };

});

} catch (error) {

throw new ApiAuthError(classifyAuthFailure(error), error);

}

}
```

これらによって適切なエラーコードとアクションが定義される。
次はこれらのアクションを返すべきところにインサートしていく。
例えば、sync-transactionを実行する際。
```typescript
import { preparation } from "@/features/plaid/server/deadline"
import { createPlaidClient } from "../lib/plaid.helper";
import { getPlaidError, logPlaidError } from "@/features/plaid/server/errors";
import { withPlaidErrorBoundary } from "../lib/error-boundary";
import {
BODY_LIMITS,
readJsonObject,
requestBodyFailure,
} from "../lib/requestBody";
import { NextRequest, NextResponse } from "next/server";
import { syncPlaidItem } from "@/features/plaid/server/syncPlaidItem";
import { createServerRoleClient } from "@/lib/supabase/server-role";
import { SyncFailureError } from "@/features/plaid/server/syncFailureError";
import { ApiAuthError, requireApiUser } from "@/lib/auth/requireApiUser";
import {
classifySyncFailure,
getSyncProgress,
} from "@/features/plaid/server/failure";
import { errorResponse } from "../lib/errorResponse";
import { unstable_rethrow } from "next/navigation";

const plaidClientId = process.env.PLAID_CLIENT_ID;
const plaidSecret = process.env.PLAID_SECRET;

async function handlePost(request: NextRequest) {
	try {
		if (!plaidClientId || !plaidSecret) {
		return errorResponse(
		{ code: "INTERNAL_ERROR", action: "none", outcome: "not_applied" },
		{ error: "Missing Plaid Credentials" },
		);
	}
const { supabase, user } = await requireApiUser();
const { plaid_item_uuid } = await readJsonObject(request, BODY_LIMITS.id); // This is internal DB plaid_items_id = plaid_items.id
if (typeof plaid_item_uuid !== "string" || plaid_item_uuid === "") {
return NextResponse.json(
{ error: "Missing plaid item uuid" },
{ status: 400 },
);
}

// fetching transaction cursor, which is needed for transaction syncing
const { data: cursorData, error: cursorError } = await preparation(() =>
supabase
.from("plaid_items")
.select("id")
.eq("id", plaid_item_uuid)
.eq("user_id", user.id)
.retry(false)

.single(),

);

if (cursorError || !cursorData) {
throw new Error("Failed to fetch plaid items");
}

const serverRoleSupabase = createServerRoleClient();
const { data, error: secretError } = await preparation(() =>
serverRoleSupabase
.from("plaid_item_secrets")
.select("access_token")
.eq("plaid_item_id", cursorData.id)
.retry(false)
.single(),
);

if (secretError || !data) {
return NextResponse.json({ error: "Couldn't find " }, { status: 404 });
}

// You also need access token for transaction syncing
const access_token = data.access_token;
if (!access_token) {
return NextResponse.json(
{ error: "access_token not found" },
{ status: 404 },
);
}

const client = createPlaidClient();
try {
const data = await syncPlaidItem({
supabase: serverRoleSupabase,
userId: user.id,
plaidClient: client,
plaidItemUuid: cursorData.id,
accessToken: access_token,
refreshAccount: true,
});

// if session is ocupied, then return conflict
if (data.status === "busy") {
return errorResponse(
{
code: "SYNC_ALREADY_IN_PROGRESS",
action: "check_status",
outcome: "not_applied",
},
{ error: "SYNC_ALREADY_IN_PROGRESS" },
);
}

if (data.status === "login_required") {
return errorResponse(
{
code: "ITEM_LOGIN_REQUIRED",
action: "reconnect",
outcome: "not_applied",
},
{ error: "ITEM_LOGIN_REQUIRED", plaidItemId: plaid_item_uuid },
);
}

return NextResponse.json({
success: true,
addedCount: data.addedCount,
removedCount: data.removedCount,
modifiedCount: data.modifiedCount,
});
} catch (syncError) {
unstable_rethrow(syncError);

const originalError =
syncError instanceof SyncFailureError? syncError.originalError: syncError;
logPlaidError("sync_transactions", originalError);
const progress = getSyncProgress(syncError);
const classifiedFailure = classifySyncFailure(syncError);

// 1. An unknown commit outcome is never overridden by recording metadata.
if (classifiedFailure?.code === "SYNC_OUTCOME_UNCONFIRMED") {
return errorResponse(classifiedFailure, {
error: "Failed to sync transactions",
});

}

// 2. Superseded synchronization.
if (
syncError instanceof SyncFailureError &&
syncError.recordingStatus === "skipped"
) {
return errorResponse(
{
code: "SYNC_SUPERSEDED",
action: "check_status",
...progress,
outcome: progress.outcome ?? "not_applied",
transactionOutcome: "not_applied",
},
{ error: "SYNC_SUPERSEDED" },
);
}

  

// 3. Confirmed bank reauthentication requirement.

const plaidError = getPlaidError(originalError);

  

if (

plaidError?.error_code === "ITEM_LOGIN_REQUIRED" &&

syncError instanceof SyncFailureError &&

syncError.recordingStatus === "recorded"

) {

return errorResponse(

{

code: "ITEM_LOGIN_REQUIRED",

action: "reconnect",

...progress,

outcome: progress.outcome ?? "not_applied",

transactionOutcome: "not_applied",

},

{ error: "ITEM_LOGIN_REQUIRED", plaidItemId: plaid_item_uuid },

);

}

  

// 4. Other known synchronization failures.

if (classifiedFailure !== undefined) {

return errorResponse(classifiedFailure, {

error: "Failed to sync transactions",

});

}

  

// 5. Unexpected or unsupported failure.

return errorResponse(

{ code: "INTERNAL_ERROR", action: "none", ...progress },

{ error: "Failed to sync transactions" },

);

}

} catch (error) {

unstable_rethrow(error);

const bodyFailure = requestBodyFailure(error);

if (bodyFailure) {

return bodyFailure;

}

if (error instanceof ApiAuthError) {

logPlaidError("authenticate", error.cause);

return errorResponse(error.failure, {

error: "Failed to sync transactions",

});

}

logPlaidError("sync_transactions", error);

return errorResponse(

{ code: "INTERNAL_ERROR", action: "none" },

{ error: "Failed to sync transactions" },

);

}

}

  

export const POST = withPlaidErrorBoundary("sync_transactions", handlePost);

  

export const maxDuration = 60;
```

適材適所でえらーの場合分けをしていく。

## Frontで適宜必要な対応をする
下記がエラーに対する取るべきアクション
これらのえらーはバックエンドの適切な場所で発行されている↑

| Error Code                       | HTTP | Frontendの対応              |
| -------------------------------- | ---- | ------------------------ |
| `UNAUTHENTICATED`                | 401  | ログインを案内                  |
| `AUTH_UNAVAILABLE`               | 503  | 一時的な認証障害を表示・再試行を案内       |
| `AUTH_UNVERIFIED`                | 500  | 認証確認失敗を表示                |
| `PROVIDER_TIMEOUT`               | 504  | 安全な新しいリクエストを案内           |
| `SYNC_OUTCOME_UNCONFIRMED`       | 503  | 結果不明を表示・状態確認または新しい同期     |
| `SYNC_ALREADY_IN_PROGRESS`       | 409  | 同期を開始できなかったことを表示・状態確認    |
| `SYNC_SUPERSEDED`                | 409  | 現在の同期試行が無効になったことを表示・状態確認 |
| `ITEM_LOGIN_REQUIRED`            | 409  | 対象銀行の再認証を案内              |
| `SYNC_BATCH_INCOMPLETE`          | 500  | 各銀行の処理結果と復旧方法を表示         |
| `ITEM_REVOKED`                   | 409  | 銀行接続が解除されたことを表示          |
| `CONNECTION_OUTCOME_UNCONFIRMED` | 503  | 接続結果不明を表示・Dashboardを確認   |
| `ALREADY_CONNECTED`              | 409  | 既存の銀行接続へ案内               |
| `REQUEST_DEADLINE_EXCEEDED`      | 504  | Operationに応じて再試行または状態確認  |
| `INTERNAL_ERROR`                 | 500  | 一般的なエラーメッセージを表示          |

### FrontendのAction決定

FrontendはBackendから返されたError Codeだけで復旧方法を決定するわけではない。

現在のOperation、HTTP Status、code、action、outcome、accountRefreshStatus、transactionOutcomeを検証し、それらを組み合わせて安全なActionを判断する。

例えばretryというActionであっても、Link Token生成では新しいTokenを要求し、Transaction Synchronizationでは新しいLeaseとCursorを使用した同期処理を開始する。

また、HTTP 500であってもAccount Commitが成功している場合には、DashboardをRefreshして確定済みの更新を表示する。

逆にHTTP 200であっても、Sync Allの全ItemがBusyの場合は、全銀行の同期が成功したとは表示しない。

Backendのactionは復旧方法を示す情報であり、Frontendが無条件にその操作を自動実行する命令ではない。

BankOSでは自動Retryは行わず、ユーザーの明示的な操作によって再試行や再認証を実行する。ただし、既存の接続成功後や再認証成功後の同期Continuationは維持している。