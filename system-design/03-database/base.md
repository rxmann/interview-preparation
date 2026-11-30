# System Design: BASE

> Part of the [System Design](../index.md) series.

---

## BASE vs ACID

BASE is the set of consistency properties that distributed NoSQL databases are designed around, as an alternative to ACID. Where ACID prioritizes strict consistency over availability, BASE prioritizes availability and partition tolerance over strict consistency.

The acronym:
- **B**asically Available
- **S**oft state
- **E**ventually consistent

---

## Basically Available

The system guarantees availability — it always responds to requests. However, the response may not contain the most recent data. The system prefers responding with stale data over refusing to respond.

Under a network partition, an ACID database might refuse to serve reads (to avoid returning stale data). A BASE system serves the request anyway with whatever data it has locally.

---

## Soft State

The state of the system may change over time even without input, due to eventual consistency propagation. Replicas are in the process of converging. The state you see may be a snapshot that is in flux.

This is the inverse of ACID durability-at-all-costs: in a BASE system, what you read right now might not reflect what another node has written.

---

## Eventually Consistent

Given enough time and no new updates, all replicas will converge to the same state. The system doesn't guarantee that all nodes see the same value at the same instant, only that they'll agree eventually.

**How long is "eventually"?** Usually milliseconds to seconds in a well-functioning cluster. Under network partitions or failures, it can take longer. The important property is that the system will converge — there's no permanent divergence (assuming conflict resolution works correctly).

---

## Consistency Models Under BASE

BASE systems don't just offer "eventual consistency" — there's a spectrum:

**Eventual consistency:** writes replicate asynchronously. After a write, reads may return stale data until replication completes. This is what Cassandra offers by default.

**Read-your-writes:** after a write, the same client always reads the new value. Other clients may see stale data. Achieved by routing the same client's reads to the node that accepted the write.

**Monotonic reads:** once you've seen a value at version V, you'll never see an earlier version. Even if different requests hit different replicas, you won't see the data "go backwards."

**Causal consistency:** operations that are causally related are seen in order by all nodes. If Alice posts a message and Bob replies, everyone sees Alice's message before Bob's reply, because Bob's reply is causally dependent on Alice's message.

**Strong eventual consistency (CRDTs):** a subset of data types (counters, sets, registers) can be designed so that merging any two states produces the same result regardless of order. No conflict resolution needed. Cassandra's LWW (last-write-wins) counters and sets are examples.

---

## Conflict Resolution

When two nodes accept concurrent writes for the same key, they must reconcile. Options:

**Last-Write-Wins (LWW):** the write with the later timestamp wins. Simple; loses data (the other write is discarded). Clocks must be synchronized (NTP); clock skew can cause the "wrong" write to win.

**Multi-value (sibling) + application merge:** both values are kept as siblings; the application sees both and merges them. Used by Riak, CouchDB. Requires application-level conflict resolution logic.

**CRDTs (Conflict-free Replicated Data Types):** data structures mathematically guaranteed to converge without conflicts when merged. Examples: G-Counter (increment only), PN-Counter (increment/decrement), OR-Set (observed-remove set). The database can merge autonomously without application involvement.

**Vector clocks:** track causality — which write "happened-before" another. If write A happened before write B, B supersedes A. Only truly concurrent writes (neither happened-before the other) become conflicts. Riak uses vector clocks.

---

## CAP and BASE

BASE follows naturally from the CAP theorem: a system that chooses Availability over Consistency during network partitions ends up with BASE properties. When nodes can't communicate, they continue accepting writes locally (available) but those writes diverge (soft state) until the partition heals and they resync (eventually consistent).

See [cap-theorem.md](../01-fundamentals/cap-theorem.md) for the full CAP discussion.
