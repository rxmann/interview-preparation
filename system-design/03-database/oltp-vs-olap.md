# System Design: OLTP vs OLAP

> Part of the [System Design](../index.md) series.

---

## Two Completely Different Workloads

**OLTP (Online Transaction Processing):** the database your application runs on. It powers user-facing features — placing orders, updating profiles, sending messages. Thousands to millions of small, fast transactions per second, each touching a few rows.

**OLAP (Online Analytical Processing):** the database your analysts and data scientists run on. It answers business questions — "how many orders did we get last month, by region, for products over $50?" Each query scans millions to billions of rows, aggregates them, and returns a summary.

Running OLAP queries on your production OLTP database is a bad idea: a 30-second full-table analytical scan holds locks and saturates I/O, degrading response times for your users.

---

## Comparison Table

| | OLTP | OLAP |
|---|---|---|
| **Purpose** | Power the application | Answer business questions |
| **Query pattern** | Many small reads/writes per row | Few large scans, aggregations |
| **Data volume per query** | Rows | Millions to billions of rows |
| **Concurrency** | High (thousands of users) | Low (analysts, batch jobs) |
| **Data freshness** | Real-time (current state) | Delayed (hourly, daily ETL) |
| **Schema style** | Normalized (3NF) | Star/snowflake schema (denormalized) |
| **Storage format** | Row-oriented | Column-oriented |
| **Index style** | B+tree on PK and FK | Bitmap, range, columnar min/max |
| **Write pattern** | Frequent small writes | Bulk loads (ETL) |
| **Examples** | PostgreSQL, MySQL, Aurora | Redshift, BigQuery, Snowflake, ClickHouse |

---

## Star Schema (OLAP Data Modeling)

OLAP databases typically use a **star schema**: one large **fact table** at the center (events/transactions — the things that happened) surrounded by **dimension tables** (the attributes of those things).

```
           [dim_customer]
                 |
[dim_product] — [fact_orders] — [dim_time]
                 |
           [dim_geography]
```

**Fact table:** `fact_orders(order_id, customer_id, product_id, time_id, geo_id, quantity, revenue)` — one row per order, mostly foreign keys and numeric measures.

**Dimension table:** `dim_customer(customer_id, name, email, segment, country)` — attributes for filtering and grouping.

**Why denormalized?** JOINs are expensive on billions of rows. By pre-joining dimension attributes into wide tables (or accepting the star JOIN at query time), OLAP databases optimize for read performance over write efficiency.

---

## The ETL Pipeline

OLTP data flows into the data warehouse through ETL (Extract, Transform, Load):

```mermaid
graph LR
    P[(OLTP Postgres)] -->|CDC / periodic dump| E[Extract]
    E --> T[Transform / clean / model]
    T --> L[(Data Warehouse)]
    L --> A[Analysts / BI Tools]
```

**Extract:** copy data from the OLTP database (full dump, incremental by updated_at, or CDC via WAL streaming).

**Transform:** clean the data, join tables, compute derived fields, enforce consistent types, build the star schema.

**Load:** bulk insert into the warehouse.

**ELT** (Extract, Load, Transform) is the modern variant: load raw data first, then transform inside the warehouse using SQL. Warehouses like BigQuery and Snowflake are powerful enough to run transformations at scale. dbt is the standard tool for managing these SQL transformations.

---

## When to Build a Data Warehouse

Don't build one on day one. Use it when:
- Analytical queries are affecting production OLTP performance
- Reporting needs data from multiple services (the warehouse becomes the join point)
- Historical trend analysis needs months or years of data that's too slow to query in OLTP
- Self-serve analytics is needed by non-engineers (BI tools like Looker, Metabase)

A common intermediate step: a read replica for analytics. Faster to set up than a full warehouse, but still row-oriented (slow on full scans) and still on the same schema as OLTP (messy for analysts).
