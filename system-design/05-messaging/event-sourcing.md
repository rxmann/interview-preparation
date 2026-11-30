# System Design: Event Sourcing

> Part of the [System Design](../index.md) series.

---

## What Event Sourcing Is

In a traditional system, the database stores the **current state** of entities. In an event-sourced system, the database stores the **sequence of events** that led to the current state. The current state is derived by replaying events.

**Traditional:** `accounts` table has `balance = 450`. You don't know how it got there.

**Event sourced:** the event log has:
```
AccountCreated { balance: 0 }
MoneyDeposited { amount: 500 }
MoneyWithdrawn { amount: 50 }
```
Replay: 0 + 500 - 50 = 450. The current state is a projection of history.

---

## Why Event Sourcing

**Complete audit log built in:** every change is an event with a timestamp, user, and reason. No separate audit table needed. Perfect for financial systems, healthcare, compliance.

**Temporal queries:** "what was the account balance on November 1st?" — replay events up to that date. Impossible with traditional "overwrite the row" storage.

**Event replay for new features:** add a new read model by replaying all events. You can build projections that answer questions you didn't know you'd need to ask.

**Debugging:** reproduce any bug by replaying events up to the point of failure.

**Decoupled services:** events are the integration contract. Other services subscribe and build their own projections.

---

## The Event Store

Events are immutable — once written, never modified. The event store is an append-only log.

```
event_store table:
id | aggregate_type | aggregate_id | sequence | event_type        | payload                       | occurred_at
1  | Account        | acc_42       | 1        | AccountCreated    | {"owner": "alice", "balance": 0}  | 2024-01-01
2  | Account        | acc_42       | 2        | MoneyDeposited    | {"amount": 500}               | 2024-01-15
3  | Account        | acc_42       | 3        | MoneyWithdrawn    | {"amount": 50}                | 2024-02-01
```

**Aggregate:** the entity whose events are grouped (an account, an order, a subscription). Each aggregate has its own event sequence.

**Rebuilding state:** load all events for an aggregate ID in sequence order, apply them in order to a starting state.

---

## Snapshots

For aggregates with thousands of events, replaying from the beginning is slow. **Snapshots** periodically persist the current state so only events after the snapshot need to be replayed.

```
Snapshot at sequence 500: { balance: 1000, ... }
Events 501–510: [MoneyDeposited, MoneyWithdrawn, ...]

Load: start from snapshot state + replay events 501–510
```

Snapshot every N events (every 50, every 100) to bound replay time.

---

## Projections (Read Models)

Events are the source of truth, but reading raw events for every query is impractical. **Projections** (or read models) are pre-computed views built by consuming the event stream.

```mermaid
flowchart LR
    ES["Event Store"] --> P1["Projection: Account Balances"]
    ES --> P2["Projection: Transaction History"]
    ES --> P3["Projection: Fraud Alerts"]
    P1 --> DB1[("Balance Table")]
    P2 --> DB2[("History Table")]
    P3 --> DB3[("Alerts Table")]
```

Each projection subscribes to events, processes them, and maintains its own read-optimized data store. Multiple projections can represent the same events differently for different query needs.

**Rebuilding a projection:** if you add a new projection (or fix a bug in an existing one), replay all events through the new projection code to build the view from scratch. This is a key advantage over traditional systems — you can build any view retroactively.

---

## Event Sourcing + CQRS

Event sourcing is almost always paired with CQRS:
- **Write side:** validate the command, produce events, append to the event store
- **Read side:** projections built from the event stream, optimized per query

The event store is the write model; projections are the read models. See [cqrs.md](cqrs.md).

---

## Challenges

**Eventual consistency:** projections lag behind the event store. The same consistency trade-offs as CQRS.

**Schema evolution:** events are immutable. If you need to change the structure of an event (a field renamed, a field added), you must handle both old and new schemas in the event handler (upcasting). Version events (`OrderPlaced.v1`, `OrderPlaced.v2`).

**Query complexity:** you can't do an ad-hoc SQL query across the event store for arbitrary data shapes — you need a projection for every query pattern. Discovering a query you need and not having a projection means rebuilding one.

**Eventual read-your-writes:** the user submits a command and immediately tries to read the result. The projection may not have caught up. Mitigate with optimistic UI, inline responses, or reading directly from the event store for immediate consistency.

---

## When to Use Event Sourcing

**Good fit:**
- Financial systems (every cent must be traceable)
- Systems with complex business rules where audit trails are required
- Systems where replaying history for new features is valuable
- Event-driven microservices where events are the primary integration mechanism

**Poor fit:**
- Simple CRUD systems where the current state is all that matters
- Teams without experience reasoning about eventual consistency
- Systems where schema evolution of events adds more pain than the audit log saves

Event sourcing is a significant architectural commitment. Most systems don't need it — a standard relational database with an `audit_log` table solves most audit requirements without the complexity.
