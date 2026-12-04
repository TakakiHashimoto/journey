![](Pasted%20image%2020261129165140.png)![](Pasted%20image%2020261129184819.png)

|Concept|解決する問題|
|---|---|
|Request Timeout|個々の通信の長時間停止|
|Inactivity Timeout|一定時間データが届かない状態|
|Wall-clock Deadline|通信全体の経過時間制限|
|Overall Deadline|複数処理の累積時間|
|Deadline Propagation|下位処理への時間予算の伝播|
|Remaining Time Budget|残りの実行可能時間の計算|
|Monotonic Clock|時刻修正に影響されない経過時間計測|
|Cooperative Cancellation|処理への中断通知と協調的な停止|
|Transport Cancellation|実際のHTTP通信の中断|
|Commit Admission Control|時間不足時の新規Commit開始防止|
|Cleanup Budget|異常終了時の後処理時間確保|
|Pagination Cap|無制限のPaginationとメモリ消費の抑制|
|Unknown Provider Outcome|外部サービス側の操作結果が不明な状態|

# **BankOS Engineering Guide — Timeout・Deadline・Cancellation**


単に`timeout: 10000`を設定する方法を学ぶのではなく、外部サービスに依存するBackend Systemが、どのように処理時間を管理し、異常を検知し、安全に処理を終了させるのかを理解していきます。

# **0. Big Picture — 今回の実装の全体像**

現在のBankOSでは、同期処理を開始すると、おおむね以下の処理が実行されます。

**Client**

ユーザーが同期ボタンを押す

**Next.js Route Handler**

認証・ユーザーとItemの特定

**Acquire Lease**

同期処理の実行権を取得

**Plaid API**

Transactions・Accountsを取得

 -- ここで通信が停止する可能性がある -- 

**PostgreSQL Commit**

取得したデータとCursorを保存

**Release Lease**

同期処理の実行権を解放

**HTTP Response**

クライアントへ結果を返す

現在の問題は、Plaid APIだけでなく、途中のDB通信でも応答が返ってこなければ、処理が長時間停止する可能性があることです。

既存のLeaseやFencingはデータの整合性を守りますが、HTTP通信を停止したり、処理時間を制限したりするものではありません。

今回実装する仕組みは以下のとおりです。

|Concept|何を解決するのか|
|---|---|
|Centralized Client Configuration|通信設定の重複や設定漏れ|
|Request Timeout|個々のHTTP通信の長時間停止|
|AbortController / AbortSignal|実際の通信への中断要求|
|Overall Deadline|複数処理の累積時間の増大|
|Monotonic Clock|OSの時刻変更による時間計算の誤り|
|Deadline Propagation|下位処理が上位の時間制限を超える問題|
|Hierarchical Deadline|Route・Item・Request間の時間管理|
|Pagination Budget|無限Pagination・過剰なデータ取得|
|Bounded DB Operations|DB通信やSDK Retryによる長時間停止|
|Commit Admission Control|時間不足の状態でCommitを開始する問題|
|Cleanup Budget|異常終了時に後処理できない問題|
|Error Classification|異なる障害を同じFailureとして扱う問題|
|Unknown Outcome Handling|外部操作が成功したか分からない問題|
|Webhook Time Budget|Providerが要求する応答時間の超過|
|Multi-item Deadline|一つのItemが処理全体を占有する問題|
|Platform Execution Limit|Hosting Platformによる強制終了|

これらはすべて、**時間とリソースを制御しながら、既存のデータ整合性を維持するための仕組み**です。

# **1. Centralized Client Configuration**

## **1.1 何を解決するのか**

Claudeの監査では、BankOSの中にPlaid Clientを生成する箇所が5つ存在していました。

例えば、それぞれのRouteで以下のようなコードを書いている状態です。

```
// exchange/route.ts

const configuration = new Configuration({
  basePath: PlaidEnvironments.sandbox,
  baseOptions: {
    headers: {
      "PLAID-CLIENT-ID": process.env.PLAID_CLIENT_ID,
      "PLAID-SECRET": process.env.PLAID_SECRET,
    },
  },
});

const plaidClient = new PlaidApi(configuration);
```

別のRouteでも同様のClientを生成します。

```
// sync-all/route.ts

const configuration = new Configuration({
  // ほぼ同じ設定
});

const plaidClient = new PlaidApi(configuration);
```

仮にTimeoutを追加したとしても、一つのRouteで設定を忘れる可能性があります。

**共通化前**

exchange

個別Configuration

sync-all

個別Configuration

link-token

Timeout設定漏れ

sync-transactions

個別Configuration

Helper

個別Configuration

**共通化後**

exchange

sync-all

link-token

sync-transactions

**createPlaidClient()**

共通ConfigurationTimeout / Credentials

## **1.2 実装方法**

既存の`createPlaidClient()`をすべてのRouteで使用するように変更します。

```
// src/app/api/plaid/lib/plaid.helper.ts

import "server-only";

import {
  Configuration,
  PlaidApi,
  PlaidEnvironments,
} from "plaid";

export function createPlaidClient(): PlaidApi {
  const clientId = process.env.PLAID_CLIENT_ID;
  const secret = process.env.PLAID_SECRET;

  if (!clientId || !secret) {
    throw new Error("PLAID_CONFIGURATION_INVALID");
  }

  const configuration = new Configuration({
    basePath: PlaidEnvironments.sandbox,

    baseOptions: {
      headers: {
        "PLAID-CLIENT-ID": clientId,
        "PLAID-SECRET": secret,
      },

      timeout: 15_000,
    },
  });

  return new PlaidApi(configuration);
}
```

各Routeでは次のように使用します。

```
const plaidClient = createPlaidClient();
```

実際のBankOSでは既存の環境選択ロジックを維持します。上記はSandboxを使用する簡略例です。

## **1.3 なぜこの実装なのか**

この設計はFactory Functionと呼ばれるパターンです。

Objectの生成方法を呼び出し側から隠し、生成時の設定を一箇所に集約します。

将来Timeoutを変更するときも、

```
timeout: 20_000
```

と共通の設定を変更するだけで、すべてのClientに反映できます。

これは単なるDRY（Don't Repeat Yourself）ではありません。

**システム全体に適用すべき通信ポリシーを、一箇所で強制する設計**です。

なお、共通化するのはClientの生成設定です。各RequestのDeadlineやAbortControllerまでGlobalな変数として共有してはいけません。別ユーザーのRequestを誤って中断してしまうためです。

# **2. Request Timeout**

## **2.1 何を解決するのか**

外部Serverが応答を返さない場合に、Applicationが長時間待ち続ける問題を解決します。

現在、監査で確認されたAxiosのDefault Timeoutは以下のとおりです。

```
axios.defaults.timeout === 0;
```

Axiosにおける`0`は、0秒で終了するという意味ではなく、AxiosのTimeoutを無効にするという意味です。

したがって、以下の処理ではAxios自身による時間制限がありません。

```
const response = await plaidClient.transactionsSync({
  access_token: accessToken,
  cursor,
});
```

OS、ネットワーク、Hosting Platformなどが別の理由で処理を終了させる可能性はありますが、BankOS自身が待機時間を制御できていません。

## **2.2 内部で何が起きているのか**

**BankOS**

transactionsSync()を呼び出す

**Plaid SDK**

URL・Header・JSON Bodyを構築

**Axios**

設定を統合し、HTTP Adapterを呼び出す

**Node.js HTTP Adapter / follow-redirects**

HTTP Requestを生成し、Timeoutを設定

**Node.js net / TLS**

Socket・TCP接続・TLS通信

**Linux Kernel**

ネットワークI/O・TCP/IP処理

**Plaid Server**

Requestを受信して処理

Node.jsは通信の完了を待つためにJavaScript Threadを停止するわけではありません。

HTTP Requestを開始した後、`await`によってそのAsync Functionの実行を一時中断します。Node.jsはその間にも別のRequestやイベントを処理できます。

しかし、通信が終了しない限り、その処理に関連するSocket、Request Object、Promise、Listener、同期処理の途中データなどが保持される可能性があります。

これが多数発生すると、リソース消費が増加します。

## **2.3 実装方法**

共通設定で指定する方法：

```
baseOptions: {
  timeout: 15_000,
}
```

Request単位で指定する方法：

```
const response = await plaidClient.transactionsSync(
  {
    access_token: accessToken,
    cursor,
  },
  {
    timeout: 10_000,
  }
);
```

Plaid SDK内部では、監査によると概念的に以下のような設定の統合が行われています。

```
const requestOptions = {
  method: "POST",
  ...configuration.baseOptions,
  ...options,
};
```

最終的に、

```
axios.request(requestOptions);
```

へ設定が渡されます。

つまり、BankOSがPlaid SDKに渡した`timeout`が、AxiosのHTTP Transportにまで伝わります。

## **2.4 Axios Timeoutだけでは不十分**

今回の監査では、インストール済みのAxiosを使用して以下の動作が確認されました。

|状況|設定|実測時間|
|---|---|---|
|Serverが応答しない|Timeout 1秒|1,005ms|
|Bodyを400msごとに少量送信|Timeout 1秒|5,209ms|
|Bodyを送信した後に停止|Timeout 1秒|1,007ms|

現在のTransportでは、接続・Response Headerまでの時間と、Body受信中の無通信時間に対してTimeoutが機能します。

しかし、必ずしも通信開始から終了までの総時間を制限するものではありません。

### **Inactivity TimeoutとOverall Deadline**

Axios Timeoutは防御の一層として維持しますが、通信全体の時間制限には次のAbortSignalを使用します。

# **3. AbortController / AbortSignal**

## **3.1 何を解決するのか**

実行中の非同期処理に対して、もう処理を続ける必要がないことを通知し、中断させる仕組みです。

まずは2つのObjectの責任を理解してください。

|Object|責任|
|---|---|
|`AbortController`|中断を発生させる側|
|`AbortSignal`|中断状態を保持し、通知を受け渡す側|

```
const controller = new AbortController();

const signal = controller.signal;
```

ControllerとSignalは関連しています。

```
console.log(signal.aborted);
// false

controller.abort();

console.log(signal.aborted);
// true
```

`abort()`が呼ばれると、Signalの状態が変わり、`abort`イベントが発生します。

## **3.2 AbortControllerを自分で簡略実装してみる**

内部の仕組みを理解するために、AbortControllerに似たものを自分で実装してみましょう。

```
class SimpleAbortSignal {
  aborted = false;

  private listeners: Array<() => void> = [];

  addEventListener(listener: () => void) {
    this.listeners.push(listener);
  }

  dispatchAbort() {
    if (this.aborted) {
      return;
    }

    this.aborted = true;

    for (const listener of this.listeners) {
      listener();
    }
  }
}

class SimpleAbortController {
  readonly signal = new SimpleAbortSignal();

  abort() {
    this.signal.dispatchAbort();
  }
}
```

使用してみます。

```
const controller = new SimpleAbortController();

controller.signal.addEventListener(() => {
  console.log("Cancellation requested");
});

controller.abort();
```

実行結果：

```
Cancellation requested
```

これは実際のNode.js実装を再現したものではなく、状態管理とEvent Listenerという核心だけを抜き出した学習用の実装です。

### 重要なのは、**Controllerが処理そのものを直接停止しているのではなく、停止してほしいことをListenerへ通知している**という点です。

## **3.3 AxiosとAbortSignalの関係**

BankOSでは以下のように使用します。

```
const controller = new AbortController();

const timer = setTimeout(() => {
  controller.abort();
}, 10_000);

try {
  const response = await plaidClient.transactionsSync(
    {
      access_token: accessToken,
      cursor,
    },
    {
      signal: controller.signal,
    }
  );

  return response.data;
} finally {
  clearTimeout(timer);
}
```

Axios側では概念的に以下のような処理が行われています。

```
signal.addEventListener("abort", () => {
  request.destroy();
});
```

実際のAdapterはResponse Streamの破棄、PromiseのReject、Listenerの解除なども管理します。

### **Cancellation Execution Trace**

1 / 8

**開始**

BankOSがAbortControllerを生成する。Signalはまだabortされていない。

Back

ResetNext

## **3.4 なぜfinallyでclearTimeoutするのか**

例えば、10秒のTimerを設定したにもかかわらず、Plaidが100msでResponseを返したとします。

```
0ms      Timer登録
100ms    HTTP通信完了
10000ms  Timer発動
```

