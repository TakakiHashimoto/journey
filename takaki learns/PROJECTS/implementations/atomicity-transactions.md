### 1, Create a container to execute postgres
```sql
> docker run --name postgres -d \
  -p 127.0.0.1:5433:5432 \
  -v postgres-data:/var/lib/postgresql \
  --mount type=bind,source="$PWD/../postgres-password.txt",target=/run/secrets/postgres-password,readonly \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/postgres-password \
  postgres:18
b795f9a9bd4513cdd439d55e4269ac440585051fcddc4f8a70092671e9f4f2d3
takakihashimoto@takakihashimoto-IdeaPad-Slim-3-14ABR8:pts/5-> /data » Projects » 実装力 » atomicity-transaction » workspace (0) 
> docker exec -it postgres psql -U postgres
```

### 2. Once inside the postgres=# , create db and table for this project.
```sql
	CREATE DATABASE atomicity-transaction;
	CREATE TABLE accounts ( id SERIAL PRIMARY KEY, account_name TEXT NOT NULL UNIQUE, balance INT NOT NULL DEFAU
LT 0 CHECK(balance > 0));
```

### 3. Implement
A のアカウントから引く、Bへ追加するを一つのtransactionで実行する
```sql
BEGIN;

-- Step 1: Deduct 300 from A
UPDATE accounts
SET balance = balance - 300
WHERE account_name = 'A';

-- Step 3: Deposit 300 into B
UPDATE accounts
SET balance = balance + 300
WHERE account_name = 'B';

-- Step 4: Finalize the transaction

COMMIT;
```

