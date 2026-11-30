# System Design: Clock Synchronization

> Part of the [System Design](../index.md) series.

---

## The Problem with Clocks

Every node in a distributed system has a hardware clock that drifts over time — it doesn't tick at exactly the right speed. Left unsynced, clocks diverge by seconds to minutes. Even with NTP synchronization, clocks across a network can differ by milliseconds to tens of milliseconds under normal conditions, and much more during network congestion or clock corrections.

**Why this matters:**
- **Timestamps for ordering events** — if two writes happen within 1ms of each other on different nodes, which one wins Last-Write-Wins? The node with a slightly fast clock always wins.
- **Lease/TTL expiry** — a distributed lock with TTL=10s expires based on each node's local clock. If clocks differ by 5s, one node thinks the lock is valid when another thinks it expired.
- **Causality** — physical timestamps alone can't establish whether event A happened before event B on different machines.

---

## NTP (Network Time Protocol)

NTP synchronizes clocks by measuring round-trip time to time servers and adjusting for network delay.

**Accuracy:** 1–10ms over the internet; 0.1ms in a LAN. Not precise enough for distributed ordering, but sufficient for most operational purposes (logging, monitoring, TTL approximations).

**Clock adjustments:** when NTP corrects a clock that's ahead, it *slews* (gradually slows) the clock rather than jumping backward. Jumping backward would cause timestamps to repeat — events at t=1000 appear before events at t=999 in logs. Slewing avoids this but means the clock may be temporarily slow or fast during correction.

**Leap seconds:** UTC occasionally adds a leap second (clock jumps from 23:59:59 to 23:59:60). This has caused crashes in production systems (famous 2012 Linux kernel leap second bug). Mitigate with "leap smearing" — spread the leap second over a 12–24 hour window.

---

## Lamport Timestamps

For logical ordering without physical clock accuracy, Lamport timestamps provide a consistent ordering based on message passing. See [vector-clocks.md](vector-clocks.md) for details.

**Key property:** if event A causally precedes event B, then `Lamport(A) < Lamport(B)`. But the reverse isn't true — concurrent events can have any relative order.

---

## Hybrid Logical Clocks (HLC)

HLC combines physical time with logical clocks to get the best of both:
- **Physical time for approximate real-world ordering** — events close in real time get close timestamps
- **Logical increment when physical time is insufficient** — if two events on the same node happen in the same millisecond, the logical component differentiates them

```
HLC timestamp: (physical_time, logical_counter, node_id)

Event on node A at t=1000ms: (1000, 0, A)
Another event at t=1000ms:   (1000, 1, A)   ← same ms, increment logical
Event at t=1001ms:           (1001, 0, A)   ← new ms, reset logical
```

On message receipt: `HLC = max(HLC_local, HLC_received)`, increment logical if equal.

**Used by:** CockroachDB (for multi-version MVCC across nodes), Yugabyte DB.

**Property:** HLC always advances; reading events in HLC order respects causality; timestamps are close to real-world time for human interpretability.

---

## TrueTime (Google Spanner)

Google Spanner solves clock uncertainty with hardware: atomic clocks and GPS receivers in each datacenter, synchronized with an uncertainty bound.

**TrueTime API:**
- `TT.now()` returns `[earliest, latest]` — the current time is *definitely* within this range
- `TT.after(t)` returns true if `t` has *definitely* passed

**Why this works for linearizability:** before committing a transaction, Spanner waits until `TT.after(commit_timestamp)` — it deliberately waits out the clock uncertainty (typically 1–7ms). After that wait, the commit timestamp is definitely in the past, and any future transaction will get a later timestamp. Global total order is guaranteed.

**Cost:** every write has 1–7ms of artificial latency for the uncertainty wait. For a global banking system, this is an acceptable tradeoff for linearizability across continents.

---

## Practical Summary

| Mechanism | Accuracy | Ordering guarantee | Use case |
|---|---|---|---|
| NTP | ~1ms LAN, ~10ms internet | None (physical only) | Ops, logging, approximate TTL |
| Lamport timestamps | Logical only | Causal (happens-before) | Simple event ordering |
| Vector clocks | Logical only | Causal + concurrent detection | Conflict detection in leaderless systems |
| HLC | Physical ± ms + logical | Causal + close to real time | Distributed DBs (CockroachDB) |
| TrueTime | ±7ms bounded uncertainty | Linearizable global | Spanner-class globally distributed DBs |

**Rule of thumb:** use logical clocks (Lamport/vector) or HLC for distributed coordination. Use physical timestamps (NTP) for human-readable logging, monitoring, and rough TTLs where millisecond accuracy isn't required. Never use raw physical timestamps to establish distributed event order.
