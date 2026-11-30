# System Design: Consensus — Raft & Paxos

> Part of the [System Design](../index.md) series.

---

## Why Consensus Is Hard

In a distributed system, multiple nodes must agree on a single value (which node is leader, what the next log entry is, whether a transaction committed) despite:
- Nodes failing and recovering
- Messages being delayed, reordered, or dropped
- No shared clock to coordinate

**Consensus** is the problem of getting a group of nodes to agree on a value such that:
- All non-faulty nodes agree on the same value
- The agreed value was proposed by some node (not invented)
- Once agreed, the decision is permanent (safety + liveness)

---

## Paxos

Paxos (1989, Leslie Lamport) was the first provably correct consensus algorithm. It's famously difficult to understand and implement correctly. Most real systems use Raft instead, which was designed to be understandable.

### Paxos Roles

- **Proposer** — proposes a value to be agreed upon
- **Acceptor** — votes on proposals
- **Learner** — learns the agreed value

### Two Phases

**Phase 1 — Prepare/Promise:**
1. Proposer sends `Prepare(n)` to a quorum of acceptors (n = proposal number, must be unique and monotonically increasing)
2. Each acceptor responds `Promise(n)` — "I won't accept any proposal with a number < n." If the acceptor has already accepted a value, it includes it in the response.

**Phase 2 — Accept/Accepted:**
1. Proposer sends `Accept(n, v)` to the same quorum. `v` is either its own value, or the highest-numbered previously accepted value from Phase 1 responses (to prevent overwriting committed values)
2. Acceptors accept if they haven't promised to ignore `n`. They notify learners.

**Key property:** any two quorums overlap by at least one node. That overlap node ensures only one value can be chosen (a node can only accept one value per round).

**Multi-Paxos:** running Paxos once per log entry is expensive (two round trips per entry). Multi-Paxos elects a stable leader and skips Phase 1 for subsequent entries while the leader is stable — essentially becoming Raft.

---

## Raft

Raft (2014, Ongaro & Ousterhout) achieves the same guarantees as Paxos but is designed to be understandable and implementable. It decomposes consensus into three problems: leader election, log replication, and safety.

### Roles

- **Leader** — one per term. Accepts all client writes, replicates to followers.
- **Follower** — passive; replicates the leader's log entries.
- **Candidate** — a follower that started an election to become leader.

### Terms

Raft divides time into **terms** — numbered monotonically. Each term begins with an election. If a candidate wins, it leads for the rest of the term. If no winner (split vote), a new term begins immediately.

Terms act as a logical clock — a node that sees a higher term number updates its own and steps down to follower.

### Leader Election

```mermaid
sequenceDiagram
    participant F1 as Follower 1
    participant F2 as Follower 2 (Candidate)
    participant F3 as Follower 3

    Note over F2: Election timeout fires
    F2->>F1: RequestVote (term=5)
    F2->>F3: RequestVote (term=5)
    F1-->>F2: vote granted
    F3-->>F2: vote granted
    Note over F2: Majority → becomes Leader
    F2->>F1: Heartbeat (AppendEntries)
    F2->>F3: Heartbeat (AppendEntries)
```

1. A follower starts an election when it doesn't hear from the leader for an **election timeout** (150–300ms, randomized to stagger elections)
2. It increments its term, votes for itself, and sends `RequestVote` to other nodes
3. Nodes grant a vote if: they haven't voted this term, and the candidate's log is at least as up-to-date as theirs
4. A candidate with votes from a majority becomes leader; it immediately sends heartbeats to suppress new elections

**Randomized timeouts** prevent split votes — different followers time out at different times, so usually one becomes candidate before others and wins.

### Log Replication

The leader receives client writes, appends them to its log, and replicates to followers:

```
Leader: AppendEntries(entries=[{term:5, cmd:"SET x=1"}])
Followers: append to log → reply OK
Leader: once majority ack → mark entry committed → apply to state machine → respond to client
```

A log entry is **committed** when stored on a majority of nodes. Committed entries are durable — they survive any future leader election, because any new leader must have the most up-to-date log to win election.

### Safety

**Election restriction:** a candidate must have a log at least as up-to-date as the majority to win. This guarantees the new leader always has all committed entries.

**Commitment rule:** a leader only commits entries from its current term. Entries from previous terms are committed indirectly (when a new entry in the current term is committed, all prior entries are also committed).

---

## Raft vs Paxos

| | Paxos | Raft |
|---|---|---|
| Understandability | Notoriously hard | Designed to be understandable |
| Leader | Multi-leader possible (Multi-Paxos has a stable leader in practice) | Single leader per term |
| Log ordering | Complex; possible gaps | Strictly ordered; no gaps |
| Implementation | Many variants (Multi-Paxos, Fast Paxos, etc.) | Single well-specified algorithm |
| Used in | Chubby (Google), Zookeeper (ZAB, similar) | etcd, CockroachDB, TiKV, Consul |

---

## Real-World Usage

**etcd** — uses Raft. Kubernetes stores all cluster state in etcd. If the etcd quorum fails, Kubernetes stops accepting changes (but existing pods keep running).

**CockroachDB** — uses Raft per range (partition). Each 64MB range of data has its own independent Raft group, so the cluster can survive any minority of nodes failing.

**Zookeeper** — uses ZAB (Zookeeper Atomic Broadcast), a protocol similar to Raft designed for the same goal.

**Chubby (Google)** — uses Paxos. The distributed lock service that inspired Zookeeper.

---

## Fault Tolerance

A Raft/Paxos cluster of N nodes tolerates up to `(N-1)/2` failures:
- 3 nodes → tolerates 1 failure
- 5 nodes → tolerates 2 failures
- 7 nodes → tolerates 3 failures

**Use odd numbers** to avoid ties in elections. 5 nodes is the most common production setup — tolerates 2 failures with reasonable write latency (1 extra replica hop vs 3-node).