Timerを解除しなければ、処理完了後も不要なTimerが残ります。

多数のRequestが発生するシステムでは、不要なTimerや関連Objectが大量に存在する原因になります。

したがって、成功・失敗を問わず後処理するために`finally`を使用します。

```
finally {
  clearTimeout(timer);
}
```

これは以前学んだLease Cleanupと同じ、Resource Lifecycle Managementの考え方です。

```
Acquire → Use → Release
```

Socket、Lock、Timer、File Descriptorなど、様々なリソース管理に共通する原則です。

## **3.5 AbortSignal.timeout()**

Node.jsには、より簡単に時間制限付きのSignalを生成する機能があります。

```
const signal = AbortSignal.timeout(10_000);
```

使用方法：

```
await plaidClient.accountsGet(
  { access_token: accessToken },
  { signal }
);
```

ただし、生成済みの`AbortSignal.timeout()`を任意のタイミングで解除する公開APIはありません。

今回のように複数の時間予算、Timerの明示的な解放、エラー理由の分類が必要な場合は、AbortControllerを内部で管理する独自のAbstractionも有効です。

## **3.6 Promise.raceとの違い**

以下は本当のCancellationではありません。

```
await Promise.race([
  plaidClient.accountsGet({
    access_token: accessToken,
  }),

  new Promise((_, reject) => {
    setTimeout(() => {
      reject(new Error("Timeout"));
    }, 1000);
  }),
]);
```

Promise.raceは、最初に完了したPromiseの結果を採用します。負けたPromiseに対して中断を要求するわけではありません。

#### **Promise.race**

Applicationの待機だけが終了する

#### **AbortSignal**

対応しているTransportにも中断を要求する

監査でもPromise.raceによるTimeout発生後、Socketが2.5秒以上開いたままであることが観測されました。

ただし、AbortSignalも万能ではありません。

- Signalを受け取った側が中断に対応している必要がある。
    
- JavaScriptの同期処理を強制的に停止できるわけではない。
    
- 外部Serverがすでに実行した処理を取り消せるわけではない。
    

これを **Cooperative Cancellation（協調的な中断）** と呼びます。

# **4. Overall Deadline**

## **4.1 何を解決するのか**

Request Timeoutは、個々のRequestに時間制限を設けます。

しかしBankOSでは、一回の同期処理で複数のAPIを呼び出します。

```
await plaidClient.itemGet(...);

await plaidClient.transactionsSync(...);
await plaidClient.transactionsSync(...);
await plaidClient.transactionsSync(...);

await plaidClient.accountsGet(...);
```

それぞれのRequestに10秒のTimeoutを設定していたとしても、各Requestが9秒で成功した場合、全体では45秒かかります。

どのRequestもTimeoutに達していません。

つまり、Request Timeoutだけでは処理全体の時間を制御できません。

そこで、処理全体の終了期限であるDeadlineを導入します。

## **4.2 TimeoutとDeadlineの違い**

```
const timeout = 10_000;
```

Timeoutは、通常「これから最大何秒待てるか」という相対的な時間を表します。

一方、Deadlineは「いつまでに終了する必要があるか」という終了期限です。

```
const deadline = performance.now() + 25_000;
```

例えば処理開始時の`performance.now()`が1,000だった場合、

```
開始時刻 = 1,000
時間予算 = 25,000
終了期限 = 26,000
```

となります。

10秒後に次のRequestを開始しても、終了期限は26,000のままです。

```
const remaining = deadline - performance.now();
```

これによって、処理全体であと何秒使用できるのか計算できます。

### **Remaining Time Budget Simulator**

全体の時間予算

**25****秒**

既に使用した時間

**18****秒**

個別Requestの上限

**10****秒**

18s

7s

Remaining Budget

# **7****秒**

次のRequestの上限

# **7****秒**

通常10秒待てるRequestでも、全体の残り時間を超えることはできません。

## **4.3 基本的な実装**

```
const deadline = performance.now() + 25_000;

while (hasMore) {
  const remaining = deadline - performance.now();

  if (remaining <= 0) {
    throw new Error("SYNC_DEADLINE_EXCEEDED");
  }

  const timeout = Math.min(
    10_000,
    remaining
  );

  const response = await plaidClient.transactionsSync(
    {
      access_token: accessToken,
      cursor,
    },
    {
      signal: AbortSignal.timeout(
        Math.ceil(timeout)
      ),
    }
  );

  cursor = response.data.next_cursor;
  hasMore = response.data.has_more;
}
```

重要な部分は以下です。

```
Math.min(10_000, remaining)
```

Requestが始まるたびに新しい10秒の予算を与えるのではなく、全体の残り時間を考慮してRequestの上限を決定しています。

この仕組みが **Remaining Time Budget** です。

# **5. Monotonic Clock**

## **5.1 なぜDate.now()ではいけないのか**

JavaScriptで現在時刻を取得する場合、一般的には以下を使用します。

```
Date.now();
```

これはUnix Epochからの経過時間をミリ秒で返します。

例えば、以下のように経過時間を計測できます。

```
const start = Date.now();

await someOperation();

const elapsed = Date.now() - start;
```

一見問題なさそうですが、OSの時刻が処理中に変更された場合、正しい経過時間を計測できない可能性があります。

例えば、NTPによる時刻修正や管理者による時刻変更です。

### **システム時刻が途中で3秒戻った場合**

実際には7秒経過しているにもかかわらず、Wall Clockでは4秒しか経過していないと判断される可能性があります。

逆に時刻が進むと、本来まだ時間が残っている処理を中断する可能性もあります。

## **5.2 何を使うのか**

```
performance.now();
```

こちらは経過時間を計測するためのMonotonic Clockに基づいた値を返します。

OSのWall Clockが修正されても、それによって経過時間が逆行することはありません。

```
const start = performance.now();

await someOperation();

const elapsed = performance.now() - start;
```

## **5.3 OSレベルではどうなっているのか**

Linuxには異なる種類のClockが存在します。

|Clock|主な用途|
|---|---|
|`CLOCK_REALTIME`|現在の日付・時刻|
|`CLOCK_MONOTONIC`|逆行しない経過時間の計測|
|`CLOCK_BOOTTIME`|Suspend時間も含めた起動後の経過時間|

Node.jsの高精度な時間計測は、OSが提供するMonotonicな時間計測の仕組みに支えられています。

ただしMonotonic Clockは絶対時刻ではありません。別のMachineやProcessの値を、そのまま比較することはできません。また、使用するClockによってSuspend時間の扱いなどは異なります。

## **5.4 BankOSでの使い分け**

```
// Application内の処理時間計測
const deadline = performance.now() + 25_000;
```

```
-- Database内のLease有効期限確認
clock_timestamp()
```

```
-- 永続化する日時
created_at timestamptz DEFAULT now()
```

Databaseに保存するLease Expiryと、Application内のDeadlineは異なるClockを使用して問題ありません。

それぞれの目的が違うためです。

- Lease Expiryは、複数のWorkerが共有する実行権の有効期限です。
    
- Application Deadlineは、そのProcess内で使用する処理時間の上限です。
    

なお、現在のBankOSではLease Expiry自体をApplicationのWall Clockから計算し、DB側のClockで検証しています。Clock Skewによる差異は残課題ですが、今回は既存設計を維持します。

# **6. Deadline Moduleの実装**

ここまでの仕組みを組み合わせて、BankOSで再利用可能なDeadline Moduleを作成します。

## **6.1 なぜModuleとして分離するのか**

各Routeで毎回以下の処理を書くとします。

```
const start = performance.now();
const expiresAt = start + 25_000;

const remaining = expiresAt - performance.now();

if (remaining <= 0) {
  throw new Error("Deadline exceeded");
}

const controller = new AbortController();

const timer = setTimeout(() => {
  controller.abort();
}, remaining);
```

これをすべてのRoute、Page、DB Operationで繰り返すと、設定漏れやTimer Cleanupの忘れ、Deadline計算の不一致が発生します。

そこで、時間管理の責任を一つのAbstractionへ集約します。

## **6.2 Deadline Class**

```
// src/features/plaid/server/deadline.ts

export class BudgetError extends Error {
  constructor(
    public readonly code:
      | "SYNC_DEADLINE_EXCEEDED"
      | "PROVIDER_TIMEOUT"
      | "DB_TIMEOUT"
  ) {
    super(code);
    this.name = "BudgetError";
  }
}

function validateDuration(ms: number) {
  if (
    !Number.isFinite(ms) ||
    ms < 0 ||
    ms > 2_147_483_647
  ) {
    throw new RangeError("Invalid duration");
  }
}

export class Deadline {
  private constructor(
    public readonly expiresAt: number
  ) {}

  static after(budgetMs: number): Deadline {
    validateDuration(budgetMs);

    return new Deadline(
      performance.now() + budgetMs
    );
  }

  remaining(): number {
    return Math.max(
      0,
      this.expiresAt - performance.now()
    );
  }

  expired(): boolean {
    return this.remaining() === 0;
  }

  assertCanStart(reserveMs = 0): void {
    validateDuration(reserveMs);

    if (this.remaining() <= reserveMs) {
      throw new BudgetError(
        "SYNC_DEADLINE_EXCEEDED"
      );
    }
  }

  child(
    budgetMs: number,
    reserveMs = 0
  ): Deadline {
    validateDuration(budgetMs);
    this.assertCanStart(reserveMs);

    return new Deadline(
      Math.min(
        performance.now() + budgetMs,
        this.expiresAt - reserveMs
      )
    );
  }
}
```

このClassでは、終了期限を一度生成したら変更しません。

```
const deadline = Deadline.after(25_000);
```

```
deadline.remaining();
```

を何度呼び出しても、現在時刻が進むことで残り時間だけが減少します。

### **child()の核心**

```
Math.min(
  performance.now() + budgetMs,
  this.expiresAt - reserveMs
)
```

新しいDeadlineを生成する場合も、親Deadlineより遅い終了期限を設定できないようにしています。

これは次のHierarchical Deadlineにつながります。

## **6.3 Request Scopeの実装**

Deadlineは終了期限を保持しますが、Deadline Objectを作っただけでは通信は中断されません。

通信を実際に中断するには、AbortSignalとTimerを組み合わせる必要があります。

```
type TimeoutCode =
  | "PROVIDER_TIMEOUT"
  | "DB_TIMEOUT";

export function openRequestScope(
  parent: Deadline,
  capMs: number,
  timeoutCode: TimeoutCode
) {
  validateDuration(capMs);

  const start = performance.now();

  if (start >= parent.expiresAt) {
    throw new BudgetError(
      "SYNC_DEADLINE_EXCEEDED"
    );
  }

  if (capMs === 0) {
    throw new BudgetError(timeoutCode);
  }

  const ownExpiry = start + capMs;

  const expiresAt = Math.min(
    ownExpiry,
    parent.expiresAt
  );

  // 同時に到達する場合は親Deadlineを優先
  const reason = new BudgetError(
    parent.expiresAt <= ownExpiry
      ? "SYNC_DEADLINE_EXCEEDED"
      : timeoutCode
  );

  const controller = new AbortController();

  const delay = Math.max(
    1,
    Math.ceil(expiresAt - performance.now())
  );

  const timer = setTimeout(() => {
    controller.abort(reason);
  }, delay);

  return {
    signal: controller.signal,

    expiresAt,

    timeoutReason() {
      if (
        controller.signal.aborted ||
        performance.now() >= expiresAt
      ) {
        return reason;
      }

      return null;
    },

    dispose() {
      clearTimeout(timer);
    },
  };
}
```

ここで新しく登場したのが`Scope`という考え方です。

Scopeは、一つのOperationに必要なリソースと時間制限を、そのOperationの開始から終了まで管理する単位です。

```
const scope = openRequestScope(
  deadline,
  10_000,
  "PROVIDER_TIMEOUT"
);

try {
  // Operation
} finally {
  scope.dispose();
}
```

この例では親DeadlineのSignalを直接共有する代わりに、親の絶対終了期限と個別Requestの終了期限の早い方を採用しています。

親Deadlineが固定であるため、時間制限の継承が成立します。ただし、将来的に親を手動で中断する機能を追加するなら、親Signalも伝播させる必要があります。

## **6.4 Provider Call Wrapper**

各Provider CallでScopeを生成・解放し、エラーを分類するWrapperを作成します。

