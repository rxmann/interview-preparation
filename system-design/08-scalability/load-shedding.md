# System Design: Load Shedding

> Part of the [System Design](../index.md) series.

---

## What Load Shedding Is

Load shedding is the deliberate rejection of requests when a system is at or approaching capacity. Rather than accepting all requests and degrading quality for everyone (slow responses, timeouts, cascading failures), the system rejects the excess load early with a clear error — protecting the core service for requests that do get through.

The analogy: a circuit breaker in your home doesn't let you plug in more appliances than the circuit can handle. It trips and shuts off power to prevent an overload that would burn the wires.

**Philosophy:** it's better to serve 1,000 requests well than to serve 2,000 requests poorly. A 503 is better than a 60-second timeout.

---

## Why It's Necessary

Under sustained overload without shedding:

1. Request queue grows → latency increases for everyone
2. Timeouts cascade → callers retry → more load → more timeouts
3. Memory grows to accommodate the queue → OOM → process crashes
4. Recovery is slow — the queue must drain before latency returns to normal

With load shedding:
1. Excess requests are rejected immediately (fast path)
2. Accepted requests are served at normal latency
3. Callers get a clear 429/503 → they can back off or inform the user
4. Recovery is instant — when load drops, shedding stops

---

## Where to Shed

**At the edge (CDN / WAF / API gateway) — preferred:** reject before the request enters your infrastructure. The edge has effectively unlimited capacity for rejections. Rate limiting at API Gateway is a form of load shedding.

**At the load balancer:** return 503 when the backend pool is unhealthy or overwhelmed.

**At the application layer:** check a signal (CPU, queue depth, semaphore count) before processing. If overloaded, return early.

**At the queue:** bounded queue with a maximum size. When full, new messages are dropped (or producers are blocked). See [backpressure](../05-messaging/backpressure.md).

---

## Signals for Shedding Decisions

**CPU utilization > threshold:** `if cpu_percent > 85: return 503`. Simple. Lags slightly — CPU is measured after the fact.

**Request queue depth:** a pending-request counter. If more than N requests are waiting, shed new ones.

**Semaphore / concurrency limit:** a semaphore with N permits. Each in-flight request holds a permit; when all are taken, new requests are shed immediately.

```python
semaphore = threading.Semaphore(100)  # max 100 concurrent requests

def handle_request(request):
    if not semaphore.acquire(blocking=False):
        return Response(status=503, body="Service overloaded")
    try:
        return process(request)
    finally:
        semaphore.release()
```

**Latency-based:** if the p99 of recent requests exceeded T ms, start shedding. Directly measures the user experience rather than a proxy metric.

---

## Priority-Based Shedding

Not all requests are equal. Under load, serve the most important requests first.

**Priority tiers:**
- **P0 — Never shed:** health checks, auth endpoints, payment completion
- **P1 — Shed last:** paying users, real-time APIs
- **P2 — Shed early:** free tier users, analytics events, background syncs
- **P3 — Shed first:** bulk exports, report generation, low-priority webhooks

Identify request priority from: API key tier, authentication status, endpoint, explicit priority header.

```python
def get_priority(request):
    if request.path in CRITICAL_PATHS:
        return 0
    if request.user and request.user.is_paid:
        return 1
    return 2

def handle_request(request):
    priority = get_priority(request)
    if is_overloaded() and priority >= SHED_THRESHOLD:
        return Response(status=503)
    return process(request)
```

---

## Graceful Degradation vs Hard Shedding

**Hard shedding:** reject the request entirely. Return 503. The user sees an error. Appropriate when the alternative is a 30-second timeout.

**Graceful degradation:** serve a reduced response instead of a full error.
- Return cached data instead of fresh data
- Return fewer results (top 10 instead of top 100)
- Skip expensive features (personalization, recommendations) and serve a generic response
- Serve a static "maintenance mode" page instead of the dynamic app

Graceful degradation requires the application to know which features are "nice to have" and which are essential — typically implemented as feature flags or fallback paths.

---

## Response Codes

**429 Too Many Requests:** the client specifically exceeded a rate limit. Implies the client should slow down. Include `Retry-After` header.

**503 Service Unavailable:** the server is overloaded or down. Implies try again later. Include `Retry-After`.

**502 Bad Gateway:** the proxy couldn't reach the upstream. Appropriate when the backend is completely unreachable.

Don't return 200 with an empty body for a shed request — callers may treat it as success and not retry.

---

## Combining with Circuit Breakers

Load shedding and circuit breakers work at different levels:

- **Load shedding:** protect *this service* from being overwhelmed by *inbound* requests
- **Circuit breaker:** protect *this service* from being blocked by an *outbound* failing dependency

Under heavy load:
1. Load shedding reduces incoming request rate → less downstream pressure
2. Circuit breaker stops calls to struggling dependencies → frees threads → more capacity for other requests

Both together bound blast radius from both directions.
