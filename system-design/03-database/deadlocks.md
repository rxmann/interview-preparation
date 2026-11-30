# System Design: Deadlocks

> Part of the [System Design](../index.md) series.

---

## What a Deadlock Is

A deadlock occurs when two (or more) transactions each hold a lock that the other needs, and both are waiting for the other to release. Neither can proceed.

```
T1 holds lock on row A, wants lock on row B
T2 holds lock on row B, wants lock on row A

T1 → waiting for T2
T2 → waiting for T1
                         ← circular wait → deadlock
```

Databases detect deadlocks by periodically checking for cycles in the "wait-for" graph. When a cycle is found, the database picks one transaction to abort (usually the one that did less work) and returns an error. The aborted transaction can retry.

---

## How Deadlocks Happen

**Different lock acquisition orders:**

```sql
-- Transaction 1
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;  -- locks row 1
UPDATE accounts SET balance = balance + 100 WHERE id = 2;  -- waits for row 2

-- Transaction 2 (concurrent)
BEGIN;
UPDATE accounts SET balance = balance - 50 WHERE id = 2;   -- locks row 2
UPDATE accounts SET balance = balance + 50 WHERE id = 1;   -- waits for row 1
-- DEADLOCK
```

Both transactions are waiting for each other's lock.

**Row-level locks from SELECT FOR UPDATE:**

```sql
T1: SELECT * FROM orders WHERE customer_id = 42 FOR UPDATE;
T2: SELECT * FROM orders WHERE customer_id = 42 FOR UPDATE;
-- T2 blocks until T1 commits or rolls back
-- If T1 also tries to lock something T2 holds → deadlock
```

---

## Prevention Strategies

**1. Consistent lock ordering** — always acquire locks in the same order across all transactions. If every transaction locks the lower-ID row first, the circular wait can't form.

```sql
-- Always lock in ascending id order
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;  -- lower id first
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

**2. Acquire all locks upfront** — if a transaction needs multiple rows, lock them all at the start before modifying any.

```sql
-- Lock both rows upfront with a single SELECT FOR UPDATE
SELECT * FROM accounts WHERE id IN (1, 2) ORDER BY id FOR UPDATE;
-- Now modify both
```

The `ORDER BY id` matters: without it, row locking order is non-deterministic (depends on the query plan), which can cause deadlocks even with FOR UPDATE.

**3. Short transactions** — hold locks for the minimum time. Don't do external API calls, user waits, or heavy computation inside a transaction holding locks.

**4. Retry logic** — deadlocks are unavoidable in some systems. Implement automatic retry with exponential backoff for serialization errors.

```python
for attempt in range(max_retries):
    try:
        with db.transaction():
            # do the work
            break
    except DeadlockError:
        if attempt == max_retries - 1:
            raise
        time.sleep(0.1 * (2 ** attempt) + random.random() * 0.1)
```

**5. SKIP LOCKED** — for queue-like patterns (processing jobs, sending notifications), use `SKIP LOCKED` to avoid competing for the same rows.

```sql
SELECT * FROM jobs WHERE status = 'pending'
ORDER BY created_at
LIMIT 10
FOR UPDATE SKIP LOCKED;
```

Workers each grab a non-overlapping set of rows. No deadlock because they never compete for the same rows.

---

## Liveness vs Deadlock

**Deadlock:** circular wait; the database detects and breaks it.

**Livelock:** transactions keep aborting and retrying each other, making no progress. Rare but possible under pathological retry strategies — add jitter to retry delays.

**Starvation:** a transaction keeps getting aborted because other transactions keep taking priority. The retry-and-abort loop continues forever for the unlucky transaction. Avoid by prioritizing longer-waiting transactions or using queuing systems outside the database for sequential processing.

---

## Monitoring Deadlocks

In Postgres, enable deadlock logging:

```
log_lock_waits = on
deadlock_timeout = 1s   # log if waiting > 1s; detect deadlock after this
```

Logged at `ERROR` level with both transactions' queries and lock details. Analyze patterns to find which code paths are deadlocking and apply consistent ordering.

`pg_locks` and `pg_stat_activity` can show currently waiting transactions and what they're waiting for in real time.