```
export async function providerRequest<T>(
  deadline: Deadline,
  capMs: number,
  operation: (signal: AbortSignal) => Promise<T>
): Promise<T> {
  const scope = openRequestScope(
    deadline,
    capMs,
    "PROVIDER_TIMEOUT"
  );

  try {
    const before = scope.timeoutReason();

    if (before) {
      throw before;
    }

    const result = await operation(scope.signal);

    // Timerの発動がEvent Loopによって遅れた場合も確認
    const after = scope.timeoutReason();

    if (after) {
      throw after;
    }

    return result;
  } catch (error) {
    throw scope.timeoutReason() ?? error;
  } finally {
    scope.dispose();
  }
}
```

使用例：

```
const result = await providerRequest(
  deadline,
  10_000,
  (signal) =>
    plaidClient.transactionsSync(
      {
        access_token: accessToken,
        cursor,
      },
      {
        signal,
      }
    )
);
```

重要なのは、すべてのProvider Callに対して同じポリシーを適用できることです。

```
await providerRequest(
  deadline,
  10_000,
  (signal) =>
    plaidClient.accountsGet(
      { access_token: accessToken },
      { signal }
    )
);
```

```
await providerRequest(
  deadline,
  10_000,
  (signal) =>
    plaidClient.itemGet(
      { access_token: accessToken },
      { signal }
    )
);
```

このWrapperは読み取り系Provider Callの例です。Token Exchangeのような結果が不明になると困る操作では、成功Responseを受け取った後に単純なDeadline Errorへ置き換えてはいけません。その扱いは後述します。

また、ここでのWrapperは、呼び出し先がAbortSignalに対応していることを前提にしています。

# **7. Hierarchical Deadline / Deadline Propagation**

## **7.1 何を解決するのか**

BankOSには一つのRequestの中に複数のOperationが存在します。

```
Route
  ├── Authentication
  ├── Database Lookup
  ├── Item A
  │     ├── Lease
  │     ├── Plaid Request
  │     ├── Plaid Request
  │     ├── Commit
  │     └── Cleanup
  └── Item B
        ├── Lease
        ├── Plaid Request
        ├── Commit
        └── Cleanup
```

各Operationに独立して時間制限を設けるだけでは、親のRoute全体の時間制限を超える可能性があります。

そこで、Deadlineを階層化します。

**Route Deadline**

**55秒**

**Item Deadline**

最大40秒

**Provider Budget**

最大25秒

Page 1

最大10秒

Page 2

最大10秒

Page 3

最大10秒

Commit Budget

最大8秒

Cleanup Budget

最大3秒

各子Operationの時間予算は、親の残り時間によってさらに制限されます。

## **7.2 実装方法**

Routeの最初でDeadlineを生成します。

```
export async function POST(request: Request) {
  const routeDeadline = Deadline.after(55_000);

  // Authentication
  // Lookup

  const itemDeadline = routeDeadline.child(
    40_000,
    1_000 // HTTP Response用の余裕
  );

  await syncPlaidItem({
    // ...
    deadline: itemDeadline,
  });
}
```

`syncPlaidItem()`は受け取ったDeadlineを下位のFunctionへ渡します。

```
async function syncPlaidItem({
  plaidClient,
  deadline,
  // ...
}) {
  const providerDeadline = deadline.child(
    25_000,
    11_000 // Commit 8秒 + Cleanup 3秒
  );

  await syncTransactions({
    plaidClient,
    deadline: providerDeadline,
  });
}
```

さらに下位の`syncTransactions()`は各RequestにDeadlineを適用します。

```
await providerRequest(
  deadline,
  10_000,
  (signal) =>
    plaidClient.transactionsSync(
      request,
      { signal }
    )
);
```

つまり、各Functionは自身の責任を維持したまま、上位の時間制限を引き継ぎます。

これが **Deadline Propagation** です。

```
Route
  ↓ deadline
syncPlaidItem()
  ↓ providerDeadline
syncTransactions()
  ↓ remaining budget
Plaid SDK
  ↓ AbortSignal
Axios / Node.js
```

## **7.3 なぜ各FunctionでDeadlineを作り直してはいけないのか**

悪い例：

```
async function syncTransactions() {
  const deadline = Deadline.after(25_000);
}
```

このFunctionが呼び出される時点でRouteが既に50秒間実行されていたとします。

ここで新しく25秒のDeadlineを生成すると、処理全体は75秒まで延びる可能性があります。

```
Route開始             0秒
syncTransactions開始 50秒
新しいDeadline       75秒

本来のRoute Deadline 55秒
```

親のDeadlineから生成した場合は、

```
const deadline = routeDeadline.child(25_000);
```

終了期限は55秒を超えません。

```
個別上限による期限   75秒
親の終了期限         55秒

採用する期限         55秒
```

このような設計はDistributed Systemでも非常に重要です。

例えばAPI GatewayからBackend Service、さらにDatabase ServiceへRequestを転送する場合も、上位の処理に残されている時間予算を下位へ伝える必要があります。

なお、異なるMachine間では`performance.now()`の値をそのまま送ることはできないため、残り時間や通信プロトコル上のDeadlineを伝播させる別の設計が必要になります。

# **8. Time Budget / Reserved Budget**

## **8.1 何を解決するのか**

仮にItem Deadlineが40秒だったとします。

Provider Callに40秒すべてを使ってしまうと、その後の処理を行う時間が残りません。

```
Plaid通信：40秒

残り時間：0秒

DB Commit：できない
Failure Recording：できない
Lease Cleanup：できない
```

そこで、時間予算をあらかじめ配分します。

### **BankOSの通常Item同期予算**

# **40秒**

4s

25s

8s

3s

Preparation / Lease

**4****秒**

Provider Calls

**25****秒**

DB Commits

**8****秒**

Cleanup

**3****秒**

今回の初期設計値。実際のPlaid Latencyによる最適化は未実施です。

## **8.2 単純なReserved Budgetの実装**

```
const itemDeadline = Deadline.after(40_000);

const commitReserveMs = 8_000;
const cleanupReserveMs = 3_000;

const providerDeadline = itemDeadline.child(
  25_000,
  commitReserveMs + cleanupReserveMs
);
```

Provider処理が使用できる時間は、25秒と、親Deadlineから必要な後処理時間を引いた値のうち小さい方になります。

ただし、実際のBankOSではProvider CallとDB Commitが交互に実行されるケースがあります。

```
accountsGet()
    ↓
Account Commit
    ↓
transactionsSync()
    ↓
Transaction Commit
```

したがって、Provider Budgetを各Callで作り直す実装は不十分です。

## **8.3 累積時間予算の実装**

各Phaseが使用した時間を記録する方法があります。

```
class PhaseBudget {
  private usedMs = 0;

  constructor(
    private readonly totalMs: number
  ) {}

  remaining() {
    return Math.max(
      0,
      this.totalMs - this.usedMs
    );
  }

  async consume<T>(
    operation: (remaining: number) => Promise<T>
  ): Promise<T> {
    const remaining = this.remaining();

    if (remaining <= 0) {
      throw new BudgetError(
        "SYNC_DEADLINE_EXCEEDED"
      );
    }

    const start = performance.now();

    try {
      return await operation(remaining);
    } finally {
      this.usedMs +=
        performance.now() - start;
    }
  }
}
```

使用例：

```
const providerBudget = new PhaseBudget(25_000);

const accounts = await providerBudget.consume(
  (remaining) =>
    providerRequest(
      itemDeadline.child(
        remaining,
        11_000
      ),
      10_000,
      (signal) =>
        plaidClient.accountsGet(
          { access_token: accessToken },
          { signal }
        )
    )
);
```

最初の`accountsGet()`に3秒かかった場合、Provider Budgetは22秒になります。

その後Account Commitに2秒使用しても、その2秒はProvider BudgetではなくCommit Budgetとして管理できます。ただし親のItem Deadlineは、その間も減り続けます。

この実装例はOperationを順番に実行することが前提です。並列処理を導入する場合は、累積使用時間の意味や同時予約方法を再設計する必要があります。

### **実行例**

### **Account Refresh → Transaction Sync**

|   |   |   |   |
|---|---|---|---|
|Operation|使用|Item残り|Provider残り|
|開始|0s|40s|25s|
|Lease取得|1s|39s|25s|
|accountsGet|3s|36s|22s|
|Accounts Commit|2s|34s|22s|
|Transaction Page 1|8s|26s|14s|
|Transaction Page 2|9s|17s|5s|
|Transaction Page 3|5s|12s|0s|

Provider Budgetを使い切っても、親DeadlineにはCommitやCleanup用の時間が残っています。

Page 3が時間切れになり、まだ次のPageが必要な場合、Transaction Commitは行わずに失敗処理へ移ります。

Page 3までで正常に全ページの取得が完了した場合は、取得結果と残り予算を確認したうえでCommitへ進めます。

既に成功したAccount Commitはそのまま維持します。

# **9. Pagination Budget / Pagination Cap**

## **9.1 何を解決するのか**

現在のBankOSでは、PlaidのTransactionを以下のように取得しています。

```
while (hasMore) {
  const response = await plaidClient.transactionsSync({
    access_token: accessToken,
    cursor,
  });

  added.push(...response.data.added);
  modified.push(...response.data.modified);
  removed.push(...response.data.removed);

  cursor = response.data.next_cursor;
  hasMore = response.data.has_more;
}
```

この実装には、以下の終了条件しかありません。

```
hasMore === false
```

仮にProviderが異常な状態になり、永久に`has_more: true`を返した場合、Loopが終了しません。

また、すべてのPageをMemory上に蓄積するため、取得件数が非常に多い場合はMemory消費も増加します。

## **9.2 実装方法**

時間制限に加えて、最大Page数を設定します。

```
const MAX_PAGES = 50;

async function syncTransactions({
  plaidClient,
  accessToken,
  initialCursor,
  deadline,
}: SyncTransactionsInput) {
  let cursor = initialCursor;
  let hasMore = true;
  let pageCount = 0;

  const added = [];
  const modified = [];
  const removed = [];

  while (hasMore) {
    deadline.assertCanStart();

    if (pageCount >= MAX_PAGES) {
      throw new Error("SYNC_PAGINATION_LIMIT");
    }

    const response = await providerRequest(
      deadline,
      10_000,
      (signal) =>
        plaidClient.transactionsSync(
          {
            access_token: accessToken,
            cursor,
          },
          { signal }
        )
    );

    const data = response.data;

    if (
      typeof data.has_more !== "boolean" ||
      typeof data.next_cursor !== "string"
    ) {
      throw new Error(
        "INVALID_PAGINATION_RESPONSE"
      );
    }

    if (
      data.has_more &&
      data.next_cursor === cursor
    ) {
      throw new Error(
        "PAGINATION_CURSOR_NOT_ADVANCING"
      );
    }

    added.push(...data.added);
    modified.push(...data.modified);
    removed.push(...data.removed);

    cursor = data.next_cursor;
    hasMore = data.has_more;

    pageCount++;
  }

  return {
    added,
    modified,
    removed,
    nextCursor: cursor,
  };
}
```

`SyncTransactionsInput`などの既存Type定義は省略しています。また、Cursorの進行を検証する条件は実際のPlaidのPagination仕様に従って決定します。

### **なぜCommitをLoopの外側で行うのか**

BankOSでは以前、Transactionの変更とCursor更新をAtomicにする仕組みを実装しました。

ここではその設計を維持します。

#### **正常な同期**

Page 1

Page 2

Page 3

Commit

すべてのPageを取得してからTransactionsとCursorを保存する。

#### **途中でTimeout**

Page 1

Page 2

Page 3

No Commit

取得途中のデータを破棄する。Database上のTransaction Cursorは変更しない。

例えば、DatabaseのCursorが`cursor_0`だったとします。

|Stage|Memory上のCursor|DB上のCursor|
|---|---|---|
|開始|cursor_0|cursor_0|
|Page 1取得|cursor_1|cursor_0|
|Page 2取得|cursor_2|cursor_0|
|Page 3 Timeout|cursor_2|cursor_0|
|次回同期開始|cursor_0|cursor_0|

Memory上ではCursorが進んでいますが、永続化されていないため、次回は`cursor_0`から取得し直します。

この仕組みによって、未取得のTransactionを取りこぼさないようにします。

## **9.3 Pagination CapのTrade-off**

50ページという上限には問題もあります。

正常なユーザーでも51ページ以上必要な場合、毎回50ページで失敗する可能性があります。

