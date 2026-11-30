# System Design: Circuit Breaker

> Part of the [System Design](../index.md) series.

---

## Why Circuit Breakers Exist

In a microservices system, one slow or failing service can cascade into a system-wide outage. Without a circuit breaker:

1. Service A calls Service B
2. Service B is slow (high latency or timing out)
3. Service A's threads pile up waiting for B's response
4. Service A runs out of threads → it starts timing out too
5. All callers of A also queue up → cascade failure

A circuit breaker stops this by **failing fast** — once B is detected as unhealthy, A returns an error immediately without attempting the call. A returns errors too, but it does so quickly, without holding threads. The cascade is contained.

---

## The Three States

```mermaid
stateDiagram-v2
    CLOSED --> OPEN : failure threshold exceeded
    OPEN --> HALF_OPEN : after wait interval
    HALF_OPEN --> CLOSED : probe request succeeds
    HALF_OPEN --> OPEN : probe request fails
```

**CLOSED (normal operation):**
- All requests pass through
- Failures are counted in a rolling window
- If failures exceed the threshold (e.g., 50% of last 10 requests fail), trip to OPEN

**OPEN (failing fast):**
- Requests are rejected immediately without calling the downstream service
- Returns a pre-defined fallback or error
- After a configured wait (30s, 60s), transitions to HALF-OPEN

**HALF-OPEN (testing recovery):**
- Allows one (or a small number of) probe requests through
- If the probe succeeds → CLOSED (downstream recovered)
- If the probe fails → OPEN again (wait longer)

---

## Thresholds and Configuration

**Failure threshold:** the percentage of failures (or absolute count) that trips the breaker. Too low = breaker trips on transient spikes. Too high = cascades before the breaker activates.

**Window type:**
- **Count-based:** trip if X out of the last N requests failed
- **Time-based:** trip if failure rate > X% over the last T seconds

Time-based windows (sliding window) are more accurate under varying traffic — a count-based window of 10 requests might not trip if traffic is very low (1 failure in 1 request = 100% but only 1 failure).

**Wait duration:** how long to stay OPEN before testing. Start with the typical recovery time of the downstream service (a restart takes ~30s, a deploy takes ~2 minutes).

**Example config (Resilience4j):**
```yaml
resilience4j.circuitbreaker:
  instances:
    paymentService:
      slidingWindowType: COUNT_BASED
      slidingWindowSize: 10
      failureRateThreshold: 50       # 50% failures → OPEN
      waitDurationInOpenState: 30s
      permittedNumberOfCallsInHalfOpenState: 3
```

---

## Fallback Strategies

When the circuit is OPEN, the caller needs to do something other than propagate the error:

**Return a default:** return a cached response, a default value, or empty data. User's feed shows cached posts instead of an error.

**Return a degraded response:** show less data. Product page loads without recommendations if the recommendation service is down.

**Queue for later:** enqueue the request; process it when the service recovers (only viable for async operations).

**Fail visibly:** return an error to the user. Sometimes the right choice — better a clear error than silent data loss or a misleading partial response.

**Fail silently:** log the failure but proceed without the data. A missing analytics ping is not user-visible.

---

## Circuit Breaker vs Retry

Circuit breakers and retries work at different layers and complement each other:

| | Retry | Circuit Breaker |
|---|---|---|
| Goal | Recover from transient failure | Prevent cascading failure |
| Timing | Per-request | System state |
| Trigger | A single request fails | Many requests fail |
| Effect | Sends the request again (with delay) | Stops sending requests entirely |

**Combined:** retry within the circuit breaker. If a request fails, retry with backoff (up to N times). If retries exhaust, count as a failure toward the circuit breaker threshold. When the breaker is OPEN, skip retries entirely — fail fast.

For backoff strategies and retry configuration, see [retry-strategies.md](../05-messaging/retry-strategies.md).

---

## Libraries

| Language | Library |
|---|---|
| Java/Spring | Resilience4j, Hystrix (deprecated) |
| Python | pybreaker, tenacity |
| Go | sony/gobreaker |
| Node.js | opossum |
| Service mesh | Istio, Envoy (circuit breaking at the proxy layer — no code changes needed) |

**Service mesh circuit breaking** is worth highlighting: Istio/Envoy can enforce circuit breaking at the proxy level, transparently to the application. No library integration needed. The tradeoff: less control over fallback logic (the proxy just rejects the request; the application can't return a custom cached response).
