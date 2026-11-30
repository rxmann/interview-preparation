# System Design: Redis & Cache Tools

> Part of the [System Design](../index.md) series.

---

## Redis

Redis is an in-memory data store used as a cache, message broker, and general-purpose data structure server. It's the default choice for a distributed cache in almost every modern web system.

**Data structures:** strings, hashes, lists, sets, sorted sets, bitmaps, HyperLogLog, streams. This makes Redis useful far beyond caching — rate limiting counters, leaderboards (sorted sets), pub/sub messaging, job queues (lists + BLPOP), session storage.

**Persistence options:**
- **RDB (snapshot)** — periodic point-in-time snapshot written to disk. Fast restarts, some data loss on crash.
- **AOF (append-only file)** — logs every write command. Slower but near-zero data loss. Can be combined with RDB.
- **No persistence** — pure in-memory cache. Fastest. All data lost on restart.

**High availability:**
- **Redis Sentinel** — monitors a primary + replica setup, automatically promotes a replica if the primary fails. Good for single-node setups that need failover.
- **Redis Cluster** — shards data across multiple nodes using consistent hashing. Scales both reads and writes. No single point of failure. The standard choice at scale.

**Atomic operations:** Redis is single-threaded for command execution — no race conditions on individual commands. Use `INCR`, `SETNX`, `GETSET` for atomic counter and lock operations.

---

## Memcached

Memcached is a simpler, multi-threaded string cache. No persistence, no HA built in, no data structures beyond key-value. Slightly faster per core for pure string caching workloads because of its simpler architecture.

**Use Memcached when:** you need a very large, pure string cache and want to avoid Redis's memory overhead for data structures you won't use. Rare in practice today.

**Use Redis when:** almost everything else. Its operational simplicity, feature set, and ecosystem have made Memcached largely obsolete for new systems.

---

## Redis vs Memcached

| | Redis | Memcached |
|---|---|---|
| Data structures | Rich (strings, hashes, lists, sets, sorted sets, streams) | Strings only |
| Persistence | Optional (RDB, AOF) | None |
| High availability | Sentinel, Cluster | Manual, external |
| Pub/Sub | Yes | No |
| Transactions | Yes (MULTI/EXEC) | No |
| Lua scripting | Yes | No |
| Multi-threading | Single-threaded (I/O multi-threaded since v6) | Multi-threaded |
| Use beyond cache | Rate limiting, queues, leaderboards, pub/sub | Cache only |

---

## Eviction Policies

When Redis hits its `maxmemory` limit, it evicts keys based on the configured policy:

| Policy | Behavior |
|---|---|
| `noeviction` | Return error when full (default — rarely correct for a cache) |
| `allkeys-lru` | Evict any key, least recently used first |
| `volatile-lru` | Evict only TTL-set keys, LRU first |
| `allkeys-lfu` | Evict any key, least frequently used first |
| `volatile-lfu` | Evict only TTL-set keys, LFU first |
| `allkeys-random` | Evict any key randomly |
| `volatile-ttl` | Evict the key with the shortest remaining TTL first |

**Default for a cache:** `allkeys-lru`. Use `volatile-lru` if some keys should never be evicted (give those no TTL).
