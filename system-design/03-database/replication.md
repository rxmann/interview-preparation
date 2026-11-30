# System Design: Replication

> Part of the [System Design](../index.md) series.

---

## Why Replication

Replication copies data from one database node to others. It serves two purposes:

1. **Availability** — if the primary fails, a replica can take over. No single point of failure.
2. **Read scalability** — route read queries to replicas; the primary handles only writes.

A replication lag of seconds is usually acceptable for reads. For writes requiring immediate read-back ("read-your-writes"), route to the primary.

---

## Leader-Follower (Primary-Replica)

The most common setup. One node (leader/primary) accepts all writes. Changes replicate to follower nodes. Followers accept reads.

```mermaid
graph TD
    W[Write] --> L[Leader]
    L --> F1[Follower 1]
    L --> F2[Follower 2]
    R1[Read] --> F1
    R2[Read] --> F2
    R3[Read] --> L
```

**Failover:** when the leader fails, a follower is promoted. The two key problems:
- **Split brain:** if the leader is slow (not dead), you might end up with two nodes both thinking they're leader — both accepting writes, diverging. Solve with STONITH (shoot the other node in the head) or a consensus quorum.
- **Replication lag at failover:** the new leader may not have the latest writes. Those writes are either replayed from the old leader's log or lost (depending on sync/async mode).

---

## Synchronous vs Asynchronous Replication

**Synchronous (sync):** the leader waits for at least one follower to confirm it wrote the data before acknowledging the client's write.

- **Pro:** no data loss on leader failure — the follower has the data
- **Con:** write latency increases by one network round trip to the follower. If the follower is slow or unreachable, writes stall.

**Asynchronous (async):** the leader writes locally and acknowledges the client immediately. Replication happens in the background.

- **Pro:** low write latency, leader is unaffected by follower performance
- **Con:** if the leader crashes after the ack but before replication completes, those writes are lost

**Semi-synchronous (common in production):** one follower is synchronous; the rest are async. Guarantees at least two copies of every committed write without requiring all followers to confirm.

Postgres calls these `synchronous_commit = on` (sync), `off` (async), or `local` (write to WAL locally, don't wait for replicas).

---

## Replication Lag

Async replication means replicas are slightly behind the leader. Reading from a replica immediately after a write may return stale data.

**Replication lag anomalies:**
- **Read-after-write:** user updates their profile, refreshes the page, sees the old version (request hit a replica that hadn't caught up)
- **Monotonic reads:** user sees a comment, refreshes, comment is gone (hit a lagged replica)
- **Consistent prefix:** user sees a reply before the original message (causally related writes landed on different replicas)

**Mitigations:**
- Route reads to the primary immediately after a write for the same user
- Track replication position; only send reads to replicas that have caught up to the position the write landed at
- Use `synchronous_commit` for critical writes

---

## Multi-Leader Replication

Multiple nodes accept writes. Each leader replicates to the others. Used for:
- **Multi-datacenter active-active:** each datacenter has a leader; writes go to the local leader
- **Offline clients:** a device (phone, laptop) is a leader when offline; syncs when reconnected

**Problem: write conflicts.** Two leaders concurrently accept conflicting writes (both update the same row). The system must detect and resolve conflicts.

**Conflict resolution strategies:**
- **Last-Write-Wins (LWW):** the write with the later timestamp wins. Simple but lossy — concurrent writes get silently overwritten.
- **Application-level merge:** pass both versions to the application; it decides what to do (CRDTs do this automatically for certain data types).
- **Avoid conflicts:** route writes for the same entity to the same leader (session affinity).

---

## Leaderless Replication (Dynamo-style)

No designated leader — any node can accept reads and writes. The client writes to W nodes; reads from R nodes; the system has N replicas.

**Quorum condition for consistency:** `W + R > N`

If you have N=3, W=2, R=2 (the common 2-2-3 setup): `2 + 2 > 3` — any read overlaps with any write by at least one node. If that one node has the latest value, the read gets it.

```
Write 3 replicas, require 2 acks (W=2)
Read from 2 replicas, take latest (R=2)
At least one replica must have both → consistent read
```

**Read repair:** when the client reads from multiple nodes and gets stale data from some, it writes the latest value back to the stale nodes.

**Used by:** Cassandra, DynamoDB, Riak

**Tradeoff:** no single point of failure (great for availability), but quorum reads/writes have higher latency than leader reads. Conflicts are possible if nodes diverge before read repair catches up.
