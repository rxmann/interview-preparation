# System Design: Retry & Backoff

> Part of the [System Design](../index.md) series.

---

## Overview

Retry strategies in distributed systems are covered in depth in [05-messaging/retry-strategies.md](../05-messaging/retry-strategies.md), including:
- Immediate retry, fixed delay, exponential backoff, jitter
- Circuit breaker integration
- What to retry vs not retry
- Idempotency as a prerequisite

This file focuses on the **distributed systems specific concerns** — where retries interact with consistency, ordering, and cross-service state.

---

## Idempotency at Service Boundaries

Retrying a network call means the downstream service might receive and execute the request multiple times (the first execution succeeded, but the response was lost in transit). The calling service retries, the downstream executes again.

**Rule:** any service that accepts retryable calls must be idempotent for those calls.

**Idempotency key pattern for service-to-service calls:**
```
POST /payments
X-Idempotency-Key: order_42_payment_attempt_1
{ amount: 100, currency: "USD" }
```

The payment service stores the result against the key. If the same key arrives again, it returns the stored result without processing the payment twice.

See [05-messaging/idempotency.md](../05-messaging/idempotency.md) for key design and storage.

---

## Retry Budgets

In a microservices system, retries amplify traffic. If Service A retries 3×, Service B (called by A) also retries 3×, and Service C (called by B) also retries 3×, one original request becomes 27 downstream requests at the leaf. Under high load, this amplification can tip a struggling service from "slow" to "down."

**Retry budget:** a system-wide cap on the total fraction of calls that can be retries. If retries are consuming >10% of total capacity, something is wrong — retries are masking a systemic issue, not a transient one.

**Deadline propagation:** pass the original request's deadline through the call chain. If the client has a 5s timeout and 4.5s have already elapsed, don't retry — the client will time out anyway. Retrying wastes server capacity.

---

## Hedged Requests

A hedge is a speculative retry sent before the original times out, to reduce tail latency. After 95% of normal response times have elapsed, send the same request to a second replica. Use whichever response arrives first; cancel the other.

```
t=0ms:   Send request to replica A
t=50ms:  95th percentile response time — send same request to replica B
t=52ms:  Replica B responds → use it, cancel A
```

**Cost:** ~5% more backend load in exchange for eliminating tail latency for slow requests.

**Risk:** if the operation is not idempotent, the hedge causes a duplicate. Only hedge idempotent operations (reads, or writes with idempotency keys).

Hedging is a read-optimization pattern — common in Cassandra, BigTable, and AWS SDK speculative execution.

---

## Timeout Hierarchy

Distributed systems have multiple timeout layers. They should be nested from innermost to outermost:

```
Client request timeout: 10s
  └── API gateway timeout: 8s
       └── Service A → Service B call timeout: 3s
            └── Database query timeout: 2s
```

Each timeout must be strictly less than its parent. If the DB timeout (2s) equals the service call timeout (3s), you waste 1s of the 3s window on a request that will fail regardless.

**Recommended pattern:**
- DB / external API timeout: 1–2s
- Internal service-to-service call: 2–5s (including one retry)
- API gateway: sum of service calls + overhead
- Client-visible timeout: enough to cover the full happy path with one retry

---

## Per-Attempt vs Total Timeout

When retrying with backoff, distinguish between:

- **Per-attempt timeout:** how long to wait for each individual attempt (e.g., 2s)
- **Total timeout / deadline:** the absolute deadline for all attempts combined (e.g., 10s)

```python
deadline = time.time() + 10  # 10s total
for attempt in range(5):
    remaining = deadline - time.time()
    if remaining <= 0:
        raise TimeoutError("deadline exceeded")
    try:
        result = call_service(timeout=min(2.0, remaining))
        return result
    except (Timeout, ServiceError):
        sleep(backoff_with_jitter(attempt))
```

Without a total deadline, retries can keep a request alive long after the client has given up, consuming server resources for work nobody wants.
