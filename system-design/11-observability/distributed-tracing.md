# System Design: Distributed Tracing

> Part of the [System Design](../index.md) series.

---

## Why Distributed Tracing

A request in a microservices system passes through many services. When a request is slow or fails, logs show what happened within each service, but not how the services related to each other — which call caused the latency, where time was spent overall.

Distributed tracing reconstructs the full path of a request across all services, with timing for each hop. It answers: "This request took 2.3s — where did that time go?"

---

## Concepts

**Trace:** the full journey of a single request across all services. Has a unique `trace_id`.

**Span:** one unit of work within a trace. A database query, an HTTP call to a downstream service, a cache lookup. Has:
- `span_id` — unique ID for this span
- `trace_id` — which trace it belongs to
- `parent_span_id` — which span triggered this one (null for the root span)
- `name` — what operation this is ("GET /users", "SELECT users", "redis GET")
- `start_time`, `end_time`, `duration`
- `status` (OK, ERROR)
- `attributes` — key-value metadata (HTTP method, DB table, error message)

**Context propagation:** the trace ID and span ID are passed between services via HTTP headers. The calling service injects them; the receiving service extracts and continues the trace.

W3C Trace Context standard headers:
```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
              ^^ version  ^^ trace_id (128-bit hex)   ^^ parent_span_id  ^^ flags
```

---

## How a Trace Looks

```
[A: API Gateway          ] 0ms ────────────────────────────── 2300ms
  [B: Order Service      ]  50ms ───────────────────── 2200ms
    [C: Auth check       ]   60ms ── 100ms
    [D: DB: SELECT order ]  110ms ─── 200ms
    [E: Payment Service  ]  210ms ──────────────── 1900ms
      [F: Stripe API call]  220ms ──────────── 1800ms  ← 1600ms here
    [G: DB: UPDATE order ]  1920ms ─── 1980ms
    [H: SNS publish      ]  1990ms ─ 2050ms
```

Immediately visible: 1600ms spent in the Stripe API call. Without tracing, you'd see a slow request but not know where the time went.

---

## OpenTelemetry

OpenTelemetry (OTel) is the standard SDK and protocol for distributed tracing (and metrics and logs). Vendor-neutral — instrument once, send to any backend.

**Instrumentation:** libraries auto-instrument popular frameworks (Flask, FastAPI, Express, Spring, gRPC). Manual instrumentation for custom spans:

```python
from opentelemetry import trace

tracer = trace.get_tracer("order-service")

def process_order(order_id):
    with tracer.start_as_current_span("process_order") as span:
        span.set_attribute("order.id", order_id)
        
        with tracer.start_as_current_span("validate_inventory"):
            result = check_inventory(order_id)
            span.set_attribute("inventory.available", result)
        
        # context propagates automatically to downstream calls
        payment_result = payment_client.charge(order_id)
```

**OTLP (OpenTelemetry Protocol):** the wire protocol. Apps export spans via OTLP to a collector or directly to a backend.

---

## Backends

| Backend | Type | Notes |
|---|---|---|
| Jaeger | Open-source | CNCF project, Cassandra/Elasticsearch storage |
| Zipkin | Open-source | Simple, battle-tested |
| AWS X-Ray | Managed | Native AWS integration, service map visualization |
| Datadog APM | Commercial | Traces + metrics + logs unified |
| Honeycomb | Commercial | High-cardinality trace analytics |
| Grafana Tempo | Open-source | Pairs with Grafana + Loki + Prometheus |

---

## Sampling

Tracing every request at high throughput is expensive. Sampling strategies:

**Head-based sampling (at the entry point):** decide upfront whether to trace a request. Simple — either trace it or don't. Problems: you don't know if a request will be interesting when it starts. You'll miss rare slow requests if you sample 1% uniformly.

**Tail-based sampling (at the collector):** buffer spans, make the sampling decision after the request completes. Sample 100% of errors, 100% of slow requests (> 1s), and 1% of everything else. More useful, more complex, requires a stateful collector.

**Rate-based:** always sample N traces per second, regardless of volume. Gives good coverage at low traffic, doesn't overwhelm at high traffic.

---

## Tracing + Logs + Metrics Together

The power of observability comes from connecting the three:

1. **Alert fires** on error rate metric
2. **Dashboard** shows which endpoint is failing and from which service
3. **Trace** shows the specific request paths that failed and where they failed
4. **Logs** filtered by `trace_id` show the exact error message, stack trace, and context for that specific request

This requires:
- Logs include `trace_id` and `span_id` in every line
- Metrics have `service` and `endpoint` labels
- Your observability platform links between them (Grafana with Loki + Tempo + Prometheus does this natively)
