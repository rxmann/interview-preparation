# System Design: Vector Clocks

> Part of the [System Design](../index.md) series.

---

## Why Physical Clocks Don't Work

In a distributed system, each node has its own clock. These clocks drift — they don't tick at exactly the same rate, and even with NTP synchronization they can be off by milliseconds to seconds. This matters when you need to determine whether event A happened before event B.

If Node A writes at `t=1000ms` and Node B writes at `t=999ms` (due to clock skew), Last-Write-Wins based on timestamps would choose Node A's write — even if Node B's write happened causally later and should have won.

Physical clocks can't be trusted for causal ordering. We need a different mechanism.

---

## Lamport Timestamps

Lamport timestamps (1978) provide a logical clock that respects causality without synchronized physical clocks.

**Rules:**
1. Each node maintains a counter, initially 0
2. On any local event: increment the counter
3. On sending a message: include the current counter value
4. On receiving a message: `counter = max(local, received) + 1`

**Property:** if A happened-before B, then `timestamp(A) < timestamp(B)`. But the converse is not true — a lower timestamp doesn't mean the event happened first; it might be from a concurrent, causally unrelated event.

Lamport timestamps establish a total order but can't distinguish between causally related and concurrent events.

---

## Vector Clocks

Vector clocks fix this by tracking causality per node. Each node maintains a vector (array) of counters, one per node in the system.

**Rules:**
- Each node's own counter increments on every local event
- On send: include the full vector; increment your own entry
- On receive: for each position, take `max(local[i], received[i])`; then increment your own entry

```
System: [Node A, Node B, Node C]
Initial: A=[0,0,0]  B=[0,0,0]  C=[0,0,0]

A writes: A=[1,0,0]
A sends to B: B receives [1,0,0] → B=[1,1,0]  (max then increment B's slot)
B sends to C: C receives [1,1,0] → C=[1,1,1]
A writes again: A=[2,0,0]  (concurrent with B's write — B doesn't know about A's second write)
```

**Comparing two vector clocks V1 and V2:**
- **V1 happened-before V2:** V1[i] ≤ V2[i] for all i, and V1[i] < V2[i] for at least one i
- **V2 happened-before V1:** symmetric
- **Concurrent:** neither happened-before the other — they conflict

```
A=[2,2,0] vs B=[1,3,0]
  A[0]=2 > B[0]=1 → A not ≤ B
  A[1]=2 < B[1]=3 → B not ≤ A
  → Concurrent — conflict!
```

This is the key advantage over Lamport timestamps: vector clocks can detect concurrent events that need conflict resolution.

---

## Usage in Distributed Systems

### Riak

Riak uses vector clocks (called "causal contexts") to track object versions. When two clients write the same key concurrently:
- Riak stores both versions as siblings
- The next read returns both siblings and their vector clocks
- The client (or Riak's conflict resolver) merges them

The vector clock tells the system: these two writes are causally unrelated — both must be preserved until one client reconciles them.

### Amazon DynamoDB / Dynamo

The original Dynamo paper (Amazon, 2007) used vector clocks per object. After observing that the vector clocks grew large (many nodes × many writes), Amazon switched to a simpler timestamp-based approach (LWW) for DynamoDB, accepting that concurrent writes simply lose one update.

### Git

Git's commit DAG is essentially a vector clock — a commit's parents form a causal history. Git `merge` works by finding the common ancestor and applying concurrent changes — exactly the conflict detection that vector clocks enable.

---

## Version Vectors vs Vector Clocks

Technically distinct in literature, but often conflated:
- **Vector clock:** attached to individual events; tracks causality of events
- **Version vector:** attached to replicas; tracks which writes each replica has seen

For practical distributed systems discussions, treating them as the same concept is fine.

---

## Interview Note

Vector clocks come up in: "how do you detect and resolve conflicts in a leaderless distributed system?" The answer flow:
1. Each write is tagged with a vector clock
2. On read, if two replicas have values with conflicting vector clocks (concurrent writes), surface both to the application
3. Application merges (or LWW/CRDT resolves automatically)
4. Write back the merged value with a new vector clock that dominates both

Compare to [consistency-models.md](../01-fundamentals/consistency-models.md) for where vector clocks fit in the broader consistency spectrum.
