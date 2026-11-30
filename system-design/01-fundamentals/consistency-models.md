# System Design: Consistency Models

> Part of the [System Design](../index.md) series.
>
> Foundation: "Consistency" is defined in [vocabulary.md](vocabulary.md). CAP theorem and partition tradeoffs are in [cap-theorem.md](cap-theorem.md). This file covers the spectrum of consistency models in distributed systems.

---

## Why This Matters

In a distributed system, the same data lives on multiple nodes. When a write happens on node A, node B doesn't see it instantly — there's replication lag. **Consistency models** define the rules for what a reader is allowed to see, and when.

Stronger consistency = easier to reason about, higher latency, more coordination overhead.
Weaker consistency = faster, more available, but the application must tolerate stale reads.

---

## The Spectrum

### Strong Consistency (Linearizability)

Every read returns the result of the most recent write, as if there were only one copy of the data. After a write completes, any subsequent read — from any node — sees that write.

**How:** all reads and writes go through a single leader, or a quorum that acts as one.

**Cost:** high latency (must wait for confirmation across nodes), lower availability during partitions.

**Use when:** financial balances, inventory counts, anything where reading stale data would cause incorrect behavior.

---

### Sequential Consistency

All operations appear to execute in some sequential order that is consistent across all nodes — but that order doesn't have to match real wall-clock time. Node A and node B agree on the order of operations, even if that order isn't strictly "most recent write first."

Less strict than linearizability but still strong. Used in some database systems and CPU memory models.

---

### Causal Consistency

If operation B causally depends on operation A (B happened because of A), then every node sees A before B. Operations with no causal relationship may be seen in different orders on different nodes.

**Example:** you post a comment → someone replies to your comment. Everyone sees the original post before the reply. But two unrelated posts can appear in any order.

**Used by:** Cassandra's lightweight transactions, some MongoDB modes.

---

### Eventual Consistency

Given no new writes, all nodes will eventually converge to the same value. In the meantime, reads may return stale data.

**The AP choice** in CAP — prioritizes availability over consistency. The most common model in large-scale distributed systems.

**Used by:** DynamoDB, Cassandra, most DNS systems, CDN caches.

**Common sub-guarantees layered on top of eventual consistency:**

**Read-your-writes** — after you write, your own subsequent reads will reflect that write (even if other users still see the old value). Achieved by routing your reads to the same node you wrote to, or tracking your write's log position.

**Monotonic reads** — once you've seen a value, you'll never see an older value. You won't see a newer post, then refresh and see it disappear. Achieved by pinning a user's reads to the same replica for a session.

**Monotonic writes** — your own writes are applied in the order you issued them. Write 1 is always applied before write 2 on every node.

**Writes-follow-reads (session causality)** — if you read a value and then write based on it, your write is applied after the value you read. Prevents "write to the past."

---

### Weak Consistency

No guarantees. After a write, readers may or may not see it. Used in caches (best-effort), real-time metrics, and game state where a few milliseconds of lag is acceptable.

---

## Summary Table

| Model | What it guarantees | Latency | Availability |
|---|---|---|---|
| Strong (linearizable) | Every read sees the latest write | High | Lower |
| Sequential | All nodes agree on operation order | High | Lower |
| Causal | Causally related ops seen in order | Medium | Medium |
| Eventual | Nodes converge eventually | Low | High |
| Weak | No guarantees | Lowest | Highest |

---

## Conflict Resolution Under Eventual Consistency

When two nodes accept concurrent writes to the same key, they can conflict. Common resolution strategies:

**Last-write-wins (LWW)** — the write with the higher timestamp wins. Simple, but requires synchronized clocks and silently discards one write.

**Version vectors** — each node tracks a vector of write counts per node. The system can detect true conflicts vs. causally ordered updates and surface them to the application to resolve.

**CRDTs (Conflict-free Replicated Data Types)** — data structures designed so concurrent writes always merge deterministically without conflicts. Counters, sets, and flags have CRDT implementations. Used in collaborative editing (Google Docs-style) and distributed counters.

---

## Interview Note

"I'd pick strong consistency for the payment ledger — a stale read there means showing the wrong balance. For the activity feed, eventual consistency is fine — if someone's post shows up two seconds late for some users, that's acceptable. I'd use read-your-writes as a session guarantee so the user always sees their own actions immediately."
