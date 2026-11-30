# System Design: Rate Limiting

> Part of the [System Design](../index.md) series.

---

## Why Rate Limiting

Rate limiting controls how many requests a client (user, API key, IP) can make in a given time window. It protects services from:
- **Abuse and scraping** — bots making millions of requests
- **Accidental misuse** — a client with a bug in a retry loop
- **Resource exhaustion** — one client starving all others
- **Cost control** — LLM API calls, SMS sends, expensive queries

---

## Algorithms

### Token Bucket

A bucket holds tokens. Each request consumes one token. Tokens are added at a fixed rate up to a maximum (the bucket capacity).

```
Bucket: capacity=10 tokens, refill rate=5 tokens/second

t=0s:   bucket=[10]  → 10 requests allowed immediately (burst)
t=0s:   10 requests come in → bucket=[0]
t=0.2s: 1 token added → bucket=[1]
t=0.5s: 1 more → bucket=[2]
         ...steady state: 5 requests/second sustainable
```

**Key property:** allows bursts up to the bucket capacity, then throttles to the refill rate. Burst is intentional — it accommodates natural request spikes without immediately rate-limiting.

**Used by:** AWS API Gateway, Stripe API, most token-based rate limiters.

### Leaky Bucket

Requests enter a queue (the "bucket") and are processed at a fixed rate — the queue "leaks" at a constant rate. If the queue is full, new requests are dropped.

```
Queue capacity: 100 requests
Drain rate: 50 req/s

Incoming burst of 200 requests:
  → 100 queued, 100 dropped
  → Drain at 50/s regardless of incoming rate
```

**Key property:** smooths out bursts into a constant output rate. Useful for protecting a service that can't handle bursty load.

**Difference from token bucket:** token bucket allows immediate bursts (take many tokens at once); leaky bucket enforces a steady output rate even if requests arrive simultaneously.

### Fixed Window Counter

Divide time into fixed windows (1 second, 1 minute). Count requests per window. Reset the counter at the start of each window.

```
Window: 1 minute, limit: 100 requests

00:00–01:00: 95 requests → allowed
01:00–02:00: 100 requests → 100th allowed; 101st rejected
```

**Problem — boundary burst:** a client can make 100 requests at 00:59 and 100 more at 01:00. That's 200 requests in 2 seconds, double the intended rate. The window boundary creates a vulnerability.

### Sliding Window Log

For each client, store the timestamp of every request in a sorted log. On each new request, count how many timestamps fall within the current window (now - window size). If count ≥ limit, reject.

```
Limit: 10 req/min
Current time: 12:01:30
Window: [12:00:30, 12:01:30]

Log: [12:00:31, 12:00:45, 12:01:00, 12:01:15, 12:01:28]
Count: 5 — allow this request
```

**Accurate** — no boundary vulnerability. **Expensive** — storing every timestamp per client uses a lot of memory at scale.

### Sliding Window Counter

A hybrid: combine the previous window's count (weighted by how much of the previous window overlaps the current window) with the current window's count.

```
Limit: 100/min
Previous window count: 80 (at 12:00)
Current window count: 20 (so far in 12:01)
Current time: 12:01:30 → 50% through the window

Estimate: 80 × 0.5 + 20 = 60 → under limit, allow
```

**Good balance:** approximate accuracy at O(1) space. Used by Redis's rate limiter libraries.

---

## Implementation

### Single Node

Simple in-memory counter with an expiring key. Fast, but doesn't work across multiple server instances.

### Distributed (Redis)

```lua
-- Atomic token bucket in Redis Lua script
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local refill_rate = tonumber(ARGV[2])
local now = tonumber(ARGV[3])

local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
local tokens = tonumber(bucket[1]) or limit
local last_refill = tonumber(bucket[2]) or now

local elapsed = now - last_refill
local new_tokens = math.min(limit, tokens + elapsed * refill_rate)

if new_tokens < 1 then
    return 0  -- rate limited
end

redis.call('HMSET', key, 'tokens', new_tokens - 1, 'last_refill', now)
redis.call('EXPIRE', key, 60)
return 1  -- allowed
```

A single Lua script executes atomically in Redis — no race conditions.

### Where to Enforce

**API Gateway (recommended):** enforce before the request reaches your service. AWS API Gateway, Kong, Nginx, Envoy all support rate limiting. Centralized — one place to configure limits, no per-service implementation.

**Service level:** useful for internal service-to-service rate limits (don't overwhelm a downstream service). Implemented in the calling service's HTTP client.

**Edge (CDN/WAF):** Cloudflare WAF rate limiting can block abusive IPs before they reach your infrastructure. Useful for DDoS mitigation.

---

## Rate Limit Headers

Standard response headers for rate limit information:

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 42
X-RateLimit-Reset: 1700000060

HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

Clients use `X-RateLimit-Remaining` to self-throttle before hitting the limit. `Retry-After` tells the client exactly when to retry after a 429.

---

## Rate Limiting Dimensions

Rate limit by multiple dimensions depending on the attack surface:

| Dimension | Protects against |
|---|---|
| Per user/API key | Individual abuse |
| Per IP | Unauthenticated requests, bots |
| Per endpoint | Expensive endpoints hit disproportionately |
| Per tenant (multi-tenant) | One tenant starving others |
| Global | Total system throughput cap |

**Common pattern:** per-API-key rate limit (the primary) + per-IP as a secondary defense for unauthenticated or pre-auth endpoints (login attempts, sign-up).
