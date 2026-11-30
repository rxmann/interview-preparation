# System Design: Bulkhead Pattern

> Part of the [System Design](../index.md) series.

---

## What the Bulkhead Pattern Is

The bulkhead pattern isolates different parts of a system so a failure in one part doesn't cascade into others. The name comes from ship design: a ship's hull is divided into watertight compartments (bulkheads) so a hole in one compartment doesn't sink the whole ship.

In software: allocate separate resources (thread pools, connection pools, rate limit quotas) for different classes of work. A surge of one type of traffic can't starve all other traffic.

---

## The Problem Without Bulkheads

Imagine a service with a single shared thread pool of 50 threads:

```
Normal traffic:   40 threads serving API requests
Slow dependency:  10 threads waiting on a slow downstream call

Downstream slows down significantly:
  → 50 threads waiting on the slow call
  → all other requests queue up
  → entire service becomes unresponsive
```

One slow dependency brings down the whole service.

---

## Thread Pool Isolation

Allocate a separate, bounded thread pool per downstream dependency. If the payment service is slow, its thread pool fills up, and payment requests wait — but order service and user profile requests continue on their own thread pools, unaffected.

```
Request types → Thread pools:
  PaymentService calls  → pool of 10 threads
  InventoryService      → pool of 10 threads
  UserProfileService    → pool of 20 threads
  API request handlers  → pool of 50 threads
```

If PaymentService is slow and fills its 10-thread pool, payment API calls get rejected (or use a fallback). Everything else still runs.

**Hystrix (Netflix, now deprecated) made this configurable.** Resilience4j's `Bulkhead` does the same in Java. For async (non-thread-blocking) code, use **semaphore isolation** instead — a bounded counter that limits concurrent calls to a dependency.

---

## Connection Pool Isolation

The same principle applies to database connection pools. Rather than a single pool for all queries:

```
Reporting queries   → pool of 5 connections  (slow; don't starve OLTP)
OLTP queries        → pool of 20 connections
Admin queries       → pool of 2 connections
```

A heavy reporting query that holds connections for 10 seconds won't exhaust the pool for user-facing OLTP queries.

---

## Service-Level Bulkheads

At a higher level, entire service instances can be isolated per customer tier or use case:

**Dedicated instances per tenant:** a large enterprise customer's heavy API usage doesn't affect the latency of smaller customers.

**Separate services per use case:** the batch processing service (nightly report generation) runs on its own fleet. Even if it saturates CPU, the real-time API service is unaffected.

**Rate limits per client:** each API consumer gets their own rate limit quota. One client making 10,000 req/s doesn't block another from making 100 req/s. See [rate-limiting.md](rate-limiting.md).

---

## Bulkhead + Circuit Breaker

They're complementary, not alternatives:

- **Bulkhead** prevents one resource from consuming all capacity (limits concurrent calls)
- **Circuit breaker** stops calling a failed service entirely (trips on failure rate)

**Together:** the bulkhead bounds the blast radius when a dependency is slow. The circuit breaker stops calls when the dependency is failing. Under sustained failure, the circuit breaker opens first — the bulkhead ensures that even before it opens, the failure is contained.

---

## When to Apply

**Apply bulkheads when:**
- A downstream service has unpredictable latency or failure rates
- Different workloads have very different resource needs (slow batch + fast interactive)
- Multi-tenant system where one tenant's load shouldn't affect others
- A single pool exhaustion has caused production incidents

**Start without** explicit bulkheads for simple services. Add them when profiling shows contention or when incidents reveal cross-contamination between unrelated request types.
