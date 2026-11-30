# System Design: Leader Election

> Part of the [System Design](../index.md) series.

---

## Why Leader Election

Many distributed tasks need exactly one node to do them: committing writes, sending scheduled emails, coordinating background jobs. Without coordination, multiple nodes do the work concurrently — double charges, duplicate emails, race conditions.

Leader election is the process of designating one node from a group as the leader, and re-electing when the current leader fails. The key guarantees:
- **Safety** — at most one leader at a time (no split brain)
- **Liveness** — a new leader is eventually elected when the current one fails

---

## Approaches

### Consensus-Based Election (Raft/Paxos)

The correct general-purpose approach. The leader is elected through a majority vote — the node with the most up-to-date log and a quorum of votes wins.

See [consensus-raft-paxos.md](consensus-raft-paxos.md) for the full mechanism.

**Used by:** etcd, Zookeeper, CockroachDB, Consul. Build on these rather than rolling your own.

### Lease-Based Election (via Distributed Lock)

A node acquires a lock with a TTL — the lock is the leadership token. The holder is the leader for the duration of the TTL and must renew before it expires. If the leader fails, the TTL expires and another node acquires the lock.

```
Leader: SETNX leader_lock <node_id> EX 10   # acquire 10s lease
         → while leader: renew every 5s

Follower: failed to SETNX → I'm not leader → poll/wait

If leader crashes:
  TTL expires → lock gone → next node to SETNX wins → new leader
```

**Risk — GC pause / network delay:** if the leader's renewal is delayed by a GC pause longer than the TTL, the lock expires. Another node acquires it. Now two nodes think they're leader. Mitigate with **fencing tokens**: the lock server increments a monotonic counter on each acquisition. The leader must include this token in every write; the storage layer rejects writes with a stale (lower) token.

```
Leader A acquires lock → token=5
GC pause → lock expires → Leader B acquires lock → token=6
Leader A wakes up, tries to write with token=5 → rejected (5 < 6)
```

**In AWS:** DynamoDB conditional writes work as a distributed lock. See [distributed-locks.md](distributed-locks.md).

### Zookeeper Ephemeral Nodes

Zookeeper's model: nodes create **ephemeral sequential znodes** under a path. The node with the lowest sequence number is the leader. Each node watches the node just below itself; when that node disappears, it re-checks if it's now the lowest.

```
/election/leader-00001  ← current leader
/election/leader-00002  ← watches 00001
/election/leader-00003  ← watches 00002
```

When leader-00001's session dies (Zookeeper automatically deletes ephemeral nodes on session loss), leader-00002 is notified and claims leadership. This avoids the **herd effect** — only one watcher is notified, not all candidates simultaneously.

---

## Split Brain

The dangerous scenario: a leader is partitioned from part of the cluster but still running. The other partition elects a new leader. Now two nodes both believe they're leader and both accept writes — the data diverges.

**Prevention:**
- **Quorum requirement:** a leader can only commit writes if a majority of nodes acknowledge them. A partitioned leader with only a minority of nodes can't form quorum → it stops accepting writes → it's effectively no longer the leader.
- **STONITH (Shoot The Other Node In The Head):** when a new leader is elected, it sends a command to terminate the old leader's process. Extreme but reliable. Used in high-availability database clusters.
- **Fencing tokens:** storage-layer enforcement that rejects writes from stale leaders.

See [split-brain.md](split-brain.md) for more.

---

## Practical Notes

**Don't roll your own leader election.** It's subtle, the edge cases are numerous (network partitions, GC pauses, clock skew, partial failures), and getting it wrong means data corruption or double-processing.

**Use:** etcd, Zookeeper, Consul, or a managed service. For simple cases (cron job deduplication, background worker coordination), a database row with a lease TTL and conditional update often suffices.

**Stateless services don't need leader election.** If you can design your service so any instance can handle any request, you don't need a leader — just a load balancer. Reserve leader election for tasks that genuinely can't be parallelized (write coordination, scheduled jobs that must run once).
