# System Design: Caching

> Part of the [System Design](../index.md) series.

---

## Why Cache

A Redis lookup takes under a millisecond. A database query with joins and disk reads can take tens or hundreds of milliseconds. Caching stores copies of frequently read data in memory so future requests skip the expensive path entirely.

Beyond latency, caching offloads read traffic from the database — if 95% of reads hit the cache, the database handles only 5% of read volume.

**The fundamental cost:** a cache is a second copy of data that can go stale. Every caching decision is a trade between freshness and performance.

---

## Cache Layers

A cache can sit at multiple layers simultaneously:

```mermaid
flowchart LR
    C["Client\n(browser cache)"] --> S["Server\n(in-process cache)"]
    S --> RC["Redis\n(distributed cache)"]
    RC --> DB[("Database")]
```

- **Client-side (browser cache)** — HTTP caching headers (`Cache-Control`, `ETag`) tell the browser to serve assets from local storage without a network request at all.
- **CDN** — edge servers cache responses close to users. Eliminates the round trip to the origin for static and semi-static content.
- **In-process (local cache)** — a hash map inside the app server's memory. Zero network latency. Evicted when the process restarts. Good for small, stable lookup tables.
- **Distributed cache (Redis, Memcached)** — a shared cache across all app servers. Survives process restarts, consistent across the fleet. The standard choice for session data, API responses, and computed results.
- **Database cache (query cache, buffer pool)** — the database itself caches frequently-accessed pages in memory. Mostly transparent; you don't configure it directly.

At large scale, you typically use multiple layers together.

---

## In This Section

| File | What it covers |
|---|---|
| [cache-patterns.md](cache-patterns.md) | Cache-aside, read-through, write-through, write-back, write-around |
| [cache-invalidation.md](cache-invalidation.md) | TTL, explicit deletion, event-driven, versioned keys |
| [cache-failure-modes.md](cache-failure-modes.md) | Stampede, penetration, avalanche — and how to fix each |
| [redis.md](redis.md) | Redis vs Memcached, eviction policies |
| [local-vs-distributed.md](local-vs-distributed.md) | When to use in-process vs a shared cache |
| [distributed-locks.md](distributed-locks.md) | Redis-based locking for coordination |

---

## Gotchas

- **Delete on write, never update in place.** If two concurrent writes race, their cache updates can arrive out of order and permanently leave a stale value. Deleting forces the next read to fetch fresh from the database.
- **TTL alone is not a correctness strategy.** It bounds staleness but doesn't prevent it. Combine with explicit invalidation for data where freshness matters.
- **Measure hit ratio before adding caching.** A cache with a 20% hit ratio adds latency and operational complexity for little benefit. You want 90%+ for a cache to be worth it.
- **Don't cache mutable per-user data at a shared key.** `user:profile` cached globally risks one user seeing another's data. Always scope cache keys tightly.
