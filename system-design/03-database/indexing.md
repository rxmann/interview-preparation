# System Design: Indexing

> Part of the [System Design](../index.md) series.

---

## Why Indexes Exist

Without an index, finding a row requires scanning every row in the table (sequential scan). For a 100M-row table, that's 100M comparisons. With an index on the search column, the database navigates a tree structure to the matching rows in O(log N) operations — typically 3–4 comparisons regardless of table size.

**Cost:** indexes speed up reads but slow down writes — every INSERT, UPDATE, or DELETE must also update each index on the table. Too many indexes is a real problem on write-heavy tables.

---

## B+Tree Index (Default)

The B+Tree is the standard index structure in Postgres, MySQL, and most relational databases.

```
                [50]
              /       \
          [25]         [75]
         /    \       /    \
      [1-24] [25-49] [50-74] [75-99]
         ↕       ↕       ↕       ↕
      (linked leaf pages for range scans)
```

**Key properties:**
- **Balanced** — every leaf is the same depth; query time is predictable
- **Sorted** — data in leaves is in key order, making range queries efficient
- **Leaf page linking** — leaves form a doubly-linked list; range scans (`BETWEEN`, `>`, `<`) traverse leaves without going back up the tree

**Rule of thumb for capacity:** a 3-level B+tree with order 100 can hold ~1 million entries; a 4-level tree ~100 million. In practice, Postgres typically traverses 3–4 levels even for a 64M-row table.

**Supports:** equality (`=`), range (`<`, `>`, `BETWEEN`), prefix matching (`LIKE 'abc%'`), `ORDER BY`, `GROUP BY`.

**Does not support:** suffix/substring matching (`LIKE '%abc'`), case-insensitive equality without a functional index, full-text search.

---

## Composite (Multi-Column) Index

An index on multiple columns: `CREATE INDEX idx ON orders (user_id, created_at)`.

**Leftmost prefix rule:** the index is usable if queries filter on a prefix of the index columns, in order.

| Query | Uses `(user_id, created_at)` index? |
|---|---|
| `WHERE user_id = 42` | ✓ Yes |
| `WHERE user_id = 42 AND created_at > '2024-01-01'` | ✓ Yes |
| `WHERE created_at > '2024-01-01'` | ✗ No — skips the first column |
| `WHERE user_id = 42 ORDER BY created_at` | ✓ Yes — sorts are free |

**Column order matters:** put equality conditions first, then range conditions. An index on `(status, created_at)` can filter by `status = 'active'` then scan the date range. An index on `(created_at, status)` can't efficiently filter both — it would scan all dates looking for a specific status.

---

## Index Types

**Covering index:** an index that contains all columns the query needs — the database can answer the query from the index alone without touching the table (heap). This is an "index-only scan."

```sql
-- Query: SELECT name, email FROM users WHERE status = 'active';
-- Covering index:
CREATE INDEX idx ON users (status) INCLUDE (name, email);
```

**Partial index:** an index with a `WHERE` clause — only indexes rows meeting the condition.

```sql
CREATE INDEX idx ON orders (created_at) WHERE status = 'pending';
```

Smaller index (only pending orders), faster inserts for completed orders (no index update), queries on pending orders are fast.

**Functional (expression) index:** index on the result of an expression.

```sql
CREATE INDEX idx ON users (lower(email));
-- Enables case-insensitive lookups: WHERE lower(email) = 'alice@example.com'
```

**Hash index:** O(1) equality lookups. Faster than B+tree for `=` only, but useless for ranges or sorts. Rarely worth the tradeoff — B+tree is fast enough for equality and much more flexible.

**Full-text index (GIN/GiST):** supports natural language search over text. `tsvector` in Postgres. Use for search boxes, not for exact string matches.

---

## Selectivity and Index Usefulness

Selectivity = fraction of rows that match a predicate. High selectivity = few rows match = index is useful.

A `boolean` column (true/false) has low selectivity — if 60% of rows are `active`, an index on `status` will be ignored for `WHERE status = 'active'` (the database prefers a sequential scan). A partial index or composite index with higher-selectivity leading columns helps.

**The planner decides:** databases use statistics (histogram of column values) to estimate how many rows match a predicate and choose between index scan, bitmap index scan, and sequential scan. Run `ANALYZE` after bulk loads to update statistics. Use `EXPLAIN ANALYZE` to see the actual plan.

---

## Write Overhead

Every index adds overhead to writes. An INSERT into a table with 5 indexes updates 6 structures (the table + 5 indexes). Composite indexes have more overhead than single-column indexes. Wide indexes (many INCLUDE columns) have more overhead than narrow ones.

**On bulk loads:** drop indexes before loading, then rebuild. Building an index on a full table in one pass is faster than incremental updates during the load.

**Unused indexes** are pure cost. Postgres tracks index usage in `pg_stat_user_indexes`. An index with 0 scans after months of operation should be dropped.

---

## Index Anti-Patterns

- **Index on every column** — too many indexes slow writes; the query planner also has to evaluate more paths.
- **Leading column is low-selectivity** — an index on `(active, user_id)` where `active` has only 2 values is barely better than indexing `(user_id)` alone.
- **Index on a column always used with CAST** — `WHERE CAST(id AS text) = '42'` can't use an index on `id` (integer). Index the expression instead.
- **Missing index on foreign key** — Postgres doesn't auto-index FKs. Deleting a referenced parent row does a sequential scan on the child table without an index.
