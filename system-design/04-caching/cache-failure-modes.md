# System Design: Cache Failure Modes

> Part of the [System Design](../index.md) series.

---

## Cache Stampede (Thundering Herd)

**What happens:** a hot key expires. Thousands of concurrent requests all miss at the same moment and all rush to rebuild the same value from the database simultaneously. The database sees a spike that may be 100× normal query volume.

**Fixes:**

**Mutex / single-flight** — only one request acquires a lock and rebuilds the cache. Others wait (or receive the slightly stale value) until the rebuild completes. In Redis: `SET lock:key 1 NX PX 5000` to acquire, delete after the rebuild. In Go, `singleflight.Group` does this automatically in-process.

**Probabilistic early expiration** — before the key actually expires, start regenerating it with increasing probability as expiry approaches. The key is refreshed before it goes cold, spreading the rebuild load over time.

**Background refresh** — a background job proactively refreshes hot keys before they expire. The key is never served cold; callers always get the cached value. Requires knowing which keys are hot.

---

## Cache Penetration

**What happens:** requests for keys that don't exist in the database (and therefore never get cached) hit the database on every request. An attacker can exploit this by querying random non-existent IDs to bypass the cache entirely and exhaust the database.

**Example:** `GET /users/999999999` where that user doesn't exist → cache miss → DB query → not found → next request does the same thing.

**Fixes:**

**Cache null results** — store a null/empty marker with a short TTL (`user:999 → null, TTL 60s`). The next 60 seconds of requests for that ID are served from cache, not the database.

**Bloom filter** — a probabilistic data structure that answers "does this key definitely NOT exist?" (no false negatives). Check the bloom filter before hitting the cache or database. If the filter says "no," return 404 immediately without a DB query. Used by Cassandra, HBase, and can be layered in front of Redis.

---

## Cache Avalanche

**What happens:** many keys expire simultaneously (or the entire cache goes down), flooding the database with misses all at once. Unlike stampede (one hot key), avalanche affects a large swath of keys at once.

**Common cause:** all keys were loaded at the same time (after a cache restart or cold start) and given the same TTL, so they all expire together.

**Fixes:**

**TTL jitter** — randomize expiry times: `TTL = base + rand(0, 300s)` so expirations spread out over time instead of all hitting at once.

**Highly available cache** — Redis Sentinel (automatic failover for a single Redis instance) or Redis Cluster (sharded, no single point of failure). If the cache never goes fully down, avalanche from full cache loss doesn't happen.

**Circuit breakers** — if the cache miss rate spikes, stop forwarding all misses to the database. Return a degraded response (cached stale data, a default value, or an error) rather than overloading the database.

---

## Eviction Policies

When the cache fills up, something must go. The eviction policy determines which key gets removed.

**LRU (Least Recently Used)** — evicts the key that hasn't been accessed the longest. Good general default — it keeps recently active data in cache.

**LFU (Least Frequently Used)** — evicts the key accessed the fewest times overall. Better for workloads with stable hotspot patterns. Resistant to a one-off full table scan flushing all your hot keys (LRU would evict them; LFU wouldn't because they have high access counts).

**TTL-based** — evicts keys closest to expiry first.

**Random** — simple, low overhead. Works surprisingly well in practice for uniform access patterns.

**Redis-specific policies:**
- `allkeys-lru` — evict any key using LRU
- `volatile-lru` — evict only keys with a TTL set, using LRU; TTL-less keys are never evicted
- `allkeys-lfu` — evict any key using LFU
- `noeviction` — return an error when full (default; almost never what you want in production)

**Interview note:** "I'd use `allkeys-lru` for a general cache. `volatile-lru` makes sense if some keys are permanent configuration data that should never be evicted — give those no TTL and they're protected."
