# System Design: Row vs Columnar Storage

> Part of the [System Design](../index.md) series.

---

## Row-Oriented Storage

Traditional databases store data row by row. All columns for a single row are stored contiguously on disk.

```
Disk layout:
[id=1, name="Alice", age=30, city="NYC"] [id=2, name="Bob", age=25, city="LA"] ...
```

**Optimal access pattern:** reading all columns for a specific row. This is what OLTP does — fetch one user's profile, one order's details.

**Inefficient for:** reading one column across many rows. To get the average age of all users, the database reads every row (including name and city fields you don't need) just to extract the age.

---

## Columnar Storage

Column-oriented databases store each column's values together. All values for `age` are stored contiguously; all values for `city` are stored contiguously; and so on.

```
Disk layout:
age column:  [30, 25, 28, 35, ...]
city column: ["NYC", "LA", "NYC", "SF", ...]
```

**Optimal access pattern:** reading one or a few columns across many rows — exactly what analytics queries do.

```sql
-- Only reads the `revenue` column; ignores all others
SELECT SUM(revenue) FROM orders WHERE year = 2024;
```

The database reads only the `revenue` and `year` columns from disk, skipping everything else. For a table with 50 columns, that's potentially a 50× reduction in I/O.

---

## Why Columnar Compresses Better

Values in the same column tend to be similar or repeat — `city` might be "NYC" thousands of times; `status` might be "completed" for 90% of rows. This homogeneity makes columnar data compress dramatically better than row data.

**Run-length encoding (RLE):** instead of storing "completed, completed, completed, completed...", store "completed × 10,000". This is straightforward when the same value appears in many consecutive rows.

**Dictionary encoding:** replace repeated strings with small integer codes. "New York City" (13 bytes) → `1` (1 byte). The column stores integers; the dictionary maps codes to values.

**Bit packing:** low-cardinality integer columns (status codes, enum values) can be packed into fewer bits.

**Result:** columnar databases routinely achieve 5–10× compression on analytical data, drastically reducing both storage cost and I/O bandwidth.

---

## Vectorized Execution

Columnar databases process data in batches rather than row by row. A vectorized SUM operation applies SIMD CPU instructions to process 256 or 512 values per instruction cycle. Modern CPUs can sum a column of 100M integers in milliseconds using AVX-512.

Row-oriented databases process one row at a time through the same execution engine — no SIMD, no batch I/O, much more function-call overhead.

---

## Comparison

| | Row-Oriented | Columnar |
|---|---|---|
| Storage layout | Row by row | Column by column |
| Optimal for | OLTP: fetch a few specific rows | OLAP: scan many rows, few columns |
| Write efficiency | High (append one row) | Lower (must update each column file) |
| Read efficiency for point queries | High | Low (must read multiple column files and reassemble) |
| Read efficiency for aggregations | Low (reads unused columns) | High (reads only needed columns) |
| Compression | Moderate | Excellent |
| Vectorization | Limited | Native |
| Examples | PostgreSQL, MySQL | Redshift, BigQuery, Snowflake, ClickHouse, Parquet files |

---

## Hybrid: PAX and HTAP

**PAX (Partition Attributes Across):** stores data in row groups, but within each group, stores columns together. This is what Apache Parquet uses. You get columnar benefits for analytics while maintaining locality for sequential row reads.

**HTAP (Hybrid Transactional/Analytical Processing):** a single database that handles both OLTP and OLAP workloads. Achieved by maintaining both row and columnar representations internally and routing queries to the appropriate format. Examples: TiDB, SingleStore, Aurora with parallel query.

In practice, most organizations still separate OLTP (row-oriented) and OLAP (columnar) databases rather than using HTAP — simpler to operate, easier to scale each workload independently.
