
```javascript
import "server-only";

  

import { SupabaseClient } from "@supabase/supabase-js";

import { syncTransactions } from "./sync";

import { PlaidApi } from "plaid";

import { fetchPlaidAccounts } from "./accounts";

import { persistPlaidAccounts } from "./persitstPlaidAccounts";

import { persistSyncResult } from "./db";

import { aquireSyncLease } from "./syncLease";

import { unlockLease } from "./unlockRelase";

  

interface ArgTypes {

supabase: SupabaseClient;

userId: string;

plaidClient: PlaidApi;

plaidItemUuid: string;

accessToken: string;

refreshAccount: boolean;

}

  

type SyncPlaidItemResult =

| { status: "busy" }

| {

status: "synced";

addedCount: number;

modifiedCount: number;

removedCount: number;

};

  

export async function syncPlaidItem({

supabase,

userId,

plaidClient,

plaidItemUuid,

accessToken,

refreshAccount,

}: ArgTypes): Promise<SyncPlaidItemResult> {

// aquire owner ship and whoever owns owenership gets cursor.

const lease = await aquireSyncLease({ plaidItemUuid, supabase, userId });

  

// if operation is locked

if (!lease.acquired) {

return { status: "busy" as const };

}

  

try {

const { added, modified, removed, cursor } = await syncTransactions(

accessToken,

lease.cursor,

plaidClient,

);

  

// You are renewing accouts as well.

if (refreshAccount) {

// fetch latest accounts

const accounts = await fetchPlaidAccounts(plaidClient, accessToken);

const snapshotTime = new Date().toISOString();

await persistPlaidAccounts({

supabase,

userId: userId,

plaidItemUuid: plaidItemUuid,

accounts,

snapshotTime,

});

}

  

// transaction syncing is integrated to one big db transaction to maintain atomicity

await persistSyncResult({

userId,

itemUuid: plaidItemUuid,

leaseToken: lease.token,

expectedCursor: lease.cursor,

cursor,

added,

modified,

removed,

});

return {

status: "synced" as const,

addedCount: added.length,

modifiedCount: modified.length,

removedCount: removed.length,

};

} finally {

try {

await unlockLease({

plaidItemUuid,

userId,

supabase,

token: lease.token,

});

} catch (error) {

console.error("Failed to release Plaid sync lease", {

plaidItemUuid,

message:

error instanceof Error ? error.message : "Unknown cleanup error",

});

}

}

}
```


## **1. Lease取得（仮押さえ）**

まず、対象の `trunk_room` を確認します。

**取得条件：**

- `status = 'available'`
    
- `lease_expires_at IS NULL` または `lease_expires_at <= 現在時刻`
    

条件を満たしていれば、次の情報をDBに保存します。

|カラム|保存する値|
|---|---|
|`lease_token`|新しく生成したUUID|
|`lease_user_id`|Leaseを取得したユーザーのID|
|`lease_expires_at`|現在時刻 + 15分|

これによって、**誰が、どの部屋を、いつまで仮押さえしているか**が分かります。

重要なのは、条件確認とLease保存を1つの条件付き `UPDATE` で原子的に行うことです。

## **2. 予約確定**

`POST /api/v1/holds/:token/confirm` が届いたら、次の条件を確認します。

1. `lease_token` が一致している
    
2. `lease_user_id` が認証済みユーザーと一致している
    
3. `lease_expires_at > 現在時刻` である
    
4. `status = 'available'` である
    

すべて満たした場合だけ、予約を確定します。

ここでは、以下の操作を**1つのDBトランザクション**で実行します。

```
BEGIN
  ↓
Leaseの有効性を検証し、競合を防ぐ
  ↓
trunk_rooms.status → 'booked'
  ↓
lease_token, lease_user_id, lease_expires_at → NULL
  ↓
bookings に予約情報を INSERT
  ↓
COMMIT
```

途中で `INSERT` が失敗した場合は `ROLLBACK` するため、部屋だけが `booked` になる状態を防ぎます。

## **3. 補足：特に重要な3点**

**① Leaseの有効期限も確認する**

TokenとUser IDが一致していても、15分を過ぎていれば予約できません。

**② 予約確定時も競合制御が必要**

Lease取得と予約確定は別々のHTTPリクエストです。

例えば、予約確定処理と新しいLease取得処理が同時に実行される可能性があります。そのため、予約確定時にも同じ部屋の行に対するロック、条件検証、更新を適切に組み合わせます。

**③** `bookings` **にも一意制約を設定する**

今回のモデルでは1部屋につき確定予約は最大1件なので、`bookings.trunk_room_id` に `UNIQUE` 制約を付けます。

これはアプリケーションのチェックをすり抜けるバグがあっても、DB側で二重予約を拒否する最後の防御です。

## **全体像**

**Available / Leaseなし**

予約可能な状態

Lease取得条件を満たす

**Available / Lease有効**

ユーザーAが15分間仮押さえ

期限切れ

再取得可能

次の取得で上書き

正当な予約確定

Booked

予約情報保存・Lease消去

この設計では、Leaseを保持している間も `status` は `available` のままです。**Leaseの有無と予約確定状態は別々に管理される**という点が重要です。

```typescript
import { Pool } from "pg"; 
const pool = new Pool({ connectionString: process.env.DATABASE_URL, }); 
async function bookRoom( roomId: string, userId: string, leaseToken: string ) { 
    const client = await pool.connect(); 
    try { 
        await client.query("BEGIN"); 
        // 1. Atomically validate the lease and change the room's status. 
        const result = await client.query( 
        `
        UPDATE trunk_rooms SET status = 'booked', lease_token = NULL, leased_by = NULL,          lease_expires_at = NULL WHERE id = $1 AND status = 'available' AND lease_token
        = $2 AND leased_by = $3 AND lease_expires_at > NOW() RETURNING id
        ` , [roomId, leaseToken, userId] ); 
        if (result.rowCount !== 1) { 
            throw new Error("Invalid lease or unavailable room"); } 
        // 2. Create the booking in the SAME transaction. 
        const booking = await client.query( `
          INSERT INTO bookings (room_id, user_id) VALUES ($1, $2) RETURNING id
        ` , [roomId, userId] ); 
        // 3. Commit both changes. 
        await client.query("COMMIT"); 
        return { bookingId: booking.rows[0].id, }; } 
    catch (error) { 
      await client.query("ROLLBACK"); throw error; 
    } finally { 
      client.release(); 
    } 
}
```