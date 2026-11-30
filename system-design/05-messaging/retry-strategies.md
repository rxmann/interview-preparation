# System Design: Retry Strategies

> Part of the [System Design](../index.md) series.

---

## Why Retries

Failures in distributed systems are often transient: a downstream service is momentarily overloaded, a network packet is dropped, a database connection times out. Retrying gives the system a chance to succeed on a subsequent attempt without manual intervention.

**The risk:** naive retries can make things worse. Retrying immediately after a failure, at high frequency, floods an already-struggling service with more requests — a retry storm. Good retry strategies recover gracefully without compounding the problem.

---

## Retry Strategies

### Immediate Retry

Retry right away, once or twice. Useful for genuinely transient errors (a lock contention, a brief packet loss). After 1–2 immediate retries, switch to a backoff strategy.

**Risk:** if the failure is due to load (the service is overloaded), an immediate retry adds more load. Never loop on immediate retries.

### Fixed Delay

Wait a fixed interval between retries.

```
attempt 1 → fail → wait 5s → attempt 2 → fail → wait 5s → attempt 3
```

Simple, predictable. Better than immediate retry, but all clients retry in sync — if 100 clients all waited 5s after the same outage, they all hit the service at t+5s simultaneously. This is a **thundering herd**.

### Exponential Backoff

Double the wait time after each failure.

```
attempt 1 → fail → wait 1s
attempt 2 → fail → wait 2s
attempt 3 → fail → wait 4s
attempt 4 → fail → wait 8s
attempt 5 → fail → wait 16s
```

The service gets progressively more breathing room. After a brief outage, the first retry wave hits quickly; subsequent waves are spread out, reducing load.

**Cap the max delay:** backoff to a cap (e.g., 60s max), then retry at that interval rather than waiting minutes or hours.

### Exponential Backoff with Jitter

Add randomness to the delay so clients don't all retry at the same time (the thundering herd problem).

```python
delay = min(cap, base * 2 ** attempt) + random.uniform(0, max_jitter)
```

Clients with the same base backoff now retry at slightly different times, spreading load.

**Full jitter** — `random.uniform(0, min(cap, base * 2 ** attempt))` — spreads retries across the entire backoff window. Best for high-concurrency scenarios.

**Decorrelated jitter** — `random.uniform(base, prev_delay * 3)` — each retry's delay is randomly between the base and 3× the previous delay. Good balance of spread and backoff growth.

---

## Retry Budget / Max Attempts

Retries are not infinite. Set a maximum:

- **Max attempts:** stop after N retries and move to the DLQ or return an error.
- **Max elapsed time:** stop retrying after a wall-clock duration regardless of attempt count.
- **Deadline propagation:** if the original request has a 10s timeout, there's no point retrying after 9.5s. Pass deadlines through the system and abort retries when the deadline expires.

---

## What to Retry

**Retry on transient errors:**
- 429 Too Many Requests (rate limited)
- 503 Service Unavailable
- 504 Gateway Timeout
- Network timeouts, connection errors

**Do not retry on permanent errors:**
- 400 Bad Request (the message is malformed — retrying won't fix it)
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found (the resource doesn't exist)

**Be careful with 500:** could be transient (OOM killer hit the server) or permanent (a code bug that crashes on a specific input). Retry with a low max count; move to DLQ after.

---

## Idempotency is a Prerequisite for Retries

Retrying a non-idempotent operation causes duplicate side effects: a double charge, a duplicate email, two records created. Before adding retries, ensure the operation is safe to run more than once.

Strategies: idempotency keys, natural idempotency (PUT vs POST), deduplication at the queue layer. See [idempotency.md](idempotency.md).

---

## Circuit Breaker

A circuit breaker is a wrapper around a downstream call that stops retrying when the failure rate crosses a threshold, preventing cascading failures.

```
States:
  CLOSED  → normal operation; failures tracked
  OPEN    → downstream is unhealthy; calls fail fast (no attempt)
  HALF-OPEN → allow one probe request to test recovery
```

```
Closed: 5 failures in 10s → Open (stop calling the service)
Open: after 30s → Half-Open (send one test request)
Half-Open: success → Closed | failure → Open again
```

**Why not just retry indefinitely?** A service that's down for 2 minutes will receive thousands of retries from every caller, each holding a thread/connection. Circuit breakers shed that load: callers fail fast, release resources, and the downstream service has time to recover.

**In AWS:** AWS SDK has built-in retry + backoff logic. API Gateway can be configured with exponential backoff. For cross-service circuit breaking, use service meshes (App Mesh) or implement it in the application layer (e.g., with the `resilience4j` or `pybreaker` library).