これは一時的な障害ではなく、現在の設計では処理できない入力サイズの問題です。

さらに、Page数を制限しても、一つのPageが巨大であればMemory消費を完全には制限できません。

将来的な解決策として、Page Sizeの調整、Durable Job Queue、適切なStaging領域を使用した再開可能な同期などが考えられます。

ただし、今回は現在のAtomic Commitを維持します。Pagination Capを追加しただけで大量同期の問題が完全に解決されたとは扱いません。

# **10. Bounded Database Operations**

## **10.1 何を解決するのか**

ここまではPlaid APIに対して時間制限を設けてきました。

しかしBankOSは、Plaid以外にも外部サービスと通信しています。

```
await supabase
  .from("plaid_items")
  .select("*");
```

```
await supabase.rpc(
  "commit_plaid_sync",
  params
);
```

これもネットワーク通信です。

Supabase Clientを使用しているためDatabaseへ直接接続しているように見えますが、実際にはHTTP APIを経由しています。

**BankOS**

supabase.from().select() / rpc()

**Supabase JS**

Query Builderを生成

**PostgREST Client**

HTTP Requestへ変換

**Node.js fetch / Undici**

HTTP通信

**PostgREST Server**

認証・Role切り替え・SQL実行

**PostgreSQL**

Query・Transaction・Commit

Plaid通信を10秒に制限しても、その後DB通信で60秒以上待つなら、Route全体のDeadlineは成立しません。

## **10.2 PostgREST QueryにAbortSignalを渡す**

SupabaseのPostgREST Query Builderには`abortSignal()`が用意されています。

Supabase Docs

```
const controller = new AbortController();

const timer = setTimeout(() => {
  controller.abort();
}, 3000);

try {
  const { data, error } = await supabase
    .from("plaid_items")
    .select("id, status")
    .abortSignal(controller.signal);

  if (error) {
    throw error;
  }

  return data;
} finally {
  clearTimeout(timer);
}
```

今回のDeadline Moduleを利用するなら、以下のような形になります。

```
const scope = openRequestScope(
  routeDeadline,
  3000,
  "DB_TIMEOUT"
);

try {
  const result = await supabase
    .from("plaid_items")
    .select("id, status")
    .eq("user_id", userId)
    .retry(false)
    .abortSignal(scope.signal);

  const timeout = scope.timeoutReason();

  if (timeout) {
    throw timeout;
  }

  if (result.error) {
    throw result.error;
  }

  return result.data;
} finally {
  scope.dispose();
}
```

これは読み取り操作なので、Responseを受信できなければ処理を終了して問題ありません。

ただし、書き込み操作の場合はUnknown Outcomeを考える必要があります。

## **10.3 なぜ.retry(false)が必要なのか**

Claudeの監査では、現在インストールされているPostgREST Clientに、GETなどを対象とした内部Retryが存在することが確認されました。

概念的には以下のような動作です。

```
async function requestWithRetry() {
  for (let attempt = 0; attempt < 4; attempt++) {
    try {
      return await fetch(url);
    } catch (error) {
      if (attempt === 3) {
        throw error;
      }

      const delay =
        1000 * Math.pow(2, attempt);

      await sleep(delay);
    }
  }
}
```

実際のSDKではRetry対象となるHTTP Statusや通信障害、Retry-Afterなども考慮されます。

ここに問題があります。

例えば外部Serverが、

```
HTTP/1.1 503 Service Unavailable
Retry-After: 120
```

を返したとします。

SDKが120秒間待機するなら、Applicationが設定した55秒のRoute Deadlineを超える可能性があります。

HTTP通信自体が終了していても、SDKが内部でSleepしている可能性があるからです。

```
HTTP Request
    ↓
503 Response
    ↓
SDK Retry Sleep：120秒
    ↓
次のHTTP Request
```

このようなRetryの動作は、インストール済みのSDKのSource Inspectionで確認されています。

p32-provider-timeout-audit.txt

今回のPlaid Routeでは時間制限を明確に管理するため、必要なQueryに対して、

```
.retry(false)
```

を使用します。

Supabaseの公式ドキュメントでも、Retryの制御とAbortSignalによるRequestの時間制限が説明されています。

Supabase Docs

これは「Retryが悪い」という意味ではありません。

**Retryを行うのであれば、そのRetry自体も全体の時間予算の中で管理する必要がある**ということです。

将来的にDurable Job Queueを実装するときは、Retryの責任をWorker側に持たせることを検討します。

## **10.4 Auth通信も考慮する**

以下もネットワーク通信を伴う可能性があります。

```
await supabase.auth.getUser();
```

しかしPostgREST Query Builderのように、すべてのAuth Methodで`.abortSignal()`を直接使用できるとは限りません。

そこで、SDKが内部で使用する`fetch`をRequest単位でWrapする方法があります。

```
function createScopedFetch(
  operationSignal: AbortSignal
): typeof fetch {
  return async (input, init) => {
    const signals = [operationSignal];

    if (
      input instanceof Request &&
      input.signal
    ) {
      signals.push(input.signal);
    }

    if (init?.signal) {
      signals.push(init.signal);
    }

    return fetch(input, {
      ...init,
      signal: AbortSignal.any(signals),
    });
  };
}
```

Supabase Client生成時に、既存のAuth・Cookie・Credential設定を維持したままCustom Fetchを渡します。

```
const client = createClient(
  supabaseUrl,
  supabaseKey,
  {
    global: {
      fetch: createScopedFetch(
        scope.signal
      ),
    },
  }
);
```

実際のBankOSではSSR ClientとService Role Clientの責任が異なるため、既存のClient生成関数へ慎重に統合します。

`AbortSignal.any()`は、渡したSignalのうち、いずれかがAbortされた場合に中断状態となるSignalを生成します。

Node.js v24.11.0 Documentation

```
Operation Deadline ──┐
                     ├── Combined AbortSignal
SDK独自のSignal ──────┘
```

これによってApplicationの時間制限と、SDK自身が要求するCancellationの両方を維持できます。

### **それでもSDK内部のSleepは止まらない可能性がある**

Custom FetchはHTTP通信に対して作用する仕組みです。

SDKがHTTP Requestの外側でRetry Sleepや内部Lockの待機を行っていれば、それらがSignalを監視していない可能性があります。

その場合は、Application側で待機時間を制限する補助的な仕組みが必要です。

```
async function waitUntilAbort<T>(
  operation: Promise<T>,
  signal: AbortSignal
): Promise<T> {
  let listener: (() => void) | undefined;

  const aborted = new Promise<never>(
    (_, reject) => {
      listener = () => reject(signal.reason);

      if (signal.aborted) {
        listener();
      } else {
        signal.addEventListener(
          "abort",
          listener,
          { once: true }
        );
      }
    }
  );

  try {
    return await Promise.race([
      operation,
      aborted,
    ]);
  } finally {
    if (listener) {
      signal.removeEventListener(
        "abort",
        listener
      );
    }
  }
}
```

先ほどPromise.raceでは通信を中断できないと説明しましたが、ここでは役割が異なります。

- AbortSignalはTransportへ中断を要求する。
    
- Promise.raceはSDKが非協調的な待機を続ける場合に、呼び出し側の待機を制限する。
    

両者を組み合わせる設計です。

ただし、元のSDK処理が実際に停止したことを意味しません。後から処理が再開しても、Abort済みのSignalを引き継ぐことで新しいHTTP通信を防げるか、実際のSDKで検証する必要があります。

特に書き込み系Operationへこの仕組みを適用する場合、待機終了を処理失敗と判断してはいけません。

# **11. Commit Admission Control**

## **11.1 何を解決するのか**

Providerからすべてのデータを正常に取得できたとしても、残り時間が100msしかない場合にDB Commitを始めるべきでしょうか。

```
const transactions =
  await syncTransactions(...);

// 残り100ms

await supabase.rpc(
  "commit_plaid_sync",
  params
);
```

その直後にVercelがProcessの処理を強制終了した場合、Databaseへの書き込み結果が確認できなくなる可能性があります。

そこで、Commitを開始する前に時間予算を確認します。

この仕組みを **Admission Control** と呼びます。

Admissionとは、処理をシステムへ入れること、開始を許可することです。

つまり、処理を開始した後に異常を検知するだけでなく、開始する前に実行条件を確認します。

## **11.2 実装方法**

```
const COMMIT_BUDGET_MS = 4000;
const CLEANUP_RESERVE_MS = 3000;

deadline.assertCanStart(
  COMMIT_BUDGET_MS +
  CLEANUP_RESERVE_MS
);
```

この場合、残り時間が7秒以下ならCommitを開始しません。

残り時間が十分にある場合にのみCommitへ進みます。

```
const commitDeadline = deadline.child(
  COMMIT_BUDGET_MS,
  CLEANUP_RESERVE_MS
);

await commitTransactions({
  deadline: commitDeadline,
  // ...
});
```

**残り12秒**

**Commit開始可能**

Commit 4秒とCleanup 3秒を確保できる。

**残り5秒**

**Commit開始拒否**

必要な7秒の予算を確保できない。

## **11.3 Admission Controlと実行時間制限の違い**

次のコードだけでは不十分です。

```
deadline.assertCanStart(4000);

await supabase.rpc(
  "commit_plaid_sync",
  params
);
```

これは4秒以上の時間が残っていることを確認しているだけです。

Commitが4秒以内に完了することは保証していません。

したがって、以下の2つが必要です。

|仕組み|責任|
|---|---|
|Admission Control|Commitを始めてよいか判断する|
|Commit Timeout|開始したCommitに対する待機時間を制限する|

そしてCommit Timeoutを実装すると、次のUnknown Outcomeという問題が生じます。

# **12. Unknown Database Commit Outcome**

これは今回のF1の中でも、特に重要な概念です。

## **12.1 何を解決するのか**

以下のコードを実行したとします。

```
await supabase.rpc(
  "commit_plaid_sync",
  params
);
```

このPromiseがTimeoutによって失敗した場合、Databaseへの書き込みも失敗したと言えるでしょうか。

答えは、必ずしもそうではありません。

### **3種類のCommit結果**

**Confirmed Success**

DB Commit成功

成功Response受信

**Confirmed Rejection**

DB Transaction拒否

拒否Response受信

**Unknown Outcome**

Commit成功または未確定

Response受信失敗

BankOSがDBのResponseを受信できなかったという事実からは、DB側で何が起きたのか確定できません。

## **12.2 なぜClient側のAbortではRollbackを保証できないのか**

BankOSからPostgRESTへの通信を中断したとしても、

```
controller.abort();
```

この操作はPostgreSQLに対して直接以下を実行するわけではありません。

```
ROLLBACK;
```

BankOSが直接管理しているのは、自分自身のHTTP Requestです。

PostgRESTやDatabaseがその切断を検知して、実行中のQueryをキャンセルする場合もあります。しかしそれはServer側の実装や、Transactionがどこまで進んでいたかによります。

既にCommitされていれば、ClientがResponseを失ったことによってCommitが取り消されるわけではありません。

## **12.3 どう実装するのか**

DB Operationの結果を3種類に分けます。

```
type CommitOutcome =
  | {
      kind: "committed";
    }
  | {
      kind: "rejected";
      code: string;
    }
  | {
      kind: "unconfirmed";
    };
```

実装の概念は以下です。

```
async function commitWithDeadline(
  deadline: Deadline,
  params: CommitParams
): Promise<CommitOutcome> {
  // この時点ではまだDB Requestを開始していない
  deadline.assertCanStart();

  const scope = openRequestScope(
    deadline,
    4000,
    "DB_TIMEOUT"
  );

  try {
    const timeout = scope.timeoutReason();

    if (timeout) {
      throw timeout;
    }

    let result;

    try {
      result = await supabase
        .rpc("commit_plaid_sync", params)
        .retry(false)
        .abortSignal(scope.signal);
    } catch {
      // RPCを開始した後に結果を確認できない
      return {
        kind: "unconfirmed",
      };
    }

    if (isConfirmedCommitSuccess(result)) {
      return {
        kind: "committed",
      };
    }

    if (isConfirmedDatabaseRejection(result)) {
      return {
        kind: "rejected",
        code: result.error.code,
      };
    }

    return {
      kind: "unconfirmed",
    };
  } finally {
    scope.dispose();
  }
}
```

