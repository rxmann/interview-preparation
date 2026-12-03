# System Design: Logging

> Part of the [System Design](../index.md) series.

---

## What Logging Is For

Logs are the narrative of what happened. When something goes wrong, logs are how you reconstruct the sequence of events, understand the state at each step, and find the root cause.

Three types of data in observability (the "three pillars"):
- **Logs** — discrete events with context (what happened, when, to what)
- **Metrics** — numeric measurements over time (request rate, error rate, latency p99)
- **Traces** — end-to-end request flow across services

Logs are the highest-fidelity signal but also the highest-volume and most expensive to store and query.

---

## Structured Logging

Log lines should be machine-parseable JSON, not free-form strings.

**Bad (unstructured):**
```
[2024-01-15 14:23:01] ERROR Failed to process order 12345 for user 789: payment declined
```

**Good (structured):**
```json
{
  "timestamp": "2024-01-15T14:23:01.234Z",
  "level": "error",
  "message": "payment declined",
  "service": "order-service",
  "trace_id": "abc123def456",
  "span_id": "789xyz",
  "order_id": "12345",
  "user_id": "789",
  "payment_provider": "stripe",
  "error_code": "card_declined",
  "duration_ms": 234
}
```

Structured logs can be filtered, aggregated, and queried by field. `error_code = "card_declined" GROUP BY payment_provider` on structured logs is instant. Parsing that from unstructured strings requires regex and is brittle.

---

## Log Levels

| Level | Use for |
|---|---|
| `DEBUG` | Detailed diagnostic info, only enabled in development |
| `INFO` | Normal operations — requests processed, jobs completed, connections established |
| `WARN` | Something unexpected but recoverable — retry succeeded, cache miss, deprecated usage |
| `ERROR` | Something failed and requires attention — exception, failed request after retries |
| `FATAL` / `CRITICAL` | Service cannot continue — startup failure, unrecoverable state |

**In production:** INFO and above. DEBUG logs at production volume would overwhelm storage and add latency.

**Dynamic log levels:** some systems support changing log level at runtime without restart (via an API or feature flag). Useful to temporarily enable DEBUG for a specific service when diagnosing a production issue.

---

## What to Log

**Always log:**
- Request received (with trace ID, user ID if authenticated, endpoint)
- Response sent (status code, duration)
- Errors with full stack trace and context
- State transitions (order moved to SHIPPED, user account locked)
- External calls (to downstream services, databases, 3rd party APIs) with duration

**Never log:**
- Passwords, tokens, API keys, session IDs
- PII unless required and your data classification policy permits it (and even then, mask or hash)
- Credit card numbers (even masked — use a token reference instead)
- Private keys

---

## Correlation IDs / Trace IDs

Every request should carry a unique ID from entry to exit, included in every log line it generates. When a request flows through 5 services, the trace ID lets you filter all logs for that one request across all services.

Generate at the edge (API gateway or load balancer), propagate via HTTP headers (`X-Request-ID`, `traceparent` for W3C Trace Context), log in every service. See [distributed-tracing.md](distributed-tracing.md) for the full model.

---

## Log Aggregation Pipeline

Application containers write logs to `stdout`. A log shipper (Fluent Bit, Fluentd, the CloudWatch agent) collects them and sends to a central store.

```
App (stdout) → Fluent Bit (sidecar/daemonset) → CloudWatch Logs / Elasticsearch / Loki
                                                         ↓
                                                  Kibana / Grafana / CloudWatch Insights
                                                  (query, dashboard, alert)
```

**AWS:** CloudWatch Logs + CloudWatch Log Insights for queries. Expensive at scale.

**Self-hosted:** Elasticsearch + Kibana (ELK stack) or Loki + Grafana. Loki is cheaper (indexes only metadata, not full text) but less powerful for ad-hoc queries.

---

## Retention and Cost

Logs are expensive. Set retention policies:
- **Hot storage** (Elasticsearch, CloudWatch): 7–30 days for recent, queryable logs
- **Warm/cold storage** (S3): 90 days to 1 year, compressed, queryable via Athena
- **Archive** (S3 Glacier): compliance retention (7 years for financial), rarely queried

**Sampling:** for very high-volume, low-signal logs (health check pings, static asset requests), log 1% and discard the rest. Full-fidelity logging of 100,000 health checks per minute gives no information and costs a lot.

**Filtering at the shipper:** drop known-noisy log lines before they hit the central store. Add this to Fluent Bit config, not the application.
