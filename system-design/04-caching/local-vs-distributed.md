# System Design: Local vs Distributed Cache

> Part of the [System Design](../index.md) series.

---

## Local Cache (In-Process)

A local cache lives **inside the application process** — a hash map in memory, never touching the network. Libraries: Guava Cache (Java), `functools.lru_cache` (Python), `node-cache` (Node.js).

**Latency:** nanoseconds — no network hop, no serialization.

**Problems:**
- **Inconsistency across instances.** With three app servers, each has its own local cache. A write to server A's cache is invisible to servers B and C. If users hit different servers, they may see different data.
- **Lost on restart.** Process crash or deploy = empty cache, cold start.
- **Memory contention.** The cache competes for memory with the application itself. Can't be sized independently.

**Use when:** the data is immutable or changes extremely rarely (config values, feature flags, lookup tables), the inconsistency window is acceptable, and you need zero-latency access. Keep local caches small and short-lived (seconds, not minutes).

---

## Distributed Cache (Redis, Memcached)

A distributed cache is a **separate process (or cluster)** shared by all app server instances. All reads and writes go to the same store — consistent across the fleet.

**Latency:** sub-millisecond over the network (typically 0.1–1ms in the same datacenter).

**Benefits:**
- **Consistent** — all app servers see the same data.
- **Survives restarts** — cache persists across deploys and process restarts (with Redis persistence).
- **Independently scalable** — add Redis nodes without touching app servers.
- **Atomic operations** — `INCR`, `SETNX` etc. work safely across concurrent app servers.

**Problems:**
- Network hop adds latency (small but non-zero).
- Another service to operate, monitor, and keep highly available.
- Serialization overhead — data must be serialized to bytes and deserialized on read.

**Use when:** you have more than one app server instance, the cached data changes and must be consistent, or the cache needs to outlive individual processes (sessions, tokens).

---

## Two-Level Caching (L1 + L2)

For extremely high read throughput, use both:

1. **L1 (local, in-process):** tiny, very short TTL (1–5 seconds). Absorbs repeated identical requests within a single server.
2. **L2 (distributed, Redis):** larger, longer TTL. Shared across all servers.

```mermaid
flowchart LR
    App -->|check| L1["L1: local cache\n(1s TTL)"]
    L1 -->|miss| L2["L2: Redis\n(5min TTL)"]
    L2 -->|miss| DB[(Database)]
```

The L1 TTL must be short enough that inconsistency between servers is tolerable. This pattern is used in CDNs (edge PoP cache + origin cache) and high-traffic APIs.

---

## Decision Guide

| | Local Cache | Distributed Cache |
|---|---|---|
| Latency | Nanoseconds | Sub-millisecond |
| Consistency | Per-instance only | Shared across fleet |
| Survives restart | No | Yes (with persistence) |
| Good for | Config, feature flags, tiny lookup tables | Sessions, API responses, computed data |
| Scale | Bounded by one process | Horizontally scalable |
