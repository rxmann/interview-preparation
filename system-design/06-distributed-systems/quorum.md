# System Design: Quorum

> Part of the [System Design](../index.md) series.

---

## What a Quorum Is

A quorum is the minimum number of nodes that must participate in an operation for it to be considered valid. It's the mechanism that prevents split brain and ensures consistency in the face of node failures.

**The key property:** any two quorums must overlap by at least one node. If every write requires a quorum and every read requires a quorum, then any read will overlap with the most recent write by at least one node — that node has the latest data.

---

## Quorum Math

For a cluster of **N** nodes:
- **Write quorum W:** minimum nodes that must acknowledge a write
- **Read quorum R:** minimum nodes that must respond to a read

**Consistency condition:** `W + R > N`

If this holds, the read quorum always overlaps the write quorum by at least one node. That node has the latest written value.

**Common configurations for N=3:**

| W | R | W+R | Consistency | Notes |
|---|---|---|---|---|
| 2 | 2 | 4 > 3 | ✓ | Balanced — tolerates 1 failure on reads and writes |
| 3 | 1 | 4 > 3 | ✓ | Fast reads (ask 1 node), slow writes (need all 3) |
| 1 | 3 | 4 > 3 | ✓ | Fast writes, slow reads |
| 1 | 1 | 2 ≤ 3 | ✗ | Eventual consistency only — no guarantee of latest data |
| 2 | 1 | 3 ≤ 3 | ✗ | Weak — W+R must be strictly greater than N |

**Fault tolerance:** a cluster of N nodes with write quorum W tolerates `N - W` node failures (you need W nodes to agree; you can lose the rest). For the standard 2-of-3 setup, that's 1 failure — the same as Raft.

---

## Strict Majority (N/2 + 1)

The most common quorum threshold: more than half the nodes must agree. For N=5, that's 3.

The property is that two strict majorities always overlap — you can't have two non-intersecting groups of 3 from 5. This is what prevents split brain: at most one partition can have a strict majority.

```
N=5: partition of [3, 2]
  3-node side: has majority → can commit
  2-node side: has minority → cannot commit
Only one side writes. No divergence.
```

---

## Quorum in Practice

### Cassandra

Cassandra exposes W and R as replication factors you configure per query:

```python
# Strong consistency: W=2, R=2 on 3 replicas (W+R > N)
session.execute(query, consistency_level=ConsistencyLevel.QUORUM)

# Eventual consistency: W=1, R=1 (fastest, may read stale)
session.execute(query, consistency_level=ConsistencyLevel.ONE)

# Local quorum: same as QUORUM but only within the local datacenter
session.execute(query, consistency_level=ConsistencyLevel.LOCAL_QUORUM)
```

**`LOCAL_QUORUM`** is the recommended default for multi-datacenter setups — it achieves strong consistency within a datacenter without cross-datacenter latency for every operation.

### DynamoDB

DynamoDB offers two read modes:
- **Eventually consistent reads** (default) — cheaper, may return stale data
- **Strongly consistent reads** — always reads from the leader; costs 2× read capacity

### Raft/Paxos

Log entries are committed when acknowledged by a majority. This is quorum hardcoded into the protocol — you don't configure W and R; the algorithm enforces them.

---

## Quorum and Latency

**Write latency** is bounded by the slowest node in the write quorum. With W=N (all nodes), one slow node slows all writes. With W=⌈N/2⌉+1, you need a majority — the median latency across nodes, which is much more stable.

**Read latency** can be tuned: R=1 reads from the nearest node (fast but potentially stale); R=⌈N/2⌉+1 reads from a majority (consistent but slower).

**Speculative execution:** some systems (Cassandra, DynamoDB) send reads to multiple nodes simultaneously and return as soon as the first (or quorum) responds. Tail latency is bounded by the fastest quorum rather than the slowest node.

---

## Sloppy Quorum (Hinted Handoff)

In a leaderless system (Cassandra, Dynamo), if a required replica is temporarily unavailable, a sloppy quorum allows a different node to handle the request:

1. The write goes to an available node that's not the natural replica for this key ("hint")
2. The hinted node stores the write temporarily
3. When the natural replica recovers, the hinted node forwards the write (hinted handoff)

**Trade-off:** sloppy quorum improves availability during partial failures but relaxes consistency — a strict quorum read might miss the data stored in the hint. After handoff completes, the system is consistent again.

This is part of why Cassandra is Dynamo-style "AP" — availability is preferred over strict quorum guarantees.
