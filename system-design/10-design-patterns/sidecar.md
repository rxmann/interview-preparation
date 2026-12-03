# Design Pattern: Sidecar

> Part of the [System Design](../index.md) series.

---

## What It Is

The Sidecar pattern deploys a helper process alongside the main application container in the same Pod (or on the same host). The sidecar handles cross-cutting concerns — logging, metrics, service mesh proxying, secrets injection — without modifying the application code.

The name: a sidecar attached to a motorcycle shares its resources (the host) but is a distinct vehicle with its own purpose.

---

## Why It Exists

Cross-cutting concerns (observability, security, networking) are needed by every service. The options:
1. **Build them into every service** — duplicated across teams, different implementations, library version drift
2. **Shared library** — still requires every service to import and configure it; language-specific; rollouts require redeployment of every service
3. **Sidecar** — deployed alongside every service, centrally managed, language-agnostic, updated independently

A sidecar runs in the same network namespace as the application container (same Pod in Kubernetes). It can intercept traffic, read the same filesystem, and share environment variables.

---

## Common Uses

### Service Mesh Proxy (Envoy / Linkerd)

Istio and Linkerd inject a proxy sidecar into every Pod automatically. The proxy intercepts all inbound and outbound traffic.

The app talks to `localhost:8080`; the sidecar intercepts, applies mTLS, retries, circuit breaking, rate limiting, and routes to the destination. The app knows nothing about any of this.

```
[App Container] ←→ [Envoy Sidecar] ←→ network ←→ [Envoy Sidecar] ←→ [Other App]
     :8080 (local)        :15001 (intercept)
```

**What the mesh sidecar provides without changing app code:**
- mTLS between services (zero-trust networking)
- Distributed tracing header propagation
- Circuit breaking and retries
- Traffic splitting (canary deployments)
- Traffic observability (Prometheus metrics, Jaeger traces)

### Log Shipping

The app writes logs to `stdout` or a shared volume. The sidecar (Fluentd, Fluent Bit) tails the logs and ships them to Elasticsearch, CloudWatch, or Datadog. The app has no SDK dependency on the logging backend.

### Secrets Injection

The app starts with no credentials. A secrets sidecar (Vault Agent) authenticates to Vault, fetches secrets, and writes them to a shared volume as files. The app reads from the filesystem. No secrets in environment variables. Automatic rotation: the sidecar refreshes the secret and updates the file without restarting the app.

### Configuration Sync

A sidecar watches a config store (AWS AppConfig, Consul) and writes updated config files to a shared volume. The app hot-reloads config from the filesystem.

---

## Tradeoffs

| | Pro | Con |
|---|---|---|
| Language agnostic | Works with any stack | Additional process per Pod |
| Independent updates | Update the sidecar without touching the app | Latency for traffic interception |
| Separation of concerns | App code stays clean | More complex local dev setup |
| Centrally managed | Platform team controls the sidecar | Resource overhead (CPU, memory per sidecar) |

**Latency:** a service mesh proxy sidecar adds ~1ms per hop. For latency-critical paths, this matters. For most microservices, it's acceptable.

**Resource overhead:** each sidecar consumes CPU and memory. At large scale (thousands of Pods), this adds up. Linkerd's proxy is intentionally minimal (~10MB RAM). Envoy is more capable but heavier.

---

## In Kubernetes

Kubernetes 1.28+ has native sidecar container support (declared as `initContainers` with `restartPolicy: Always`). Previously, sidecars were regular containers — the ordering and lifecycle management was manual. The native support ensures the sidecar starts before and outlives the main container.

Istio and Linkerd inject sidecars via a mutating admission webhook — you don't declare them in your Deployment YAML; the platform adds them automatically when Pods are created in labeled namespaces.
