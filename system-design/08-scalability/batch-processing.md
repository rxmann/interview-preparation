# System Design: Batch Processing

> Part of the [System Design](../index.md) series.

---

## Batch vs Stream Processing

**Stream processing:** process each event as it arrives, with low latency (milliseconds to seconds). Real-time dashboards, fraud detection, live notifications.

**Batch processing:** accumulate a large dataset, then process it all at once on a schedule. Nightly reports, weekly billing, ML model retraining, ETL pipelines.

The boundary blurs — micro-batching processes small batches every few seconds, giving near-real-time results with batch efficiency.

---

## Why Batch

**Throughput efficiency:** processing records one-at-a-time has overhead per record (function calls, context switches, database round trips). Processing 10,000 records at once amortizes that overhead — bulk DB inserts, vectorized computation, compressed I/O.

**Cost:** batch jobs run during off-peak hours on cheaper preemptible/spot instances. A nightly ETL job doesn't need always-on infrastructure.

**Access to the full dataset:** some computations need all the data (sorting, global aggregations, rank ordering). Stream processing handles these awkwardly; batch handles them naturally.

**Consistency:** batch jobs can read a consistent snapshot at a point in time — no data changes mid-processing. Useful for financial reconciliation, billing, audits.

---

## Anatomy of a Batch Job

```mermaid
flowchart LR
    S[(Source: DB / S3)] --> E[Extract]
    E --> T[Transform / Process]
    T --> L[(Load: DB / S3 / warehouse)]
    L --> N[Notify / trigger downstream]
```

**Extract:** read the input dataset — a database query, S3 object listing, file scan. For large datasets, partition the read to avoid loading everything into memory.

**Transform:** apply business logic, clean data, compute aggregations, join datasets, filter records. The core of the job.

**Load:** write results — to a data warehouse, back to the database, to S3 as Parquet files, or as a report.

**Checkpointing:** for long-running jobs, write intermediate progress so a crash doesn't restart from the beginning. After processing each partition, record the offset; on restart, skip completed partitions.

---

## Partitioning for Parallelism

A single-threaded batch job on 1 billion records is slow. Split the dataset into partitions and process them in parallel:

```
Total dataset: 1 billion rows
  → Partition by user_id % 100
  → 100 workers, each processes 10M rows
  → 100× speedup (minus coordination overhead)
```

**Natural partition keys:** user_id, date, geographic region, record ID range. Choose a key with uniform distribution — if 80% of records have `region = US`, the US worker becomes the bottleneck.

**Map-Reduce:** the classic pattern for parallel batch processing:
- **Map:** apply a function to each record independently (parallelizable)
- **Shuffle:** group intermediate results by key
- **Reduce:** aggregate each group (parallelizable within groups)

Spark, Hadoop, AWS Glue, and dbt run on this model even if they don't expose it explicitly.

---

## Windowing for Time-Series Batches

Batch jobs on time-series data often process data within a time window:

**Tumbling window:** fixed, non-overlapping windows. "Process all events from midnight to midnight." Each event belongs to exactly one window.

**Sliding window:** overlapping windows. "7-day rolling average, computed daily." Each event may appear in multiple windows.

**Session window:** group events by user activity — a window closes after N minutes of inactivity. Each user's session is a separate window of varying length.

---

## Late Arrivals

In real systems, events arrive late — a mobile app goes offline and syncs 2 hours later. The event's timestamp is 2 hours ago, but it arrives now.

**Strategies:**
- **Reprocessing window:** keep the last N hours of data "open" — a late arrival within the window is included. Recompute affected aggregations.
- **Lambda architecture:** maintain a real-time (stream) layer for recent data and a batch layer for historical. The batch layer periodically corrects the stream layer's approximations.
- **Watermark:** advance the "cutoff" for a time window only after a watermark timestamp passes (a signal that all events up to that time have arrived). Tolerate up to W hours of lateness.

---

## Idempotency and Restartability

Batch jobs should be safe to run multiple times on the same data:

- **Idempotent writes:** `INSERT ... ON CONFLICT DO NOTHING` or `INSERT ... ON CONFLICT DO UPDATE` (upsert). Running the job twice produces the same result.
- **Write to a new partition/file:** instead of overwriting, write to a date-partitioned output (`output/date=2024-11-30/`). Re-run overwrites the same partition cleanly.
- **Atomic swap:** write to a temp location, then atomically rename to final location. Consumers either see the old data or the new data, never a partial write.

---

## Scheduling

**Cron:** the simplest scheduler. `0 2 * * *` runs at 2am daily. No retry logic, no dependency management, no alerting built in.

**Workflow orchestrators (Airflow, Prefect, Temporal):** define DAGs (directed acyclic graphs) of tasks with dependencies. Task B runs only after Task A succeeds. Built-in retry, alerting, back-fill for missed runs, dependency visualization.

```python
# Airflow DAG
extract_task >> transform_task >> load_task >> notify_task
```

**Event-driven batch:** instead of a fixed schedule, trigger the job when enough input has accumulated (SQS queue depth > N) or when upstream data is ready (S3 event → Lambda → trigger Glue job).