`isConfirmedCommitSuccess()`と`isConfirmedDatabaseRejection()`は、実際のRPCの戻り値、PostgRESTのResponse、SQLSTATEなどに基づいて実装します。ここでは意図を示すために関数として抽象化しています。

例えば、既存のFenced RPCが正規のDB Responseとして`P0001`を返し、Transactionを拒否したことが確認できるなら、Confirmed Rejectionとして扱えます。

一方、HTTP Timeout、Connection Reset、SDKが生成したエラーObjectなどは、DatabaseがRollbackした証拠にはなりません。

### **重要な設計上の違い**

読み取り系Requestでは、

```
if (deadline.expired()) {
  throw new Error("TIMEOUT");
}
```

と取得結果を破棄しても、一般的には書き込み結果を失う問題はありません。

しかしCommitで正常な成功Responseを確認できた場合は、その直後にDeadlineを超過したとしても、成功したCommitを失敗に置き換えてはいけません。

```
if (isConfirmedCommitSuccess(result)) {
  return {
    kind: "committed",
  };
}
```

Deadlineは処理時間を管理するものです。

**すでに確定した事実を変更するものではありません。**

## **12.4 呼び出し側の処理**

```
const outcome = await commitWithDeadline(
  commitDeadline,
  params
);

switch (outcome.kind) {
  case "committed":
    return {
      status: "succeeded",
    };

  case "rejected":
    throw new Error(outcome.code);

  case "unconfirmed":
    return {
      status: "unconfirmed",
    };
}
```

Unknown Outcomeで通常のFailure Recordingを行わない理由は、以前のBankOSで学んだ問題と同じです。

```
Database Commit成功
    ↓
HTTP Response消失
    ↓
BankOSが失敗と誤認
    ↓
Failure Recording
    ↓
正常な状態を失敗状態で上書き
```

今回の実装では、既存のUnknown Commit Outcome HandlingとFencingを維持します。

# **13. Lease AcquisitionのUnknown Outcome**

## **13.1 なぜLease取得も特殊なのか**

Lease AcquisitionもDatabaseへの書き込みです。

概念的には次のようなUPDATEを実行しています。

```
UPDATE plaid_items
SET
    sync_lock_token = :token,
    sync_lock_expires_at = :expiry
WHERE id = :item_id
  AND (
    sync_lock_expires_at IS NULL
    OR sync_lock_expires_at <= :now
  );
```

これは核心部分だけの簡略例です。既存のRevoked Protectionやその他の条件は維持します。

次のようなケースがあり得ます。

```
Worker A：Lease取得リクエスト送信

PostgreSQL：Token Aを保存

Network：Response消失

Worker A：Timeout
```

Worker Aから見ると、Leaseを取得できたか分かりません。

しかしDatabase上では取得済みかもしれません。

## **13.2 TokenをRequest送信前に生成する**

安全なCleanupを試みるためには、取得しようとしたTokenを把握しておく必要があります。

```
import { randomUUID } from "node:crypto";

const attemptedToken = randomUUID();
```

そのTokenを使ってLease取得を実行します。

```
const lease = await aquireSyncLease({
  itemId,
  token: attemptedToken,
  deadline,
});
```

ここでの引数は変更後の設計例です。既存の関数名のスペルは維持します。

Lease取得結果が不明になった場合でも、Tokenが分かっていれば、そのTokenだけを対象としたCleanupを試みることができます。

```
await unlockLease({
  itemId,
  token: attemptedToken,
});
```

DB側では既存のように、

```
UPDATE plaid_items
SET
    sync_lock_token = NULL,
    sync_lock_expires_at = NULL
WHERE id = :item_id
  AND sync_lock_token = :attempted_token;
```

Tokenの一致を条件とします。

これによって別WorkerのLeaseを誤って解放することを防止できます。

## **13.3 それでも完全ではない理由**

以下のRace Conditionを考えてください。

元のAcquire RequestがServer側に残っていた場合に発生し得る順序です。

Cleanupを試みた後に、最初のLease取得が遅れて実行される可能性があります。

したがってTokenを事前に把握してCleanupするだけでは、この問題を完全には排除できません。

ここで既存のLease TTLが最後の防御になります。

```
Abandoned Lease
    ↓
300秒経過
    ↓
Lease Expired
    ↓
別Workerが取得可能
```

今回のF1では、このRace Conditionが絶対に発生しないとは主張せず、安全なCleanupと既存TTLによる回復を組み合わせます。

# **14. Cleanup Budget**

## **14.1 何を解決するのか**

通常の`try...finally`でもLease Cleanupはできます。

```
try {
  await syncTransactions(...);
} finally {
  await unlockLease(...);
}
```

しかし、以下の実装には問題があります。

```
try {
  await syncTransactions({
    signal: deadlineSignal,
  });
} finally {
  await unlockLease({
    signal: deadlineSignal,
  });
}
```

Transaction SyncがDeadlineによってAbortされた場合、`deadlineSignal`は既に次の状態になっています。

```
deadlineSignal.aborted === true;
```

そのSignalをLease Releaseに使うと、Lease Release Requestまで直ちに中断される可能性があります。

AbortSignalは、一度Abortされたら通常は元に戻せません。

新しいCleanup Operationには、独立したSignalが必要です。

## **14.2 実装方法**

親のItem Deadline内で、Cleanup用の時間を予約します。

```
const itemDeadline = Deadline.after(40_000);

const workDeadline = itemDeadline.child(
  37_000,
  3000
);
```

ProviderやCommitが使用するのは、Cleanup用の時間を除外した`workDeadline`です。

Cleanupは、元の`itemDeadline`から独立したScopeを作ります。

```
try {
  await executeSync(workDeadline);
} finally {
  if (!itemDeadline.expired()) {
    const cleanupDeadline =
      itemDeadline.child(3000);

    await releaseLeaseWithin(
      cleanupDeadline
    );
  }
}
```

Cleanup Deadlineも親Deadlineを超えてはいけません。

「Cleanup用に新しく3秒与える」といっても、親が既に期限切れなら、新しい3秒を無条件に追加することはしません。

## **14.3 Failure RecordingとUnlockの分離**

BankOSでは失敗時に次の2つを実行します。

```
await recordSyncFailure(...);

await unlockLease(...);
```

Failure Recordingが停止すると、Unlockまで到達できない可能性があります。

そのため、Cleanup Budgetをさらに分割します。

### **Cleanup Budget：3秒**

1.5秒

1.5秒

Failure Recording

失敗理由をDBへ保存する。

Lease Release

実行権を解放する。

実装例：

```
async function cleanupSync({
  deadline,
  leaseToken,
  failureCode,
  shouldRecordFailure,
}: CleanupInput) {
  const cleanupDeadline =
    deadline.child(3000);

  try {
    if (shouldRecordFailure) {
      const failureDeadline =
        cleanupDeadline.child(
          1500,
          1500 // Unlock用に予約
        );

      await recordFailureWithin({
        deadline: failureDeadline,
        leaseToken,
        failureCode,
      });
    }
  } catch (error) {
    logSanitizedError(
      "FAILURE_RECORD_UNCONFIRMED"
    );
  } finally {
    try {
      if (!cleanupDeadline.expired()) {
        await unlockWithin({
          deadline: cleanupDeadline,
          leaseToken,
          capMs: 1500,
        });
      }
    } catch (error) {
      logSanitizedError(
        "LEASE_RELEASE_UNCONFIRMED"
      );
    }
  }
}
```

上記の`recordFailureWithin()`と`unlockWithin()`は、前章のBounded Database Operationと同じ考え方で、独立したAbortSignalと時間制限を使用します。

重要な点は以下です。

Failure Recordingが失敗しても、Unlockを試みます。また、Cleanupが失敗しても、本来の同期失敗理由を別の例外で隠さないようにします。

## **14.4 なぜfinallyだけでは保証できないのか**

JavaScriptの`finally`は、通常のReturnやException発生時に実行されます。

しかしProcessが強制終了された場合は違います。

```
SIGKILL
OOMによるProcess終了
Hosting Platformによる強制終了
Machine Crash
```

これらの場合、`finally`が実行される保証はありません。

したがってBankOSでは、複数の防御を組み合わせます。

|防御|目的|
|---|---|
|Deadline|強制終了より前に処理終了を試みる|
|Cancellation|停止した通信を中断する|
|finally|通常の異常終了時にCleanupする|
|Cleanup Budget|後処理用の時間を確保する|
|Lease TTL|CleanupされなかったLeaseから回復する|
|Fencing|遅れて復帰した古いWorkerの書き込みを防ぐ|

これが **Defense in Depth（多層防御）** です。

一つの仕組みが失敗しても、別の仕組みが問題の拡大を防止します。

# **15. Error Classification**

## **15.1 何を解決するのか**

現在のBankOSでは、異なる通信障害が同じ`SYNC_FAILED`として扱われるケースがあります。

例えば、

```
DNS Resolution Failed
TCP Connection Failed
TLS Handshake Failed
Provider Timeout
Operation Deadline Exceeded
```

これらはすべて異なる問題です。

原因が異なれば、必要な対応も異なります。

|Error|原因|適切な対応|
|---|---|---|
|`ITEM_LOGIN_REQUIRED`|銀行への再認証が必要|ユーザーに再認証を要求|
|`PROVIDER_TIMEOUT`|個別Provider通信の時間切れ|将来的にRetryを検討|
|`SYNC_DEADLINE_EXCEEDED`|処理全体の時間切れ|時間予算・処理量を確認|
|`SYNC_PAGINATION_LIMIT`|最大ページ数超過|大量同期の処理方法を見直す|
|`DB_TIMEOUT`|DB通信の時間切れ|DBの負荷・接続・Queryを確認|
|`SYNC_SUPERSEDED`|Leaseを失った|古いWorkerの処理を終了|
|`CONNECTION_OUTCOME_UNCONFIRMED`|接続作成の結果が不明|安易に再実行しない|

このようにErrorの意味を明確にすることを **Error Classification** と呼びます。

## **15.2 なぜAxiosのError Codeだけでは不十分なのか**

以下の2つを考えてください。

```
// 個々のRequestが10秒経過して中断
controller.abort();
```

```
// 同期全体が25秒経過して中断
controller.abort();
```

Axiosからはどちらも次のようなErrorが返る可能性があります。

```
error.code === "ERR_CANCELED";
```

Axiosから見ると、AbortSignalによってRequestが中断されたという事実は分かりますが、BankOSがなぜ中断したのかまでは分かりません。

今回の監査でも、Application側がSignalへ設定したAbort Reasonが、AxiosのCanceledErrorへそのまま保存されないことが確認されています。

## **15.3 実装方法**

Application自身がError Reasonを管理します。

```
const reason = new BudgetError(
  "PROVIDER_TIMEOUT"
);

controller.abort(reason);
```

```
console.log(controller.signal.reason);

// BudgetError: PROVIDER_TIMEOUT
```

Deadlineによる中断なら、

```
controller.abort(
  new BudgetError(
    "SYNC_DEADLINE_EXCEEDED"
  )
);
```

とします。

そしてAxiosからErrorが返ってきた場合に、Application側のSignalも確認します。

```
try {
  await plaidClient.transactionsSync(
    request,
    {
      signal: scope.signal,
    }
  );
} catch (error) {
  const reason = scope.timeoutReason();

  if (reason) {
    throw reason;
  }

  throw error;
}
```

これによって、Axiosが汎用的な`ERR_CANCELED`を返したとしても、BankOS側はどの時間制限によって中断したのか把握できます。

### **どちらのDeadlineが先だったか**

例えば、個々のRequest TimeoutとOverall Deadlineが同時刻だったとします。

```
Request Deadline = 25,000
Overall Deadline = 25,000
```

Event Loopの実行順序によって、異なるErrorに分類されるとテストや運用が不安定になります。

そこで今回の実装例では、終了期限が等しい場合はOverall Deadlineを優先するルールにしています。

```
const reason =
  parent.expiresAt <= ownExpiry
    ? "SYNC_DEADLINE_EXCEEDED"
    : "PROVIDER_TIMEOUT";
```

これを **Deterministic Error Classification** と考えることができます。

同じ条件なら同じ分類結果になるよう設計しています。

## **15.4 Transport Errorの分類**

例えば、Providerから返ってくるErrorを次のように分類します。

