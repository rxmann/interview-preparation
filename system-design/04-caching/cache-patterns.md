# System Design: Cache Patterns

> Part of the [System Design](../index.md) series.

---

## Cache-Aside (Lazy Loading)

The most common pattern. The application owns the logic entirely:

1. Check the cache for the key.
2. **Hit** — return the cached value.
3. **Miss** — query the database, store the result in the cache with a TTL, return the result.
4. **Write** — delete the affected cache key (not update it).

```mermaid
flowchart LR
    App --> Cache
    Cache -->|hit| App
    Cache -->|miss| DB[(Database)]
    DB --> Cache
    DB --> App
```

**What it solves:** simple to reason about, the app still works if the cache goes down (just slower), and you only cache what gets requested — no wasted space for cold data.

**When to use:** default choice for most read-heavy workloads. API responses, user profile lookups, product catalog data.

**Tradeoffs:**
- Cold-start penalty: the first request for each key always hits the database.
- If cache goes down and comes back empty, all traffic flows to the database temporarily — can overload it.
- Cache logic is spread through application code (every read + every write).

---

## Read-Through

The application always talks to the cache. On a miss, the **cache itself** fetches from the database using a configured data loader, stores the result, and returns it.

**What it solves:** cleaner application code — the app doesn't need to handle misses. The cache is a transparent layer.

**When to use:** when you want to remove cache logic from application code, and your caching library supports it (e.g., Spring Cache, AWS DAX for DynamoDB).

**Tradeoffs:**
- Requires a cache library that supports pluggable data loaders.
- Same cold-start penalty as cache-aside.
- Less control over what gets cached and when.

---

## Write-Through

Every write goes **through the cache to the database synchronously**. Both are updated together before returning to the caller.

```
write(key, value)
  → update cache
  → update database
  → return success (after both confirm)
```

**What it solves:** cache is always consistent with the database for any data that has ever been written. No stale reads immediately after a write.

**When to use:** when read-after-write consistency matters and you can tolerate slightly higher write latency. Good paired with read-through.

**Tradeoffs:**
- Every write is slower — waits for both cache and database.
- Writes populate the cache even for data that may never be read — wastes memory.
- If the cache goes down, writes fail unless you handle the fallback explicitly.

---

## Write-Back (Write-Behind)

Writes go to the **cache only** and are asynchronously flushed to the database later, often batched.

```
write(key, value)
  → update cache immediately (fast)
  → queue flush job
  → database updated seconds later in background
```

**What it solves:** absorbs write bursts. Applications see instant write acknowledgment. The database sees a smooth, batched stream instead of every individual write. Great for high-frequency updates like counters, view counts, real-time analytics.

**When to use:** write-heavy workloads where you can tolerate losing a few seconds of data on a crash.

**Never use for:** financial transactions, order records, or anything requiring durable acknowledgment.

**Tradeoffs:**
- **Data loss risk:** if the cache node crashes before flushing, those buffered writes are gone.
- Reads from another node may see stale data until the flush happens.
- More complex failure handling.

---

## Write-Around

Writes go **directly to the database, bypassing the cache**. Reads still check the cache first (lazy population).

**What it solves:** avoids polluting the cache with data that is written once and rarely read (bulk imports, batch jobs, log writes). The cache stays full of hot read data.

**When to use:** when you have a mix of bulk-write workloads (ETL, imports) alongside a hot read cache. Prevents a large batch job from evicting all your cached product pages.

---

## Pattern Comparison

| Pattern | Who populates cache | Write path | Best for |
|---|---|---|---|
| Cache-aside | Application (on miss) | Delete key on write | General read-heavy |
| Read-through | Cache layer (on miss) | Delete key on write | Cleaner app code |
| Write-through | Application (on every write) | Write to cache + DB | Read-after-write consistency |
| Write-back | Application (immediate) | Cache only, async DB | High write throughput |
| Write-around | Application (on read miss) | Directly to DB | Bulk writes + hot read cache |
