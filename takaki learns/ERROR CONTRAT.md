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

Error Contractはフロントが何がおきてるかわかるための重要な実装。
エラーを細分化することでより何がおきてるかわかる。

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