```
type FailureCode =
  | "PROVIDER_TIMEOUT"
  | "SYNC_DEADLINE_EXCEEDED"
  | "DB_TIMEOUT"
  | "SYNC_PAGINATION_LIMIT"
  | "ITEM_LOGIN_REQUIRED"
  | "PROVIDER_NETWORK_ERROR"
  | "SYNC_FAILED";

function classifyProviderError(
  error: unknown
): FailureCode {
  if (error instanceof BudgetError) {
    return error.code;
  }

  const code = getSafeErrorCode(error);

  switch (code) {
    case "ECONNABORTED":
    case "ETIMEDOUT":
      return "PROVIDER_TIMEOUT";

    case "ENOTFOUND":
    case "EAI_AGAIN":
    case "ECONNRESET":
      return "PROVIDER_NETWORK_ERROR";

    default:
      return "SYNC_FAILED";
  }
}
```

これはProvider Transport由来のエラーであることが確認できた場合の簡略例です。

実際の実装では既存のPlaid Error Responseに含まれる`error_code`の分類や、既存のAllowlistを維持します。`ERR_BAD_RESPONSE`はBodyの中断や不正なResponseなどでも発生するため、それだけを理由にTimeoutと分類してはいけません。

## **15.5 なぜSticky Error Stateを維持するのか**

以前実装した以下の状態を考えてください。

```
status          = error
last_sync_error = ITEM_LOGIN_REQUIRED
```

このItemを同期したとき、今回追加された`PROVIDER_TIMEOUT`が発生したとします。

単純にError Codeを保存すると、

```
last_sync_error = PROVIDER_TIMEOUT
```

となり、銀行への再認証が必要だったという情報が失われます。

BankOSでは既存のSQLでこれを防いでいます。

```
last_sync_error = CASE
    WHEN i.status = 'error'
     AND i.last_sync_error = 'ITEM_LOGIN_REQUIRED'
    THEN i.last_sync_error
    ELSE p_error_code
END
```

新しくTimeoutを実装しても、このSQLの設計を変更する必要はありません。

```
Application
  PROVIDER_TIMEOUTを検知
        ↓
record_plaid_sync_failure()
        ↓
PostgreSQL
  既存のSticky Errorを確認
        ↓
ITEM_LOGIN_REQUIREDを維持
```

既存の仕組みと新しい仕組みが、ここで組み合わさります。

Error Classificationは障害の意味を正確に伝える責任を持ち、Databaseは重要な状態が不正に遷移しないよう保護します。

# **16. Unknown Provider Outcome — Initial Bank Connection**

## **16.1 何を解決するのか**

Plaid APIの中には、データを取得するだけのOperationと、外部サービスの状態を変更するOperationがあります。

例えば、

```
await plaidClient.accountsGet(...);
```

はAccount情報を取得するOperationです。

一方、

```
await plaidClient.itemPublicTokenExchange(...);
```

では、PlaidのItemへのアクセスに必要な`access_token`を受け取ります。

このOperationは単純な読み取りとは異なり、単回使用の`public_token`を消費するため、安易に再実行できません。

## **16.2 初回接続の実行フロー**

**Plaid Link**

public_tokenを受け取る

**itemPublicTokenExchange()**

public_tokenをaccess_token等に交換する

**accountsGet()**

銀行Account情報を取得する

**initialize_plaid_item RPC**

Item・Secret・AccountsをAtomicに保存する

**Connection Complete**

BankOS上で接続が利用可能になる

ここにはDatabase Commitとは別のUnknown Outcomeが存在します。

```
PlaidがToken Exchangeを処理する
        ↓
access_tokenを生成・返送する
        ↓
BankOS側で通信Timeout
        ↓
access_tokenを受け取れない
```

この時点でBankOSには、Token Exchangeが成功したのか失敗したのか分かりません。

## **16.3 なぜ自動Retryしてはいけないのか**

以下の実装は危険です。

```
try {
  return await exchange(publicToken);
} catch {
  return await exchange(publicToken);
}
```

最初のRequestがPlaid側で処理されていた場合、同じpublic_tokenは既に消費されている可能性があります。

また、ユーザーに最初から接続をやり直させると、Provider側に未管理のItemが残ったり、追加のItemが作成されたりする可能性があります。

ここで必要なのは、単純なRetryではなくOutcome Classificationです。

## **16.4 実装方法**

```
type ExchangeOutcome =
  | {
      kind: "succeeded";
      data: ExchangeResponse;
    }
  | {
      kind: "not_started";
    }
  | {
      kind: "rejected";
      code: string;
    }
  | {
      kind: "unconfirmed";
    };
```

```
async function exchangeToken({
  plaidClient,
  publicToken,
  deadline,
}: ExchangeInput): Promise<ExchangeOutcome> {
  if (deadline.expired()) {
    return {
      kind: "not_started",
    };
  }

  const scope = openRequestScope(
    deadline,
    15_000,
    "PROVIDER_TIMEOUT"
  );

  try {
    const before = scope.timeoutReason();

    if (before) {
      return {
        kind: "not_started",
      };
    }

    try {
      const result =
        await plaidClient.itemPublicTokenExchange(
          {
            public_token: publicToken,
          },
          {
            signal: scope.signal,
          }
        );

      // 正常に受け取ったTokenを単純なTimeoutで
      // 破棄してはいけない
      return {
        kind: "succeeded",
        data: result.data,
      };
    } catch (error) {
      if (
        isConfirmedProviderRejection(error)
      ) {
        return {
          kind: "rejected",
          code: getSafeErrorCode(error),
        };
      }

      return {
        kind: "unconfirmed",
      };
    }
  } finally {
    scope.dispose();
  }
}
```

この例ではSDKを呼び出した後の通信障害は、確実な拒否が確認できない限り保守的に`unconfirmed`としています。

実際のHTTP Requestがネットワークへ送信されたかどうかを、あらゆるエラーから正確に判断できるとは限らないためです。

## **16.5 Exchange成功後のaccountsGet Timeout**

もう一つ問題があります。

```
const exchange = await exchangeToken(...);

// Exchangeは成功済み

const accounts = await fetchPlaidAccounts(...);

// Timeout
```

この場合、Plaid側のExchangeは成功したことが確認できていますが、BankOS側の初期化は完了していません。

通常のProvider Timeoutとして単純に接続をやり直させてよいとは限りません。

Route全体では以下のように扱います。

```
if (exchange.kind === "unconfirmed") {
  return Response.json(
    {
      error: "CONNECTION_OUTCOME_UNCONFIRMED",
    },
    {
      status: 503,
    }
  );
}
```

また、Exchange成功後のAccount取得やDB初期化に失敗した場合も、どこまで成功したのかを内部で区別し、安全なOutcomeを返す必要があります。

今回のF1ではOrphan Itemの自動回収機構は実装しません。

将来的な改善としては、接続処理の途中状態を安全に永続化することや、適切な補償処理・照合処理を設計することが考えられます。

これは外部サービスと自分自身のDatabaseをまたいだ状態管理という、Distributed Transactionに関連する問題です。

# **17. Webhook Time Budget**

## **17.1 何を解決するのか**

通常のAPI Routeでは、ユーザーがHTTP Requestを送信します。

Webhookでは、PlaidがHTTP Clientになります。

```
Plaid → BankOS Webhook Endpoint
```

そのため、Plaid側が定めた応答時間制限に従う必要があります。

Plaidの公式仕様では、10秒以内に応答を受信できない場合や再送対象となるエラーが返った場合、最大24時間にわたってWebhookの再送が行われます。

Plaid Docs

現在のBankOSではWebhookを受信した後に、署名検証から同期処理全体までInlineで実行しています。

```
export async function POST(request: Request) {
  const body = await request.text();

  await verifyPlaidWebhook(...);

  await lookupItem(...);

  await syncPlaidItem(...);

  return Response.json({ success: true });
}
```

この処理が30秒かかった場合、BankOSが最終的に200を返そうとしても、Plaid側では既にTimeoutとして扱われている可能性があります。

## **17.2 専用のDeadlineを設定する**

通常のRoute Deadlineは55秒ですが、Webhookには専用のDeadlineを使用します。

```
const WEBHOOK_DEADLINE_MS = 8000;

export async function POST(
  request: Request
) {
  const deadline = Deadline.after(
    WEBHOOK_DEADLINE_MS
  );

  // Verification
  // Lookup
  // Synchronization
  // Commit
  // Cleanup
}
```

8秒に設定する理由は、Plaidの10秒という時間制限に対して、Network LatencyやResponse送信などの余裕を確保するためです。

### **Webhook Budget**

署名検証・Lookup・Lease

**2秒**

Provider処理

**2.5秒**

DB Commit

**2秒**

Cleanup

**1秒**

Response用Margin

**0.5秒**

初期設計値。特にCache Missを含む実際の正常系がこの予算に収まるかは未検証です。

## **17.3 Signature VerificationのError Classification**

現在の監査で確認された問題は、署名検証処理の失敗理由が区別されていないことです。

例えば以下のような実装です。

```
async function verifyPlaidWebhook() {
  try {
    const key = await getVerificationKey();

    return verifySignature(key);
  } catch {
    return false;
  }
}
```

Route側では、

```
if (!verified) {
  return Response.json(
    { error: "UNAUTHORIZED" },
    { status: 401 }
  );
}
```

しかし`false`になる理由には、次の2種類が存在します。

- 本当に署名が不正だった。
    
- Verification Keyの取得に失敗し、署名が正しいか確認できなかった。
    

現在のPlaid仕様では、401は通常再送されないエラーです。

したがって、Verification Key取得のTimeoutまで401として返すと、正常なWebhookの再送機会を失う可能性があります。

## **17.4 Result Typeを使って区別する**

```
type VerificationResult =
  | {
      kind: "verified";
    }
  | {
      kind: "invalid";
    }
  | {
      kind: "unavailable";
    };
```

実装例：

```
async function verifyPlaidWebhook({
  rawBody,
  signedToken,
  deadline,
}: VerificationInput): Promise<VerificationResult> {
  const header =
    parseAndValidateUntrustedHeader(
      signedToken
    );

  if (!header) {
    return {
      kind: "invalid",
    };
  }

  let key;

  try {
    key = await getVerificationKey({
      keyId: header.kid,
      deadline,
    });
  } catch (error) {
    if (
      isConfirmedInvalidKeyId(error)
    ) {
      return {
        kind: "invalid",
      };
    }

    return {
      kind: "unavailable",
    };
  }

  const valid = verifySignatureAndClaims({
    rawBody,
    signedToken,
    key,
  });

  return valid
    ? { kind: "verified" }
    : { kind: "invalid" };
}
```

署名アルゴリズム、JWT Claim、Body Hash、時刻制限などの検証については、既存のPlaid署名検証ロジックを維持します。上記ではTimeoutと検証結果の分離に焦点を当てています。

Route側では次のように分類できます。

```
const verification =
  await verifyPlaidWebhook({
    rawBody,
    signedToken,
    deadline,
  });

switch (verification.kind) {
  case "invalid":
    return Response.json(
      {
        error: "INVALID_SIGNATURE",
      },
      {
        status: 401,
      }
    );

  case "unavailable":
    return Response.json(
      {
        error: "VERIFICATION_UNAVAILABLE",
      },
      {
        status: 503,
      }
    );

  case "verified":
    break;
}

// 署名が確認できた場合のみ処理を続ける
await handleVerifiedWebhook(...);
```

これはFail Closedを維持しています。

署名を確認できない場合、処理を継続しません。

ただし、本当に不正なRequestと、一時的な外部障害によって確認できないRequestを区別し、再送可能なResponseを返すという点が改善されています。

## **17.5 Webhook処理の将来的な設計**

今回のInline同期には根本的なTrade-offが残ります。

正常な同期であっても、8秒以内にすべてのTransactionを取得・Commitできないケースがあるためです。

**現在：Synchronous**

Webhook受信

署名検証

全Transaction取得

DB Commit

HTTP 200

同期処理が完了するまでPlaidを待たせる。

**将来：Asynchronous**

Webhook受信

署名検証

JobをDBへ永続化

HTTP 200

Workerが後から同期

永続化済みの依頼を別の処理として実行する。

以前学んだDurable Job Queueは、この問題を解決するためにも必要になります。

Queueの役割は単にBackgroundで処理を実行することではありません。

**依頼を受け付ける時間と、その依頼を完了させるための時間を分離すること**も大きな目的です。

ただし、Webhookの処理を依頼として永続化せずに先にHTTP 200を返すのは危険です。その直後にProcessが停止すると、同期の依頼が失われる可能性があるためです。

