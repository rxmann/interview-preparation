# System Design: Metrics

> Part of the [System Design](../index.md) series.

---

## What Metrics Are

Metrics are numeric measurements sampled over time. They answer "how much?" and "how fast?" — request rate, error rate, latency, CPU usage, queue depth, cache hit ratio.

Metrics are cheap to store (a number and a timestamp), fast to query, and easy to alert on. They're the first signal you look at when something goes wrong. Logs tell you what happened; metrics tell you that something is happening right now.

---

## Metric Types

**Counter:** monotonically increasing. Resets to 0 on restart. Used for things that only go up: total requests, total errors, bytes sent.

```
http_requests_total{method="POST", status="200"} 4523
http_requests_total{method="POST", status="500"} 12
```

Query: rate of increase over a window. `rate(http_requests_total[5m])` = requests per second.

**Gauge:** a value that goes up and down. Current state: active connections, memory used, queue depth, temperature.

```
active_connections 234
queue_depth{queue="orders"} 1842
```

**Histogram:** distribution of values. Records observations in configurable buckets. Used for latency — you care about the shape of the distribution, not just the average.

```
http_request_duration_seconds_bucket{le="0.1"} 2400   # requests ≤ 100ms
http_request_duration_seconds_bucket{le="0.5"} 3100   # requests ≤ 500ms
http_request_duration_seconds_bucket{le="1.0"} 3200   # requests ≤ 1s
http_request_duration_seconds_bucket{le="+Inf"} 3215  # all requests
http_request_duration_seconds_sum 1823.4              # total latency
http_request_duration_seconds_count 3215              # total requests
```

From histograms you can compute percentiles: p50, p95, p99. The p99 latency tells you what your worst 1% of users experience — far more meaningful than average latency.

---

## The Four Golden Signals (Google SRE)

For any service, instrument these four:

| Signal | Metric | Why |
|---|---|---|
| **Latency** | p50, p95, p99 request duration | Distinguish slow success from slow errors |
| **Traffic** | Requests per second | Baseline for capacity, denominator for error rate |
| **Errors** | Error rate (5xx / total) | Direct user impact |
| **Saturation** | CPU %, memory %, queue depth, connection pool usage | Leading indicator before things break |

Alert on these four before anything else.

---

## RED and USE Methods

**RED (for services):** Rate, Errors, Duration — same as golden signals, simplified for request-driven services.

**USE (for resources):** Utilization, Saturation, Errors — for infrastructure components (CPU, disks, network).

| Method | For | Metrics |
|---|---|---|
| RED | Services (APIs, microservices) | Requests/sec, Error rate, Duration (latency) |
| USE | Resources (CPU, memory, disk, network) | Utilization %, Saturation (queue length), Errors |

---

## Labels / Dimensions

Metrics have labels (Prometheus) or dimensions (CloudWatch) that allow slicing. `http_requests_total{service="order-api", method="POST", status="500"}` can be filtered and grouped by any label.

**Label cardinality:** every unique combination of label values creates a new time series. Labels with high cardinality (user IDs, order IDs, request IDs) will explode your metric storage. Labels should be low-cardinality: service, endpoint, status code, region, environment.

---

## Prometheus + Grafana

The standard open-source metrics stack:

**Prometheus:** scrapes `/metrics` endpoints from services at regular intervals (pull model). Stores time series. PromQL is the query language.

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'order-service'
    static_configs:
      - targets: ['order-service:8080']
    scrape_interval: 15s
```

**PromQL examples:**
```promql
# Error rate over last 5 minutes
rate(http_requests_total{status=~"5.."}[5m])
  / rate(http_requests_total[5m])

# p99 latency
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# Active connections above threshold
active_connections > 1000
```

**Grafana:** visualizes Prometheus (and other) data sources. Dashboards, panels, alerting.

**AWS:** CloudWatch Metrics — same concepts, proprietary. CloudWatch + Grafana is a common combination.

---

## Metric Cardinality and Cost

Cloud metrics pricing is usually per metric-dimension combination. At large scale:
- Avoid per-request or per-user dimensions in metrics (use logs for that detail)
- Aggregate in the app before emitting (histogram buckets, not raw values)
- Use recording rules in Prometheus to pre-aggregate expensive queries

A 10,000-node cluster emitting 1,000 unique metric series each = 10M time series. At $0.30/series/month, that's $3M/month. Cardinality management is a real operational concern at scale.
