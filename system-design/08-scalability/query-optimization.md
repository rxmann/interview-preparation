# System Design: Query Optimization

> Part of the [System Design](../index.md) series.

---

## Why Query Performance Matters for Scale

A query that takes 500ms at 10 req/s becomes the bottleneck at 1,000 req/s. Database CPU is shared — a slow query holds locks, blocks connection slots, and degrades response times for all other queries. Fixing one slow query can recover more capacity than adding two more app servers.

---

## EXPLAIN ANALYZE — Read the Query Plan

The database optimizer chooses a plan for every query. Reading the plan reveals why it's slow.

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) 
SELECT * FROM orders WHERE customer_id = 42 AND status = 'pending';
```

**Key nodes to look for:**

| Node | Meaning |
|---|---|
| `Seq Scan` | Full table scan — no index used. Usually bad on large tables. |
| `Index Scan` | Used an index. Good. |
| `Index Only Scan` | Used index + data came from index alone (covering index). Best. |
| `Bitmap Index Scan` | Collected matching row locations via index, then read heap. Good for range queries. |
| `Nested Loop` | For each row in outer table, scan inner table. Efficient when outer is small. |
| `Hash Join` | Hash one table, probe it with the other. Good for large joins. |
| `Sort` | Explicit sort step — expensive. Can be avoided with an index on the ORDER BY column. |

**Actual rows vs estimated rows:** if the estimate is wildly off (e.g., estimated 10 rows, actual 1M), the planner picked the wrong plan. Run `ANALYZE` on the table to refresh statistics.

---

## N+1 Query Problem

The most common scalability bug. Fetching a list of N records, then making one query per record for related data:

```python
# N+1: 1 query to get posts + N queries for each author
posts = db.query("SELECT * FROM posts LIMIT 100")  # 1 query
for post in posts:
    post.author = db.query(f"SELECT * FROM users WHERE id = {post.user_id}")  # 100 queries
```

**Fix: JOIN or IN clause**
```sql
-- One query instead of 101
SELECT p.*, u.name, u.email
FROM posts p
JOIN users u ON u.id = p.user_id
LIMIT 100;

-- Or batch fetch and join in application:
user_ids = [p.user_id for p in posts]
users = db.query("SELECT * FROM users WHERE id = ANY($1)", user_ids)
user_map = {u.id: u for u in users}
for post in posts:
    post.author = user_map[post.user_id]
```

ORM lazy loading is the usual culprit. Use eager loading (`include`/`preload`/`joinedload` depending on your ORM) or write explicit JOINs.

---

## Pagination

`OFFSET` pagination is O(N) — the database scans and discards `OFFSET` rows before returning results. At page 500 with page size 20, the DB scans 10,000 rows to skip.

**Cursor-based (keyset) pagination:** use the last seen value as the cursor:

```sql
-- Page 1
SELECT * FROM posts WHERE created_at < NOW()
ORDER BY created_at DESC
LIMIT 20;

-- Page 2: use the last row's created_at as cursor
SELECT * FROM posts WHERE created_at < '2024-11-30 10:15:00'
ORDER BY created_at DESC
LIMIT 20;
```

Always O(log N) with an index on `created_at`. Works well for infinite scrolling. Downside: can't jump to page 500; must paginate forward.

**When OFFSET is acceptable:** small tables, admin UIs where users rarely go beyond page 10, reports where the full dataset is bounded.

---

## Covering Indexes

A covering index includes all columns a query needs, eliminating the heap fetch:

```sql
-- Query: list pending orders for a user
SELECT id, total, created_at FROM orders
WHERE user_id = 42 AND status = 'pending'
ORDER BY created_at DESC;

-- Covering index: (user_id, status) with INCLUDE columns
CREATE INDEX idx_orders_user_status ON orders (user_id, status, created_at DESC)
INCLUDE (id, total);
-- Index-only scan: no heap fetch needed
```

The result: the database reads only the index (much smaller than the table), never touching the main table rows.

---

## Avoiding Common Slow Patterns

**Function on indexed column:**
```sql
-- BAD: can't use index on created_at
WHERE DATE(created_at) = '2024-11-30'

-- GOOD: range query uses the index
WHERE created_at >= '2024-11-30' AND created_at < '2024-12-01'
```

**Leading wildcard:**
```sql
-- BAD: can't use B+tree index (doesn't know the prefix)
WHERE name LIKE '%smith'

-- GOOD: prefix match uses index
WHERE name LIKE 'smith%'

-- For arbitrary substring search, use full-text index (GIN with tsvector)
```

**Implicit type cast:**
```sql
-- BAD: if id is an integer but '42' is a string, the cast prevents index use
WHERE id = '42'

-- GOOD: use the right type
WHERE id = 42
```

**SELECT \*:** fetches all columns including large ones (text, JSON blobs). Increases I/O and network transfer. Select only columns you need, especially across joins.

---

## Query Caching Strategies

**Application-level cache:** cache the result of expensive queries in Redis. Query once, cache for N seconds, return cached result for subsequent requests. Appropriate for data that changes infrequently.

**Materialized views:** a database-maintained snapshot of a complex query. Updated on a schedule or on demand. The query hits the view (a simple table scan on pre-computed data) instead of re-running the complex JOIN + aggregation.

```sql
CREATE MATERIALIZED VIEW monthly_revenue AS
SELECT date_trunc('month', created_at) AS month,
       SUM(total) AS revenue
FROM orders WHERE status = 'completed'
GROUP BY 1;

REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_revenue;
-- CONCURRENTLY: no lock during refresh; needs a unique index on the view
```

**Read replicas:** route read-heavy analytical queries to a read replica. The primary serves writes and latency-sensitive reads; replicas absorb slow reporting queries.

---

## Connection and Query Timeout Hygiene

**Statement timeout:** kill any single query that runs longer than N milliseconds. Prevents one rogue query from holding resources forever.

```sql
SET statement_timeout = '5000';  -- 5 seconds max per query
```

**Lock timeout:** if a query is waiting for a lock and can't acquire it within N ms, fail rather than queue up.

```sql
SET lock_timeout = '1000';  -- 1 second max waiting for a lock
```

**Idle-in-transaction timeout:** a transaction that starts but doesn't commit holds locks. Kill it after N seconds.

```sql
SET idle_in_transaction_session_timeout = '30000';
```

Set these at the application level (via connection configuration) so they apply to all queries without manual intervention. See [03-database/connection-pooling.md](../03-database/connection-pooling.md) for pool-level settings.