# **18. Multi-item Deadline**

## **18.1 何を解決するのか**

BankOSの`sync-all`では、ユーザーが所有する複数のPlaid Itemを順番に同期します。

```
for (const item of items) {
  await syncPlaidItem(item);
}
```

例えば、各Itemに40秒のDeadlineを個別設定した場合、

```
Item A：40秒
Item B：40秒
Item C：40秒
Item D：40秒
```

全体では160秒まで実行される可能性があります。

VercelのExecution Limitを60秒とした場合、途中でProcessが終了してしまいます。

## **18.2 Parent Deadlineを共有する**

```
const routeDeadline = Deadline.after(55_000);

const results = [];

for (const item of items) {
  if (routeDeadline.remaining() < 8000) {
    results.push({
      itemId: item.id,
      status: "not_attempted",
      error: "SYNC_DEADLINE_EXCEEDED",
    });

    continue;
  }

  const itemDeadline = routeDeadline.child(
    40_000,
    1000
  );

  try {
    const result = await syncPlaidItem({
      item,
      deadline: itemDeadline,
    });

    results.push({
      itemId: item.id,
      ...result,
    });
  } catch (error) {
    results.push({
      itemId: item.id,
      status: "failed",
      error: classifySyncError(error),
    });
  }
}
```

ここでの8秒は、残り時間が少なすぎる場合に新しいItemを開始しないための学習用の例です。実際の最小開始予算は準備・Commit・Cleanupの必要時間と整合させます。

また、Unknown OutcomeやLogin Requiredなどについては、既存の`syncPlaidItem()`が返す結果を維持し、汎用的な`failed`へ誤分類しないようにします。

## **18.3 実際のExecution Trace**

### **Multi-item Time Budget Simulator**

Item Aの処理時間

**25****秒**

Item Bが必要とする時間

**18****秒**

A

B

Item A終了後の残り時間

**27****秒**

Item B

完了

Item C

開始候補

Route全体55秒・準備3秒・Response Margin 1秒・最小開始予算8秒とした簡略モデル。

## **18.4 Failure Isolationとの関係**

Item AがTimeoutしたからといって、必ずしもItem Bまで失敗させる必要はありません。

```
Item A：Provider Timeout
Item B：Succeeded
Item C：ITEM_LOGIN_REQUIRED
Item D：Not Attempted
```

このようにItemごとに結果を管理します。

これを **Failure Isolation（障害分離）** と呼びます。

ただし、Item単位の障害とRoute全体の障害は区別します。

- 個別ItemがTimeoutした場合は、残り時間が十分なら次のItemへ進める。
    
- Route全体のDeadlineに到達した場合は、新しいItemを開始しない。
    

これによって、個別の銀行接続の問題が、必ずしもユーザーのすべての銀行接続へ波及しないようにします。

# **19. Platform Execution Limit**

## **19.1 何を解決するのか**

ここまで説明したDeadlineは、BankOS自身が制御するApplication-levelの時間制限です。

しかし、BankOSを実行しているVercelにも、独自のExecution Limitが存在します。

この2つは異なる仕組みです。

||Application Deadline|Platform Execution Limit|
|---|---|---|
|管理者|BankOS|Vercel|
|実装方法|Deadline / AbortSignal|Function Configuration|
|目的|安全に処理を終了させる|Functionの最大実行時間を制限する|
|Cleanup|自分で実行できる時間を確保|強制終了時には保証されない|
|Error Response|Applicationが制御|Platform側のエラーになる場合がある|

Application Deadlineを設定しなければ、Platformによって突然処理を終了させられる可能性があります。

## **19.2 実装方法**

Next.jsのRoute Handlerでは、次のように設定します。

```
// src/app/api/plaid/sync-all/route.ts

export const maxDuration = 60;

export async function POST(request: Request) {
  const deadline = Deadline.after(55_000);

  // ...
}
```

`maxDuration`はNext.jsからHosting Platformへ実行時間設定を伝えるためのRoute Segment Configurationです。JavaScriptのTimerを生成するコードではありません。

Vercelが対応するFunction Configurationとして処理します。

vercel.com

### **BankOSの多層的な終了期限**

55秒以内のApplication終了を目標とし、60秒のPlatform Limitまで余裕を残す。

60秒までVercel上で実行できるからといって、BankOSも60秒間いっぱいまで通常処理を実行する設計にはしません。

Network Latency、Event Loop Delay、Response送信、Hosting Runtimeの処理などを考慮する必要があるためです。

なお、Application内のDeadlineはHandler Entryから計測するため、Platformが計測する実行時間の開始点と完全に一致するとは限りません。

この5秒の余裕は安全性を改善するための初期設定であり、強制終了を絶対に防げる保証ではありません。

# **20. すべてを組み合わせたsyncPlaidItem()**

ここまで個別のConceptについて学びました。

最後に、それらを一つのFunctionへ組み込んだ場合の全体像を確認しましょう。

これが今回Codexに実装させているF1の核心です。

## **20.1 実装前の構造**

大幅に簡略化すると、従来の構造は次のような形です。

```
async function syncPlaidItem(input) {
  const lease = await aquireSyncLease(input);

  try {
    const transactions =
      await syncTransactions(input);

    const accounts =
      await fetchPlaidAccounts(input);

    await commitPlaidAccounts(accounts);

    await commitPlaidSync(transactions);

    return {
      status: "succeeded",
    };
  } catch (error) {
    await recordSyncFailure(error);

    return {
      status: "failed",
    };
  } finally {
    await unlockLease(lease.token);
  }
}
```

このFunctionには、既存のLease、Fencing、Atomic Commitなどが存在します。

ただし、時間を管理する仕組みがありません。

## **20.2 実装後の構造**

以下はF1の仕組みを一つにまとめた学習用の擬似実装です。

実際のBankOSでは既存の関数Signature、Error Type、RPC Response、Revoked Protection、Login Required Recoveryなどを使用します。

```
async function syncPlaidItem({
  item,
  plaidClient,
  deadline,
}: SyncItemInput) {
  const CLEANUP_RESERVE_MS = 3000;

  const providerBudget =
    new PhaseBudget(25_000);

  const commitBudget =
    new PhaseBudget(8000);

  const attemptedToken = randomUUID();

  let lease: Lease | undefined;

  let acquisitionUnconfirmed = false;

  let shouldRecordFailure = false;

  let failureCode: string | undefined;

  try {
    // -----------------------------------
    // 1. Lease取得前のAdmission Control
    // -----------------------------------

    deadline.assertCanStart(
      CLEANUP_RESERVE_MS + 4000
    );

    const leaseDeadline = deadline.child(
      4000,
      CLEANUP_RESERVE_MS
    );

    // -----------------------------------
    // 2. Lease取得
    // -----------------------------------

    const acquisition =
      await acquireLeaseWithin({
        itemId: item.id,
        token: attemptedToken,
        deadline: leaseDeadline,
      });

    if (acquisition.kind === "busy") {
      return {
        status: "busy",
      };
    }

    if (
      acquisition.kind === "unconfirmed"
    ) {
      acquisitionUnconfirmed = true;

      return {
        status: "unconfirmed",
      };
    }

    lease = acquisition.lease;

    // -----------------------------------
    // 3. Login Required Recovery
    // -----------------------------------

    if (lease.loginRequired) {
      await verifyItemRecoveryWithin({
        plaidClient,
        lease,
        providerBudget,
        deadline,
      });
    }

    // -----------------------------------
    // 4. Transaction全Page取得
    // -----------------------------------

    const transactions =
      await syncTransactionsWithin({
        plaidClient,
        lease,
        providerBudget,
        deadline,
      });

    // -----------------------------------
    // 5. Account情報取得
    // -----------------------------------

    const accounts =
      await fetchAccountsWithin({
        plaidClient,
        lease,
        providerBudget,
        deadline,
      });

    // -----------------------------------
    // 6. Commit Admission Control
    // -----------------------------------

    deadline.assertCanStart(
      commitBudget.remaining() +
      CLEANUP_RESERVE_MS
    );

    // -----------------------------------
    // 7. Account Commit
    // -----------------------------------

    const accountOutcome =
      await commitAccountsWithin({
        accounts,
        lease,
        commitBudget,
        deadline,
      });

    if (
      accountOutcome.kind === "unconfirmed"
    ) {
      return {
        status: "unconfirmed",
      };
    }

    if (
      accountOutcome.kind === "rejected"
    ) {
      throw new Error(accountOutcome.code);
    }

    // -----------------------------------
    // 8. Transaction Commit
    // -----------------------------------

    const transactionOutcome =
      await commitTransactionsWithin({
        transactions,
        lease,
        commitBudget,
        deadline,
      });

    if (
      transactionOutcome.kind ===
      "unconfirmed"
    ) {
      return {
        status: "unconfirmed",
      };
    }

    if (
      transactionOutcome.kind === "rejected"
    ) {
      throw new Error(
        transactionOutcome.code
      );
    }

    return {
      status: "succeeded",
    };
  } catch (error) {
    // -----------------------------------
    // 9. Error Classification
    // -----------------------------------

    const classified =
      classifySyncError(error);

    shouldRecordFailure = Boolean(lease);

    failureCode = classified.code;

    return {
      status: "failed",
      error: failureCode,
    };
  } finally {
    // -----------------------------------
    // 10. Independent Cleanup
    // -----------------------------------

    if (
      (lease || acquisitionUnconfirmed) &&
      !deadline.expired()
    ) {
      try {
        await cleanupSync({
          deadline,
          leaseToken:
            lease?.token ??
            attemptedToken,
          shouldRecordFailure,
          failureCode,
        });
      } catch {
        // Cleanupの失敗によって
        // 本来の処理結果を隠さない
        logSanitizedError(
          "SYNC_CLEANUP_UNCONFIRMED"
        );
      }
    }
  }
}
```

上記の`Within`という名前のFunctionは、それぞれに対応した時間予算、Admission Control、AbortSignal、Error Classificationを実装することを表しています。

実際には各Commit直前で再度Admission Controlを行い、Outcome-sensitiveな操作の例外を通常の`failed`へ流さないことも必要です。

また、`refreshAccountsFirst=true`の場合にはAccountsを先にCommitする既存フローを維持します。

### **各仕組みの責任**

|Code|実装しているConcept|
|---|---|
|`Deadline.after()`|Overall Deadline|
|`deadline.child()`|Hierarchical Deadline|
|`deadline.assertCanStart()`|Admission Control|
|`PhaseBudget`|累積時間予算|
|`openRequestScope()`|Request Timeout・Cancellation|
|`.abortSignal()`|DB Transport Cancellation|
|`.retry(false)`|SDK Retry制御|
|`attemptedToken`|Lease取得結果不明時のCleanup|
|`classifySyncError()`|Error Classification|
|`kind === "unconfirmed"`|Unknown Outcome Handling|
|`cleanupSync()`|Cleanup Budget|
|`finally`|Resource Lifecycle Management|

## **20.3 異常時のExecution Trace**

ここで、実際にPlaidが応答しなくなった場合をシミュレーションしてみましょう。

## **BankOS F1 — Execution Simulator**

1 / 8

# **0秒**

Item Deadline：40秒

**Item同期開始**

40秒のItem Deadlineを生成。Commit・Cleanup用の時間を予約する。

PostgreSQL — plaid_items

sync_lock_token

NULL

cursor

C0

last_sync_status

未変更

last_sync_error

未変更

Back

ResetNext

通常のactive Itemで、Failure RecordingとCleanupが成功する場合の想定実行例です。

この一連の処理で重要なのは、Providerが正常に動作しなくてもBankOSが正常に異常終了できるということです。

正常終了だけが良いシステム設計ではありません。

**異常発生時に、データの整合性を維持したまま安全に終了できることも、Production-gradeなシステムの重要な要件です。**

# **21. Verification — どうやって正しいことを証明するのか**

実装できることと、正しく実装できたことを証明できることは別です。

今回は主に4層で検証します。

Layer 1 — Unit Test

時間計算・分類・状態遷移

Layer 2 — Real Transport Test

実際のHTTP RequestとSocketの中断

Layer 3 — Real Database Test

Lease・Fencing・Cursor・Atomicity

Layer 4 — HTTP Integration Test

Next.js RouteからProvider・DBまで

## **21.1 Unit Test — Deadlineの検証**

