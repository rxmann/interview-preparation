# System Design: Health Checks

> Part of the [System Design](../index.md) series.

---

## What Health Checks Do

A health check is an endpoint that reports whether a service instance is capable of handling requests. Load balancers, orchestrators (Kubernetes), and service meshes poll health check endpoints and route traffic only to healthy instances.

Without health checks: a crashed or stuck process continues to receive traffic. Requests fail. The load balancer has no way to know.

With health checks: a failed or degraded instance is taken out of rotation automatically. Traffic goes to healthy instances while the bad one is restarted or investigated.

---

## Three Types of Probes (Kubernetes Model)

### Liveness Probe

"Is this process still alive and not deadlocked?"

If it fails: Kubernetes kills and restarts the container. Use for detecting stuck processes — infinite loops, deadlocks, memory corruption that makes the process non-functional but not crashed.

**Don't check dependencies** (database, downstream services) in a liveness probe. If the database is down, you don't want to restart every instance of your service — that makes the problem worse. The service is alive; the database is not.

```
GET /healthz → 200 OK (always, as long as the process is running and not stuck)
```

### Readiness Probe

"Is this instance ready to receive traffic right now?"

If it fails: Kubernetes removes the Pod from Service endpoints. Traffic stops routing to it, but the container is NOT restarted. Use for:
- Startup: the app needs 10 seconds to warm up caches before it can serve traffic
- Temporary unavailability: the app is draining in-flight requests before shutdown
- Dependency unavailable: the database is down — take the instance out of rotation until it recovers

```
GET /ready → 200 OK (if db connection pool healthy, caches warmed, etc.)
           → 503 Service Unavailable (if not ready)
```

### Startup Probe

"Has the application finished starting up?"

Prevents liveness probe from killing a slow-starting app. The startup probe runs until it succeeds; only then do liveness and readiness probes start running. Use for apps that take > 30 seconds to initialize (JVM warmup, loading large models).

---

## Health Check Endpoint Design

**Shallow health check (`/healthz` — liveness):**
- Returns 200 if the process is alive
- No external checks
- Fast (< 5ms)

**Deep health check (`/ready` — readiness):**
- Checks critical dependencies: can we reach the database? Is the connection pool available? Are internal caches initialized?
- Returns 200 if ready, 503 if not
- Moderate latency (checks but doesn't do heavy work)

**Detailed health check (`/health/detail` — monitoring only, not for load balancers):**
- Checks all dependencies with status and latency for each
- JSON body with per-dependency status
- Called by monitoring dashboards, not traffic routing

```json
{
  "status": "degraded",
  "timestamp": "2024-01-15T14:23:01Z",
  "checks": {
    "database": { "status": "ok", "latency_ms": 3 },
    "redis": { "status": "ok", "latency_ms": 1 },
    "stripe_api": { "status": "degraded", "latency_ms": 2300, "error": "timeout" },
    "disk": { "status": "ok", "free_gb": 42 }
  }
}
```

**Never expose sensitive information** in health check responses — no credentials, no internal architecture details. Health endpoints are often publicly accessible.

---

## Health Check in Load Balancers

AWS ALB health check configuration:
```
Path: /healthz
Port: 8080
Protocol: HTTP
Healthy threshold: 2 consecutive successes → healthy
Unhealthy threshold: 3 consecutive failures → unhealthy
Interval: 30 seconds
Timeout: 5 seconds
```

An instance is taken out of rotation after 3 consecutive failures (90 seconds). If you need faster detection, decrease the interval and threshold — but watch for false positives from momentary latency spikes.

---

## Graceful Shutdown and Readiness

On SIGTERM (Kubernetes stopping a Pod):
1. Readiness probe starts failing → Pod removed from Service endpoints (traffic drains)
2. App finishes in-flight requests (up to `terminationGracePeriodSeconds`, default 30s)
3. App exits cleanly
4. Pod is deleted

This requires:
- The readiness probe to respond unhealthy immediately on SIGTERM
- The app to handle SIGTERM and start graceful drain (stop accepting new requests, finish current ones)
- `terminationGracePeriodSeconds` long enough for the slowest expected request to complete

```python
import signal, sys

shutdown = False

def handle_sigterm(sig, frame):
    global shutdown
    shutdown = True  # readiness probe returns 503 from now on

signal.signal(signal.SIGTERM, handle_sigterm)

@app.get("/ready")
def ready():
    if shutdown:
        return Response(status_code=503)
    return {"status": "ok"}
```
