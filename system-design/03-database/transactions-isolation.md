# System Design: Transactions & Isolation

> Part of the [System Design](../index.md) series.

---

## What a Transaction Is

A transaction is a group of database operations that execute as a single unit. The database guarantees ACID properties: either all operations commit together, or all are rolled back. See [acid.md](acid.md) for definitions.

---

## Isolation Anomalies

When transactions run concurrently without proper isolation, they can interfere. Each anomaly represents a class of interference:

### Dirty Read

Transaction A reads data that transaction B has written but not yet committed. If B rolls back, A read data that never "existed."

```
T1: UPDATE accounts SET balance = 0 WHERE id = 1;  -- not committed
T2: SELECT balance FROM accounts WHERE id = 1;  → 0  -- dirty read
T1: ROLLBACK;  -- T2 read data that was never valid
```

### Non-Repeatable Read

Transaction A reads a row. Transaction B updates and commits that row. Transaction A reads the row again and gets a different value.

```
T1: SELECT balance FROM accounts WHERE id = 1;  → 100
T2: UPDATE accounts SET balance = 50 WHERE id = 1; COMMIT;
T1: SELECT balance FROM accounts WHERE id = 1;  → 50  -- different!
```

The same query returned different results within the same transaction.

### Phantom Read

Transaction A queries a range of rows. Transaction B inserts (or deletes) a row that falls within that range and commits. Transaction A re-queries and gets a different set of rows.

```
T1: SELECT * FROM orders WHERE user_id = 42 AND status = 'pending';  → 3 rows
T2: INSERT INTO orders (user_id, status) VALUES (42, 'pending'); COMMIT;
T1: SELECT * FROM orders WHERE user_id = 42 AND status = 'pending';  → 4 rows
```

### Write Skew

Each transaction reads some condition, then writes based on what it read. Neither write alone violates a constraint, but together they do.

```
-- Rule: at least one doctor must be on-call at all times
T1: SELECT COUNT(*) FROM doctors WHERE on_call = true;  → 2
T2: SELECT COUNT(*) FROM doctors WHERE on_call = true;  → 2
T1: UPDATE doctors SET on_call = false WHERE id = 1; COMMIT;  -- sees 2, sets one off
T2: UPDATE doctors SET on_call = false WHERE id = 2; COMMIT;  -- also saw 2, sets another off
-- Now 0 doctors on call. Neither transaction alone violated the rule.
```

Write skew only occurs at READ COMMITTED and REPEATABLE READ. Serializable prevents it.

### Lost Update

Two transactions read a value, both modify it based on what they read, and both write back. The second write overwrites the first without incorporating its changes.

```
T1: balance = SELECT balance;  → 100
T2: balance = SELECT balance;  → 100
T1: UPDATE SET balance = 100 + 50;  → 150. COMMIT.
T2: UPDATE SET balance = 100 + 30;  → 130. COMMIT.  -- overwrites T1!
-- Expected: 180. Actual: 130.
```

---

## Isolation Levels

| Level | Dirty Read | Non-Repeatable | Phantom | Write Skew | Lost Update |
|---|---|---|---|---|---|
| Read Uncommitted | ✗ Possible | ✗ | ✗ | ✗ | ✗ |
| Read Committed | ✓ Prevented | ✗ Possible | ✗ | ✗ | ✗ |
| Repeatable Read | ✓ | ✓ Prevented | ✗ Possible* | ✗ | ✓ via MVCC |
| Serializable | ✓ | ✓ | ✓ Prevented | ✓ Prevented | ✓ |

*Postgres's Repeatable Read actually prevents phantoms in practice due to snapshot isolation, though the SQL standard doesn't require it.

**Postgres default is Read Committed.** Most applications work fine here. Use Serializable for financial operations or anything where write skew would be catastrophic.

---

## Locking Strategies

### Pessimistic Locking

Assume conflict will happen. Lock the row before reading it, hold the lock until the transaction commits.

```sql
-- Lock the row for update; other transactions block on this row
SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
COMMIT;
```

`SELECT FOR UPDATE` acquires an exclusive row lock. Other transactions wanting to read or write that row block until the lock is released.

**Use when:** high probability of conflict (same hot rows being updated concurrently — payment processing, inventory decrement).

**Risk:** deadlocks (two transactions waiting on each other's locks). Databases detect and abort one of the deadlocked transactions. Retry in the application.

### Optimistic Locking

Assume conflict is rare. Don't lock. Detect conflict at commit time using a version number.

```sql
-- Read the current version
SELECT balance, version FROM accounts WHERE id = 1;
-- → balance=100, version=5

-- Update only if version hasn't changed
UPDATE accounts SET balance = balance - 100, version = version + 1
WHERE id = 1 AND version = 5;
-- If another transaction already incremented version, this updates 0 rows → retry
```

The application checks whether the UPDATE affected any rows. If not (another transaction changed the version), it retries.

**Use when:** low probability of conflict, long read periods between writes (reading a document for 30 seconds before updating it).

**Risk:** contention under high conflict — many retries, increasing latency. Can degrade to worse performance than pessimistic locking under sustained conflicts.

---

## MVCC (Multi-Version Concurrency Control)

Most modern databases (Postgres, MySQL InnoDB, Oracle) implement isolation using MVCC rather than traditional locking for reads.

**Idea:** instead of locking a row for reads, keep multiple versions of each row. Each transaction sees a consistent snapshot of the database as of its start time. Reads never block writers; writers never block readers.

```
Row versions for accounts id=1:
  version 1: balance=100, created_at=t1, deleted_at=null
  version 2: balance=50,  created_at=t5, deleted_at=null  ← current version
  version 3: balance=80,  created_at=t3, deleted_at=t5    ← old version
```

A transaction that started at time t4 reads version 1 (balance=100); a transaction that started at t6 reads version 2 (balance=50). Same row, different snapshots.

**Garbage collection:** old versions accumulate. Postgres calls this "dead tuples" and removes them with VACUUM. If VACUUM can't keep up with writes, tables bloat with unreachable old versions. `autovacuum` runs automatically but may need tuning on high-write tables.

For more detail, see [mvcc.md](mvcc.md).