```
import { expect, it } from "vitest";

it("child cannot outlive its parent", () => {
  const parent = Deadline.after(5000);

  const child = parent.child(10_000);

  expect(
    child.expiresAt
  ).toBeLessThanOrEqual(
    parent.expiresAt
  );
});
```

このTestは、子Deadlineが親Deadlineを超えることがないことを検証します。

Cleanup Reserveも同様です。

```
it("preserves reserved cleanup time", () => {
  const parent = Deadline.after(5000);

  const child = parent.child(
    10_000,
    1000
  );

  expect(
    child.expiresAt
  ).toBeLessThanOrEqual(
    parent.expiresAt - 1000
  );
});
```

## **21.2 Fake Timer — 時間を進めるTest**

毎回本当に10秒間待つTestを書いていると、Regression Testが非常に遅くなります。

そこでVitestのFake Timerを使用します。

```
import {
  expect,
  it,
  vi,
} from "vitest";

it("aborts after the request cap", async () => {
  vi.useFakeTimers({
    toFake: [
      "setTimeout",
      "clearTimeout",
      "performance",
    ],
  });

  try {
    const parent =
      Deadline.after(5000);

    const scope = openRequestScope(
      parent,
      1000,
      "PROVIDER_TIMEOUT"
    );

    try {
      expect(
        scope.signal.aborted
      ).toBe(false);

      await vi.advanceTimersByTimeAsync(
        1000
      );

      expect(
        scope.signal.aborted
      ).toBe(true);

      expect(
        scope.signal.reason.code
      ).toBe("PROVIDER_TIMEOUT");
    } finally {
      scope.dispose();
    }
  } finally {
    vi.useRealTimers();
  }
});
```

これにより実際に1秒待つことなく、Timer発動時の挙動を確認できます。

本格的な実装ではMonotonic ClockとTimerをDependency Injectionできる構造にすると、さらに決定的なテストを書きやすくなります。

ただし、ここで証明できるのはSignalがAbortされたということだけです。

実際のHTTP通信が中断されたことまでは証明できません。

## **21.3 Real HTTP Transport Test**

そのため、ローカル上に実際のHTTP Serverを起動してテストします。

構成は以下のとおりです。

**Vitest Test Process**

実際のBankOS Deadline Module

**Plaid SDK / Axios**

インストール済みの実際のTransport

**Local HTTP Server**

127.0.0.1 — 意図的に応答しない

本物のPlaidやProduction Credentialは使用しません。

実装例：

```
import http from "node:http";
import { once } from "node:events";
import type { AddressInfo } from "node:net";

import {
  Configuration,
  PlaidApi,
} from "plaid";

import {
  expect,
  it,
} from "vitest";

it("cancels the actual HTTP connection", async () => {
  let requestCount = 0;
  let resolveClosed!: () => void;

  const socketClosed = new Promise<void>(
    (resolve) => {
      resolveClosed = resolve;
    }
  );

  const server = http.createServer(
    (req, res) => {
      requestCount++;

      req.socket.once("close", () => {
        resolveClosed();
      });

      // 意図的にResponseを返さない
    }
  );

  server.listen(0, "127.0.0.1");

  await once(server, "listening");

  const address =
    server.address() as AddressInfo;

  const client = new PlaidApi(
    new Configuration({
      basePath:
        `http://127.0.0.1:${address.port}`,

      baseOptions: {
        timeout: 15_000,
        headers: {
          "PLAID-CLIENT-ID": "synthetic",
          "PLAID-SECRET": "synthetic",
        },
      },
    })
  );

  try {
    const deadline =
      Deadline.after(3000);

    const start = performance.now();

    await expect(
      providerRequest(
        deadline,
        500,
        (signal) =>
          client.accountsGet(
            {
              access_token: "synthetic",
            },
            { signal }
          )
      )
    ).rejects.toMatchObject({
      code: "PROVIDER_TIMEOUT",
    });

    const elapsed =
      performance.now() - start;

    // 完全一致ではなく実行環境の遅延を考慮
    expect(elapsed).toBeLessThan(2000);

    expect(requestCount).toBe(1);

    // Server側でSocketが閉じられたことを確認
    const observationSignal =
      AbortSignal.timeout(1000);

    await waitUntilAbort(
      socketClosed,
      observationSignal
    );
  } finally {
    const closed = new Promise<void>(
      (resolve, reject) => {
        server.close((error) => {
          if (error) reject(error);
          else resolve();
        });
      }
    );

    server.closeAllConnections();

    await closed;
  }
});
```

このTestの本質は以下の部分です。

```
req.socket.once("close", ...)
```

ApplicationがTimeout Errorを受け取っただけでは、Socketが閉じたことを証明できません。

Server側でも実際にConnectionが閉じられたことを観測します。

これによって、単なるPromise Rejectionではなく、Transport Cancellationが機能したことを証明できます。

実際のテストではこのほか、レスポンスを少量ずつ送信し続けるServer、遅延するServer、複数Connection、Abort済みSignalなども使用します。

## **21.4 Database Integration Test**

既存のBankOSで学んだFencingが、新しいTimeout実装によって壊されていないことも検証する必要があります。

|Scenario|証明すること|
|---|---|
|Provider Timeout|TransactionとCursorが途中で更新されない|
|Sticky Login Required|Timeoutが再認証要求を上書きしない|
|Stale Worker|古いTokenでCommitできない|
|Lease Release|別WorkerのLeaseを解放しない|
|Accounts成功・Transactions失敗|既存のPartial Success Semanticsを維持する|
|Commit Response Loss|成功状態を通常のFailureで上書きしない|
|Cleanup Timeout|未解放LeaseがTTLによって回復可能|

例えば、実際のDatabaseで次のような状態を用意します。

```
Before:

cursor           = C0
sync_lock_token  = Token A
last_sync_status = succeeded
```

Transaction Pagination途中でTimeoutを発生させます。

期待結果：

```
After:

cursor           = C0
sync_lock_token  = NULL
last_sync_status = failed
last_sync_error  = PROVIDER_TIMEOUT
```

重要なことは、`cursor = C0`のままであることです。

取得途中のTransactionをCommitしていないことも実際のDB Queryで確認します。

なお、真のPost-commit Response Lossを検証するには、Database側のCommitが成功したことを独立して確認したうえでClientへのResponseだけを失わせる必要があります。Mock RPCが例外を返すだけでは証明できません。

# **22. Trade-offs — 今回のArchitectureの判断**

今回の設計は、単純にAxios Timeoutを追加する場合と比べて複雑です。

|Design|実装コスト|保護できる範囲|
|---|---|---|
|Axios Timeoutのみ|低い|個別通信の停止・無通信状態|
|Per-request AbortSignal|低〜中|個別通信全体の時間|
|Shared Deadline|中|複数Requestの累積時間|
|Hierarchical Deadline|中〜高|Route・Item・Requestの時間階層|
|Deadline + Commit / Cleanup Budget|高い|異常時のデータ整合性と後処理|
|Durable Job Queue|さらに高い|永続的な非同期処理・Crash Recovery|

なぜ最初からDurable Job Queueを実装しないのかというと、Queueを導入しても、Worker内部で外部通信が永久に停止する問題は残るからです。

```
Job Queue
    ↓
Worker
    ↓
Plaid API
    ↓
応答なし
```

WorkerにもTimeout、Deadline、Cancellationが必要です。

したがって、今回学んだ仕組みはQueueを導入した後も無駄になりません。むしろ将来のBackground Workerを安全に動作させるための基盤になります。

一方、制限が厳しすぎると、正常な処理まで失敗することがあります。特にWebhookの短い時間予算と、50ページのPagination Capは注意が必要です。

Productionで実測したLatencyや同期件数に基づく調整が必要になります。

# **23. これまで学んだConceptとのつながり**

BankOSを通じて、現在までに学んだ仕組みを責任別に整理してみましょう。

**Security**

誰がどのデータへアクセスできるのか。

Authentication

Authorization

RLS

GRANT / REVOKE

Least Privilege

Fail Closed

**Data Integrity**

どのような障害や並行処理でも、不正なデータ変更を防止する。

Atomicity

Transaction

Row Lock

Lease

Fencing

Cursor

Idempotency

Reconciliation

**Reliability — 今回**

外部サービスの障害に対しても、処理を安全に制御する。

Timeout

Deadline

Monotonic Clock

Cancellation

Deadline Propagation

Admission Control

Cleanup Budget

Failure Isolation

Unknown Outcome

**Resilience — 今後の実装**

Processや外部サービスが停止しても、処理を回復・継続できるようにする。

Durable Job Queue

Worker

Atomic Claim

Retry

Exponential Backoff

Jitter

Dead Letter

Crash Recovery

**Infrastructure / Operations — 将来**

完成したApplicationを長期的に安定運用する。

AWS

CI/CD

Observability

Metrics

Logging

Tracing

Backup

Disaster Recovery

このように、これまで学んできた仕組みは個別に存在しているわけではありません。

例えば今回のF1でLeaseやFencingが存在しなければ、Timeoutによって通信を中断した後、古いWorkerが再開してデータを破壊する問題を十分に制御できません。

一方、LeaseやFencingだけでは停止したSocketを解放することはできません。

それぞれが異なる責任を持ち、組み合わせることでSystem全体の安全性が向上します。

# **24. 理解度チェック**

最後に、Obsidianへ学習内容を記録するときや、自分の言葉で説明できるか確認するときのために、理解度チェックを用意します。

まず自分で答えを考えてから、解説を表示してください。

### **F1 Explain-back Challenge**

0 / 16

1. Leaseが300秒で期限切れになるなら、なぜRequest Timeoutが必要なのか？

解説を見る

2. Axios Timeoutを10秒に設定しても、なぜ通信が10秒以上継続する可能性があるのか？

解説を見る

3. AbortController.abort()を呼ぶと、誰が実際にHTTP通信を停止するのか？

解説を見る

4. Promise.raceでTimeoutを実装するだけでは、なぜ不十分なのか？

解説を見る

5. Request TimeoutとOverall Deadlineの違いは何か？

解説を見る

6. なぜDeadlineの計算にperformance.now()を使うのか？

解説を見る

7. なぜ各Functionで新しい25秒のDeadlineを作ってはいけないのか？

解説を見る

8. Pagination途中でTimeoutした場合、なぜDBのCursorを更新してはいけないのか？

解説を見る

9. なぜSupabaseの通信にもDeadlineを適用する必要があるのか？

解説を見る

10. Commit Admission Controlとは何か？

解説を見る

11. DB CommitがTimeoutした場合、なぜ失敗と断定できないのか？

解説を見る

12. なぜLease CleanupにProviderと同じAbortSignalを使用してはいけないのか？

解説を見る

13. なぜFailure RecordingとUnlockの時間予算を分けるのか？

解説を見る

14. なぜWebhook Verification Key取得のTimeoutを401として扱ってはいけないのか？

解説を見る

15. なぜToken ExchangeのTimeout時に無条件でRetryしてはいけないのか？

解説を見る

16. Durable Job Queueを実装しても、なぜ今回のDeadline設計は必要なのか？

解説を見る

自分の言葉で説明できた項目をチェックしてください。

Reset

# **25. 今回の最重要ポイント**

今回の学習内容を一言で表現すると、**Bounded Execution（実行時間を制御できる設計）**です。

Production Systemでは、外部サービスが必ず正常に応答するとは考えません。

Databaseが正常に動作する保証もなく、Network Connectionが維持される保証もなく、Application Processが最後まで実行される保証もありません。

その前提で、

```
処理を開始できる条件を定義する
        ↓
実行時間を制限する
        ↓
期限に達したら中断を要求する
        ↓
操作結果を正しく分類する
        ↓
データの整合性を維持する
        ↓
リソースを解放する
        ↓
安全に終了する
```

というLifecycleを設計します。

これが今回、BankOSに導入しようとしている仕組みの本質です。

なお、今回のコードは監査結果に基づく学習用の設計例であり、Codexの完成コードを確認・コンパイルしたものではありません。実際のSDKにおけるCancellationの伝播、DBのUnknown Outcome、Webhookの正常系Latency、Cleanupの実効性などは、今後の実装レビューとRuntime Verificationで確認します。

Codexの実装結果が返ってきたら、今回学んだConceptを実際のBankOSのSource Codeと照らし合わせることで、設計から実装、そして検証まで一貫して理解できるようになります。