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
