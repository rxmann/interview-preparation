# System Design: SQL vs NoSQL

> Part of the [System Design](../index.md) series.

---

## Relational Databases (SQL)

Relational databases store data in tables with rows and columns. The schema is defined upfront — every row in a table has the same columns. Tables relate to each other through foreign keys; JOINs combine them at query time.

**Examples:** PostgreSQL, MySQL, SQLite, SQL Server, Aurora

### Strengths

- **ACID transactions** — multiple operations succeed or fail atomically, with strict consistency. Critical for financial systems, inventory, anything where partial updates are dangerous.
- **Flexible queries** — arbitrary SQL: JOINs across tables, aggregations, subqueries, window functions. The database optimizes the query plan.
- **Strong consistency** — reads always return the latest committed data (by default).
- **Mature ecosystem** — decades of tooling, ORMs, migration frameworks, DBA knowledge.
- **Normalization** — data lives in one place; updates propagate automatically.

### Weaknesses

- **Schema changes are painful** — `ALTER TABLE` on a 500M-row table can lock the table for hours. Requires careful migration planning.
- **Horizontal scaling is hard** — sharding a relational database requires application-level changes; JOINs across shards don't work. Read replicas scale reads, not writes.
- **Impedance mismatch** — object graphs in code don't map cleanly to tables. ORMs add abstraction but can generate N+1 queries.

---

## NoSQL Databases

NoSQL is an umbrella term for databases that don't use the relational model. They trade some SQL features for scalability, flexibility, or specialized access patterns.

### Document Stores

Store semi-structured JSON/BSON documents. Each document can have different fields.

**Examples:** MongoDB, Firestore, CouchDB, DynamoDB (sort of)

```json
{
  "_id": "user_42",
  "name": "Alice",
  "address": { "city": "NYC", "zip": "10001" },
  "tags": ["premium", "beta"]
}
```

**Good for:** user profiles, product catalogs, content management, any data that naturally has variable structure or nested objects. Avoids JOINs by embedding related data in a single document.

**Weak at:** multi-document transactions (improving, but not SQL-class), complex queries across fields, relationships between documents.

### Key-Value Stores

The simplest NoSQL model: `get(key)`, `set(key, value)`, `delete(key)`. Extremely fast lookup, O(1) in most implementations.

**Examples:** Redis, DynamoDB (pure KV mode), Memcached

**Good for:** caching, session storage, rate limit counters, feature flags, leaderboards (Redis sorted sets).

**Weak at:** anything requiring queries by value, relationships, or structure.

### Wide-Column Stores

Rows are identified by a key; columns can vary per row and are grouped into column families. Optimized for high-write throughput and time-series-style access patterns.

**Examples:** Cassandra, HBase, Bigtable

**Good for:** IoT telemetry, time-series data, activity feeds, write-heavy workloads at massive scale. Cassandra can handle millions of writes per second across a cluster.

**Weak at:** ad hoc queries, JOINs, strong consistency (Cassandra is eventual by default), low-latency reads of arbitrary data.

### Graph Databases

Data is modeled as nodes (entities) and edges (relationships). Traversing relationships is first-class — the database is built around it.

**Examples:** Neo4j, Amazon Neptune, TigerGraph

**Good for:** social networks (friends-of-friends), fraud detection (connected transactions), recommendation engines, knowledge graphs.

**Weak at:** anything that isn't relationship-traversal-heavy. High overhead for simple CRUD.

---

## Comparison Table

| | SQL (Relational) | Document | Key-Value | Wide-Column | Graph |
|---|---|---|---|---|---|
| Schema | Strict, upfront | Flexible | None | Flexible | Flexible |
| ACID | Full | Limited | No | No | Varies |
| Scaling | Vertical + read replicas | Horizontal | Horizontal | Horizontal | Vertical |
| Query flexibility | High (SQL) | Medium | Low | Low | Relationship traversal |
| JOINs | Native | Embedding | No | No | No |
| Consistency | Strong | Eventual/tunable | Eventual | Tunable | Varies |
| Use case | Transactions, reporting | Flexible documents | Caching, sessions | Writes at scale | Relationships |

---

## How to Choose

**Choose SQL when:**
- You need ACID transactions across multiple entities (payments, inventory)
- Data is well-structured and schema is stable
- You need complex analytical queries or reporting
- Relationships between entities are important

**Choose NoSQL when:**
- You need to scale writes horizontally beyond what a single primary can handle
- Schema is fluid or varies per record (product catalog with varying attributes)
- Access patterns are known and simple (get by user ID, get latest N events)
- Specific data model fits better: graph, time-series, document

**Common hybrid:** use PostgreSQL for transactional data and Redis for caching and sessions. Run Cassandra for time-series telemetry alongside a relational DB for user accounts.
