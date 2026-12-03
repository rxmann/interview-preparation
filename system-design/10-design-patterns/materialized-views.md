# Design Pattern: Materialized Views

> Part of the [System Design](../index.md) series.

---

## What It Is

A materialized view is a precomputed, stored result of a query. Instead of running an expensive aggregation or join at read time, the result is computed once (or incrementally) and stored, so reads are fast lookups.

The tradeoff is freshness: the materialized view may lag behind the source data. The question is always "how stale can this be?"

---

## In Databases

**PostgreSQL materialized view:**

```sql
CREATE MATERIALIZED VIEW order_summary AS
SELECT
    customer_id,
    COUNT(*)           AS order_count,
    SUM(total_amount)  AS lifetime_value,
    MAX(created_at)    AS last_order_at
FROM orders
WHERE status = 'completed'
GROUP BY customer_id;

CREATE UNIQUE INDEX ON order_summary (customer_id);
```

Reads from `order_summary` are instant — a simple indexed lookup instead of a full table scan + group by over millions of orders.

**Refreshing:**

```sql
-- Full refresh (locks the view briefly, replaces all data)
REFRESH MATERIALIZED VIEW order_summary;

-- Concurrent refresh (no lock, can run during reads, requires unique index)
REFRESH MATERIALIZED VIEW CONCURRENTLY order_summary;
```

Schedule refreshes via a cron job or database scheduler. How often depends on your staleness tolerance.

**Limitations of DB materialized views:**
- Full refresh is expensive for large datasets
- Concurrent refresh still requires computing the full result set
- Doesn't support incremental updates natively (some databases do — DuckDB, Materialize, Snowflake)

---

## In Distributed Systems (Read Models)

In event-driven architectures, materialized views are the read models in CQRS. See [cqrs.md](cqrs.md).

The pattern:
1. Events (OrderPlaced, OrderShipped, OrderCancelled) flow through a stream
2. A consumer processes events and updates a denormalized read model in a fast store (Redis, Elasticsearch, DynamoDB)
3. The read model is shaped exactly for the query it serves — no joins needed at read time

```
Write side: orders table (normalized, source of truth)
            ↓ CDC / event stream
Read side:  customer_order_summary (Redis hash, pre-aggregated per customer)
            customer_recent_orders (DynamoDB, latest 10 orders per customer)
            search_index (Elasticsearch, full-text searchable orders)
```

Each read model is optimized for one query pattern. Multiple materialized views from the same source data serve different access patterns at different granularities.

**Invalidation and rebuild:** if the event log is durable (Kafka with long retention, or an event store), you can replay it from the beginning to rebuild any materialized view. This makes schema changes safe: add a new field to events, rebuild the view.

---

## When Materialized Views Shine

- **Expensive aggregations** read frequently: dashboards, analytics summaries, leaderboards
- **Denormalized read models** that need to serve high-read traffic without joins
- **Search indexes**: building an Elasticsearch index from a relational database — the ES index is a materialized view of the data, shaped for full-text search
- **Multi-source aggregations**: combining data from multiple tables or services into one queryable shape

## Tradeoffs

| | Benefit | Cost |
|---|---|---|
| Read performance | Very fast (precomputed) | Storage for the view data |
| Query complexity | Simple reads | Complex write path (refresh/update logic) |
| Freshness | Configurable | Always some staleness |
| Rebuild on schema change | Replayable from source | Rebuild time for large datasets |

**The golden rule:** a materialized view is an optimization. The source of truth remains the underlying data. If the view is lost or becomes corrupt, it can always be rebuilt from the source.
