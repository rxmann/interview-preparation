# System Design: Cache Invalidation

> Part of the [System Design](../index.md) series.

---

> "There are only two hard things in computer science: cache invalidation and naming things." — Phil Karlton

Cache invalidation is the problem of deciding when cached data is stale and needs to be removed or updated. Get it wrong and users see outdated data. Over-invalidate and you lose the performance benefit of the cache.

---

## TTL (Time-to-Live)

Every key expires after a fixed duration. When the TTL expires, the next read is a cache miss and fetches fresh data from the database.

**Pros:** self-healing, zero coordination needed. If your invalidation logic has a bug, stale data expires on its own.

**Cons:** data can be stale for up to the TTL duration. Too short → frequent misses; too long → stale data served.

**Use as:** a safety net — not as the primary consistency mechanism. Combine with explicit invalidation.

```
SET user:42 <data> EX 300   ← expires in 5 minutes
```

---

## Explicit Deletion on Write

When data changes, immediately delete the affected cache key. The next read repopulates it from the database (lazy, like cache-aside).

**Why delete, not update?** If two concurrent writes race, their cache updates can arrive out of order and permanently leave a stale value. Deleting forces the next read to fetch fresh.

**Tradeoff:** you must track every cache key a given write affects. If `user:42` is cached under `user:42`, `session:42`, and `profile:42`, a user update must delete all three. This becomes fragile as the system grows.

**Best practice:** combine explicit deletion with a TTL as a safety net — the deletion gives near-instant freshness; the TTL cleans up anything you missed.

---

## Event-Driven Invalidation

A database change data capture (CDC) event (e.g., via Debezium reading the Postgres WAL) or an application event triggers cache cleanup. The invalidation is decoupled from the write path.

```mermaid
flowchart LR
    DB[(Database)] -->|CDC event| Bus["Event Bus"]
    Bus --> Worker["Cache Invalidator"]
    Worker --> Cache[(Redis)]
```

**Pros:** scales well, the write path doesn't block waiting for cache operations, adding a new cache is just adding a new subscriber.

**Cons:** adds infrastructure complexity; there's a small window between the write and the cache invalidation where stale data can be served.

**Use when:** you need to invalidate caches across multiple services from one write, or when you want to decouple invalidation from application code.

---

## Versioned Keys

Embed a version number in the cache key — `user:v3:42`. Bumping the version makes all old keys unreachable (they'll expire via TTL) without touching them directly.

```
# Old key
user:v2:42  →  <cached data>

# After schema change, bump version
user:v3:42  →  populated on next read
user:v2:42  →  still in cache but never queried, expires via TTL
```

**Use when:** you need to cache-bust a large set of related keys at once — after a schema change, a feature rollout, or a bulk data update. No need to enumerate and delete individual keys.

**Tradeoff:** old keys accumulate until TTL clears them. Set a reasonable TTL to avoid memory waste.

---

## Summary

| Strategy | Freshness | Complexity | Use when |
|---|---|---|---|
| TTL only | Bounded by TTL | Low | Tolerant of brief staleness |
| Explicit deletion | Near-instant | Medium | Single object updates |
| Event-driven | Near-instant | High | Cross-service invalidation |
| Versioned keys | Instant (old key ignored) | Low | Bulk or schema-level busting |
