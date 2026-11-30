# System Design: ACID

> Part of the [System Design](../index.md) series.

---

## What ACID Means

ACID is a set of four properties that relational databases guarantee for transactions. A **transaction** is a group of operations (reads and writes) that the database treats as a single unit.

---

## A — Atomicity

**All or nothing.** Either every operation in the transaction succeeds, or none of them do. There is no partial commit.

**Example:** transferring $100 from account A to account B requires two writes: debit A, credit B. Atomicity guarantees that if the debit succeeds but the credit fails (server crash, network error), the debit is rolled back. The money doesn't disappear.

**Implementation:** the database writes changes to a WAL (Write-Ahead Log) or undo log before applying them. On crash, it uses the log to roll back incomplete transactions.

---

## C — Consistency

**The database moves from one valid state to another.** Consistency means all defined constraints, rules, and invariants hold before and after every transaction. If you have a `NOT NULL` constraint, a foreign key constraint, or a `CHECK` constraint, no transaction can leave the database violating them.

**Note:** "C" in ACID is different from "C" in CAP. ACID consistency is about database-level invariants. CAP consistency is about distributed systems seeing the same data.

**Example:** a constraint that account balances must be ≥ 0 is enforced. A transaction that would bring a balance below zero is rejected.

---

## I — Isolation

**Concurrent transactions don't interfere with each other.** The result of running transactions concurrently is the same as running them one at a time (serially), from the perspective of each individual transaction.

In practice, full isolation (serializability) is expensive. Databases offer configurable isolation levels that trade isolation guarantees for performance:

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|---|
| Read Uncommitted | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Possible |
| Serializable | Prevented | Prevented | Prevented |

**Dirty read:** reading data another transaction hasn't committed yet. That transaction might roll back — you read data that never "existed."

**Non-repeatable read:** reading the same row twice in a transaction returns different values because another transaction committed a change between reads.

**Phantom read:** a range query run twice in a transaction returns different rows because another transaction inserted or deleted rows matching the predicate between reads.

**Most applications use Read Committed** (Postgres default). Financial applications often need Serializable or Repeatable Read.

---

## D — Durability

**Once committed, data survives crashes.** A transaction marked as committed will not be lost even if the server crashes immediately after the commit acknowledgment.

**Implementation:** the database writes the commit to durable storage (disk with fsync, or a WAL) before confirming to the client. This is why databases can be slow on writes — `fsync` is expensive. Disabling fsync (dangerous) can make Postgres 10× faster but loses durability.

**Durability scope:** durability is per-node. It doesn't protect against disk failure or datacenter loss — that's what replication and backups are for.

---

## Transactions in Practice

```sql
BEGIN;
  UPDATE accounts SET balance = balance - 100 WHERE id = 'alice';
  UPDATE accounts SET balance = balance + 100 WHERE id = 'bob';
  -- if either fails, both are rolled back
COMMIT;
```

**Savepoints** allow partial rollback within a transaction:

```sql
BEGIN;
  INSERT INTO orders ...;
  SAVEPOINT before_payment;
  UPDATE accounts SET balance = balance - total ...;
  -- if payment fails:
  ROLLBACK TO before_payment;
  -- order is preserved, payment is undone
COMMIT;
```

---

## Two-Phase Commit (2PC) for Distributed Transactions

ACID is easy on a single node. Across multiple databases or services, maintaining atomicity requires coordination.

**2PC** uses a coordinator:

```
Phase 1 — Prepare:
  Coordinator → all participants: "Can you commit?"
  Each participant: writes changes to log, responds "YES" or "NO"

Phase 2 — Commit/Abort:
  If all YES → Coordinator: "COMMIT"
  If any NO  → Coordinator: "ABORT"
```

**Problems with 2PC:**
- **Blocking:** if the coordinator crashes after Phase 1, participants are stuck holding locks waiting for Phase 2 — indefinitely.
- **Performance:** two round trips to all participants before anything commits.

This is why distributed systems often use **sagas** (see messaging section) instead: a sequence of local transactions with compensating transactions for rollback, trading atomicity for availability and performance.
