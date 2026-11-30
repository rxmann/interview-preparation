# System Design: CQRS

> Part of the [System Design](../index.md) series.

---

## What CQRS Is

CQRS (Command Query Responsibility Segregation) separates the **write model** (commands that change state) from the **read model** (queries that return data). Instead of one model that handles both, you have two distinct models optimized for their respective concerns.

**Without CQRS:** one data model (the relational schema) serves both writes and complex reads. Reads require JOINs and aggregations on a schema designed for write integrity. Scaling one requires scaling both.

**With CQRS:** the write side accepts commands and enforces business rules. The read side has a separate, pre-computed data store optimized for query patterns — often denormalized, possibly a different database.

---

## The Core Split

```mermaid
flowchart LR
    C["Client"] -->|Command| WS["Write Side\n(Command Handler)"]
    WS --> DB[("Write DB\n(normalized)")]
    WS -->|event| PUB["Event Publisher"]
    PUB --> RS["Read Side\n(Projection Builder)"]
    RS --> RDB[("Read DB\n(denormalized)")]
    C -->|Query| RDB
```

**Commands** express intent to change state: `PlaceOrder`, `UpdateUserProfile`, `CancelSubscription`. They are validated against business rules and either succeed or fail. They return nothing (or an acknowledgment), not data.

**Queries** retrieve data: `GetOrderById`, `ListActiveUsersInRegion`. They touch only the read model. They have no side effects.

---

## Why Separate Them

**Different optimization needs:** writes need ACID transactions, constraint enforcement, and normalized schemas. Reads need fast queries across denormalized data, often with complex aggregations and multiple data sources joined.

**Independent scaling:** reads outnumber writes by orders of magnitude in most systems. With CQRS, you scale read replicas without scaling the write database, and vice versa.

**Tailored read models:** a single normalized write schema might serve 10 different query patterns poorly. With CQRS, you build a separate read model per query pattern — a search index for text search, a Redis sorted set for leaderboards, a materialized view for dashboards.

**Simpler write-side logic:** when writes only need to validate and persist, the write model stays clean. Query complexity stays in the read layer.

---

## Eventual Consistency

The read model is updated asynchronously after a command succeeds. There's a propagation delay — the read model is eventually consistent with the write model.

**Implications:**
- A user places an order, then immediately loads "my orders" — they might not see it yet
- Read-your-writes: route recent reads for the same user to the write database, or return the new data inline with the command response
- Design the UI to handle eventual consistency gracefully (optimistic UI, "pending" states)

---

## CQRS + Event Sourcing

CQRS pairs naturally with event sourcing. The write side appends events; projections (read models) are built from those events. Each read model answers one type of query. See [event-sourcing.md](event-sourcing.md).

But CQRS doesn't require event sourcing. The simplest form is a single relational database with:
- Writes through the application's domain model
- Reads via a materialized view or a read replica with a denormalized schema

---

## When CQRS Is Worth It

CQRS adds operational complexity: two models to maintain, eventual consistency to reason about, synchronization infrastructure.

**Use it when:**
- Read and write workloads scale very differently
- Multiple clients need different read representations of the same data
- Complex query patterns don't map well to the write schema
- You're already building an event-driven system

**Avoid it when:**
- The domain is simple CRUD with no complex reads
- Eventual consistency would create a poor user experience that's hard to work around
- The team is small and the operational overhead isn't justified

A read replica + a few materialized views often achieves 80% of CQRS benefits with 20% of the complexity.
