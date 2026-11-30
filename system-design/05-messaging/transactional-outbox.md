# System Design: Transactional Outbox

> Part of the [System Design](../index.md) series.

---

## The Dual-Write Problem

A service often needs to do two things atomically:
1. Write to its database (save an order)
2. Publish an event to the message queue (notify other services)

These are two separate systems — you can't wrap them in a single transaction. This creates a race condition:

```
BEGIN
  INSERT INTO orders ...  ✓
COMMIT

PUBLISH to queue ...  ✗  (crash here — event never sent)
```

The order is saved but the event is never published. Downstream services (inventory, email, analytics) never hear about the order. The systems are now inconsistent.

**Reversing the order doesn't help:**

```
PUBLISH to queue ...  ✓
BEGIN
  INSERT INTO orders ...  ✗  (crash here — order never saved)
COMMIT
```

Now the event was published but the order doesn't exist.

---

## The Outbox Pattern

**Idea:** write both the business data and the event in the **same database transaction**. A separate process reads committed events from the outbox and publishes them to the queue.

```mermaid
flowchart LR
    A["Application"] -->|single transaction| DB[("Database")]
    DB --- OT["orders table"]
    DB --- Outbox["outbox table"]
    PUB["Publisher Process"] -->|reads| Outbox
    PUB -->|publishes| Q["Message Queue / SNS"]
    PUB -->|marks sent| Outbox
```

**Step 1:** within the same database transaction:
```sql
BEGIN;
  INSERT INTO orders (id, customer_id, total) VALUES (...);
  INSERT INTO outbox (event_type, payload, created_at, sent)
    VALUES ('OrderPlaced', '{"orderId": "42", ...}', NOW(), false);
COMMIT;
```

Either both succeed or both fail. The database is the source of truth.

**Step 2:** a background publisher process polls the outbox table for `sent = false` rows and publishes them to the queue. After a successful publish, it marks the row as sent (or deletes it).

---

## Publisher: Polling vs CDC

**Polling publisher:** a background job queries `SELECT * FROM outbox WHERE sent = false LIMIT 100` on a schedule (every second, every 500ms). Simple to implement.

**Downsides of polling:** adds load to the database, minimum latency is bounded by the poll interval, contention if multiple publisher instances run simultaneously (need row-level locking or `SELECT FOR UPDATE SKIP LOCKED`).

**CDC (Change Data Capture):** the publisher reads the database's replication log (Postgres WAL, MySQL binlog) rather than polling the table. Debezium is the standard tool — it streams row-level changes from the WAL and publishes them to Kafka or directly to SQS/SNS.

```
Postgres WAL → Debezium → Kafka → Consumer services
```

**CDC advantages:** no database polling load, sub-second latency, ordered delivery, replayable. Used by companies at scale (Airbnb, Shopify, LinkedIn). More operational complexity (Debezium + Kafka cluster or managed connector).

---

## Guarantees

The outbox pattern guarantees **at-least-once delivery** — the event will eventually be published. It does not guarantee exactly-once. If the publisher crashes after publishing but before marking the event as sent, it will re-publish on restart. Consumers must be idempotent. See [idempotency.md](idempotency.md).

---

## Outbox Table Schema

```sql
CREATE TABLE outbox (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_type  TEXT NOT NULL,
  payload     JSONB NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  sent_at     TIMESTAMPTZ,
  attempts    INT NOT NULL DEFAULT 0
);

CREATE INDEX idx_outbox_unsent ON outbox (created_at) WHERE sent_at IS NULL;
```

---

## Outbox vs Saga

The outbox pattern solves **dual-write reliability** (database + queue in one atomic step). Sagas solve **distributed transactions across multiple services**. They're complementary: each step in a saga can use the outbox pattern to reliably publish its events.

---

## Alternatives

**Two-phase commit (2PC):** distributed transaction protocol that spans the database and the message broker. Provides atomicity without an outbox. In practice, 2PC is rarely used — most brokers don't support XA transactions, and 2PC has blocking failure modes. See [saga.md](saga.md) for the full 2PC vs saga comparison.

**Idempotent writes + retry:** publish first, write second, retry on failure. Only viable if the publish is idempotent and the write can tolerate a brief window of inconsistency.
