# System Design: MVCC

> Part of the [System Design](../index.md) series.

---

## What MVCC Is

MVCC (Multi-Version Concurrency Control) is the mechanism most relational databases use to allow concurrent reads and writes without readers blocking writers or writers blocking readers.

The core idea: instead of locking a row when writing, keep the old version alongside the new one. Readers see the version that was current when their transaction started. Writers create new versions. No reader ever blocks a writer; no writer ever blocks a reader.

---

## How Postgres Implements MVCC

Every row in Postgres has two hidden system columns:

- **`xmin`:** the transaction ID (XID) that created this row version
- **`xmax`:** the transaction ID that deleted/updated this row version (0 if the row is still current)

When a transaction begins, it records its XID and the set of in-progress transactions (the "snapshot"). When reading a row, Postgres checks:
1. `xmin` must be committed and must be before or equal to the snapshot (this version existed when the transaction started)
2. `xmax` must be 0, in-progress, or committed after the snapshot (this version hasn't been deleted yet from this transaction's perspective)

```
Transaction T10 starts (snapshot: {T8=committed, T9=in-progress})

Row versions for accounts id=1:
  xmin=T8, xmax=0,   balance=100   ← visible to T10 (T8 committed before snapshot)
  xmin=T9, xmax=0,   balance=50    ← NOT visible (T9 was in-progress when T10 started)
```

T10 sees balance=100. When T9 commits, T10 still sees 100 (its snapshot doesn't include T9's commit). A new transaction T11 would see 50.

---

## Write Operations Under MVCC

**UPDATE:** doesn't modify the row in place. It:
1. Sets `xmax` on the old version (marks it deleted by this XID)
2. Inserts a new row version with `xmin = current XID` and the new values

**DELETE:** sets `xmax` on the current row version.

**INSERT:** inserts a new row with `xmin = current XID`.

This means a heavily updated table accumulates many row versions. Old versions with `xmax` set are "dead tuples" — invisible to any current transaction but still occupying space.

---

## Vacuum

Postgres's VACUUM process reclaims space occupied by dead tuples. It:
1. Scans for rows where `xmax` is an XID older than the oldest active transaction (safe to delete — no active transaction can see them)
2. Marks that space as free for reuse
3. Updates the visibility map (which pages contain only live rows, safe to skip in full-table scans)

**VACUUM vs VACUUM FULL:**
- `VACUUM` reclaims dead tuples and marks space as reusable, but doesn't shrink the file on disk (space is reused for new writes)
- `VACUUM FULL` rewrites the whole table, compacting it and returning disk space to the OS — requires an exclusive lock (downtime for large tables)

**Autovacuum** runs automatically in the background. For high-write tables, it may need aggressive tuning (`autovacuum_vacuum_cost_delay`, `autovacuum_vacuum_scale_factor`) to keep up. If it falls behind, table bloat and transaction ID wraparound become risks.

**Transaction ID wraparound:** XIDs are 32-bit integers — they wrap around after ~2 billion transactions. If VACUUM doesn't keep up with aging row versions, the database will freeze (enter "safety shutdown" mode) to prevent XID wraparound data corruption. Monitor `pg_stat_user_tables.n_dead_tup` and `age(datfrozenxid)` in production.

---

## MVCC and Isolation

MVCC directly implements snapshot-based isolation:

- **Read Committed:** each statement gets a fresh snapshot of committed rows.
- **Repeatable Read:** the whole transaction gets one snapshot at its start. Reads within the transaction always see the same state.
- **Serializable (SSI):** Postgres's SSI implementation tracks read/write dependencies between transactions and aborts those that would produce a non-serializable execution.

---

## Write Skew and Predicate Locking

MVCC alone doesn't prevent write skew (see [transactions-isolation.md](transactions-isolation.md)). To detect write skew, Postgres's Serializable uses **Serializable Snapshot Isolation (SSI)**, which tracks:

- Which transactions read which rows or ranges (read sets)
- Which transactions wrote which rows (write sets)
- Whether any two concurrent transactions have a read-write dependency cycle

If a cycle is detected, one transaction is aborted with a serialization failure. The application retries.

The tradeoff: SSI adds tracking overhead and can produce spurious aborts under high concurrency. For most workloads, Repeatable Read is a better cost/benefit tradeoff than Serializable.

---

## MVCC in Other Databases

- **MySQL InnoDB:** uses undo logs to reconstruct old row versions. Similar concept; the undo log plays the role of Postgres's old row versions.
- **Oracle:** uses undo segments (rollback segments) for old versions; committed rows are overwritten in place and old versions rebuilt from undo on demand.
- **CockroachDB, TiDB:** distributed databases implement MVCC at the key-value storage layer with explicit version timestamps.
