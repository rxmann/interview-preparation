# System Design: Distributed Locks

> Part of the [System Design](../index.md) series.

---

## Why Distributed Locks

In a single process, mutexes prevent concurrent access to a resource. In a distributed system running across multiple processes and machines, mutexes don't work — there's no shared memory. A distributed lock achieves the same goal: at most one node holds the lock at a time.

**Use cases:**
- Prevent two workers from processing the same job
- Prevent double-charging in a payment flow
- Coordinate leader election
- Avoid duplicate cron jobs across instances

---

## Redis SETNX (Simple Case)

The standard Redis pattern uses `SET NX EX` — set if not exists, with expiry:

```
LOCK:   SET lock_key <unique_value> NX EX 30
         → OK: lock acquired; hold it for up to 30 seconds
         → nil: lock already held by someone else

UNLOCK: if GET lock_key == <unique_value>:
            DEL lock_key
         else:
            (don't delete — we don't own it)
```

**Why a unique value?** So the lock holder can verify it's releasing its own lock, not one accidentally acquired by a different node after the first node's TTL expired. Use a UUID per lock acquisition.

**Why TTL?** If the lock holder crashes, the TTL ensures the lock is eventually released. Without TTL, a crash leaves the lock held forever.

**The TTL expiry gotcha:** if the holder's operation takes longer than the TTL (slow query, GC pause, network delay), the TTL expires, another node acquires the lock, and now two nodes hold it simultaneously. Solutions:
- Set TTL generously (longer than the longest realistic operation)
- Renew the TTL ("heartbeat") while still working
- Use fencing tokens at the resource level (see below)

**Atomicity of unlock:** `GET` + `DEL` is not atomic. Use a Lua script:
```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

---

## Fencing Tokens

A fencing token is a monotonically increasing number returned with each lock acquisition. The lock holder passes the token to the resource it's protecting. The resource rejects writes with a stale (lower) token.

```
Lock acquisition 1 → token = 100
Lock acquisition 2 → token = 101

Node A holds token=100, pauses (GC), lock expires
Node B acquires lock → token=101, writes to storage
Node A wakes up, tries to write with token=100 → storage rejects (100 < 101)
```

This protects against the "expired but still running" case that TTL alone can't prevent.

Requires the storage system to enforce token ordering — works naturally with monotonic version columns (UPDATE WHERE version = $expected AND version < $token).

---

## Redlock (Multi-Node Redis)

A single Redis node is a SPOF for the lock. If Redis goes down, no locks can be acquired. If the Redis replica is promoted after the leader crashes but before replication of the lock write, the new leader has no record of the lock — another node can acquire it.

**Redlock** (Martin Kleppmann's critique aside) uses 2N+1 Redis nodes and acquires the lock on a majority:

```
Nodes: R1, R2, R3, R4, R5 (5 Redis instances)

Lock:
  Record start time t1
  Try SETNX on all 5 nodes (in parallel, with short timeout)
  If >= 3 succeeded AND elapsed time < TTL → lock acquired
  Else → unlock all, retry

Unlock:
  DEL on all 5 nodes
```

**Controversy:** Redlock has known failure modes under clock drift and GC pauses. For safety-critical locks (financial transactions), prefer a consensus-based system (etcd, Zookeeper) which provides stronger guarantees than Redis.

---

## Database-Based Locks

For services already using a relational database, an advisory lock or a lock table is simpler than Redis.

**Postgres advisory locks:**
```sql
-- Session-level: held until released or session ends
SELECT pg_advisory_lock(12345);
-- ... do work ...
SELECT pg_advisory_unlock(12345);

-- Transaction-level: released automatically on commit/rollback
SELECT pg_advisory_xact_lock(12345);
```

The lock ID (12345) is application-defined — use a hash of the resource name.

**Lock table (application-level):**
```sql
INSERT INTO distributed_locks (resource, holder, expires_at)
VALUES ('job_42', 'worker-3', NOW() + INTERVAL '30 seconds')
ON CONFLICT (resource) DO NOTHING;

-- Returns 1 row on success (lock acquired), 0 on conflict (already locked)
```

A background process expires stale locks where `expires_at < NOW()`.

---

## Choosing an Approach

| | Redis SETNX | Redlock | etcd/Zookeeper | DB advisory lock |
|---|---|---|---|---|
| Strength | Weak (SPOF, clock issues) | Medium | Strong (consensus-based) | Medium |
| Ops complexity | Low | Medium | High | Low (already using DB) |
| Performance | Very fast | Fast | Moderate | Moderate |
| Use when | Simple coordination, tolerate occasional failures | Redis HA without Zookeeper | Safety-critical, existing etcd/Consul | Already use Postgres, low throughput |

For distributed caching lock patterns (cache stampede), see [04-caching/distributed-locks.md](../04-caching/distributed-locks.md).
