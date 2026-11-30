
## Connecting OneSignal to mobile

OneSignal needs a way to know which phone belongs to who.

| Component    | Responsibility                                                    |
| ------------ | ----------------------------------------------------------------- |
| PostgreSQL   | Stores reviews, due dates, and reminder history                   |
| Backend      | Decides when and to whom to send reminders                        |
| OneSignal    | Maps users to their registered devices and requests push delivery |
| Apple/Google | Delivers push messages to the operating system                    |
| Mobile app   | Registers the device and handles notification taps                |

## ================= EX) =================
Your backend queries PostgreSQL and finds:

```
{
  userId: "abc-123",
  dueCount: 1
}
```

It then asks OneSignal:

> Please send a notification to user `abc-123`.

But there's a problem.

How does OneSignal know that `abc-123` is Takaki's phone?

### **OneSignal.login("user_id")**
OneSignal can now associate:

|Application user|OneSignal subscription|
|---|---|
|`abc-123` (Takaki)|Takaki's Android phone|
|`xyz-789` (John)|John's iPhone|
