# System Design: Split Brain

> Part of the [System Design](../index.md) series.

---

## What Split Brain Is

Split brain occurs when a network partition divides a cluster and both partitions independently elect a leader (or continue operating as if they were the whole cluster). Two nodes simultaneously believe they are the authoritative primary — each accepts writes, and the data diverges.

```
Before partition:
  Leader: Node A
  Followers: Node B, Node C

Network partition:
  Partition 1: [Node A]
  Partition 2: [Node B, Node C]

  Node B & C: "We can't reach A → elect new leader → Node B is leader"
  Node A: "Still running, haven't heard from anyone → I'm still leader"

  Result: A and B both accept writes → data diverges
```

Split brain is the most dangerous failure mode in a distributed system — it can corrupt data silently.

---

## Why Quorum Prevents Split Brain

A node can only be (or remain) a leader if it can communicate with a **majority** of nodes. With 3 nodes:

- Partition 1: [Node A] — minority (1 of 3), cannot form quorum → A stops accepting writes
- Partition 2: [Node B, Node C] — majority (2 of 3), can form quorum → B is elected leader

At most one partition can have a majority. Only one leader can exist. Split brain is impossible.

This is why `N/2 + 1` (strict majority) is the quorum threshold, not `N/2`. Two partitions of equal size would both have N/2 — both could claim quorum if N/2 were the threshold.

---

## Split Brain in Leader-Follower Replication

In a primary-replica setup without consensus (simple replication like MySQL with an external HA tool), split brain is a real risk:

1. Leader is slow (high load, GC pause)
2. Health check times out
3. HA tool promotes a replica
4. Original leader recovers — now two nodes accept writes

**Mitigations:**
- **STONITH (Shoot The Other Node In The Head):** when a new leader is promoted, the HA system sends a SIGKILL to the old leader's process or powers off its VM before promoting the replica. Aggressive, but reliable. The old leader cannot write if it's dead.
- **Fencing:** the storage layer requires a monotonically increasing epoch number. Writes from the old leader (with a lower epoch) are rejected after the new leader takes over with a higher epoch.
- **Conservative health check timeouts:** a slow leader is not necessarily a dead leader. Too-aggressive timeouts cause unnecessary failovers. Set timeouts higher than any realistic operation duration.

---

## Split Brain in ZooKeeper / etcd

Consensus-based systems like Zookeeper and etcd are split-brain-safe by design — a leader without a quorum cannot commit writes. In a 5-node Zookeeper cluster:

- 3-2 partition: the 3-node partition has quorum, can elect and commit; the 2-node partition cannot
- If the leader is in the 2-node partition: it cannot commit → it steps down → 3-node partition elects a new leader
- If the leader is in the 3-node partition: it still has quorum → continues normally → 2-node partition is read-only (or errors)

No data divergence is possible.

---

## Split Brain in Cassandra (Leaderless)

Cassandra's leaderless design has no single leader to have a split brain about, but it has an analogous problem: concurrent writes to both sides of a partition for the same key.

After the partition heals, Cassandra reconciles using **Last-Write-Wins (LWW)** based on timestamps. If both sides wrote to the same row during the partition, only one write survives. If clocks are skewed, the "wrong" write might win.

This is why Cassandra is considered "AP" in CAP — it prefers availability (both partitions accept writes) over strict consistency.

---

## Recovery After Split Brain

When the partition heals and the two diverged leaders reconnect:

1. **Detect divergence:** compare the logs/data of both former leaders. Identify conflicting writes.
2. **Choose a winner:** apply conflict resolution (LWW, vector clocks, application-level merge). One side loses its writes.
3. **Reconcile:** replay the winning side's writes on the losing side. Alert on data loss.
4. **Prevent recurrence:** fix the underlying partition (network, overload) and revisit failover thresholds.

In consensus-based systems, recovery is automatic — the minority partition resumes following the majority leader when the partition heals, discarding any writes it accepted (which it couldn't have committed anyway, since it lacked quorum).
