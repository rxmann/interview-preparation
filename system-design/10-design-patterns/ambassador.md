# Design Pattern: Ambassador

> Part of the [System Design](../index.md) series.

---

## What It Is

The Ambassador pattern places a proxy process alongside the application to handle outbound communication on its behalf. The app calls `localhost`; the ambassador handles retries, circuit breaking, authentication, service discovery, and protocol translation to the actual upstream.

It's a specialization of the [Sidecar pattern](sidecar.md) — same co-located deployment, but focused specifically on outbound (egress) traffic rather than general cross-cutting concerns.

---

## Motivation

An application that calls external services or downstream APIs needs to handle:
- Retry logic with backoff
- Circuit breaking to avoid cascading failures
- mTLS or API key injection
- Load balancing across multiple upstream instances
- Timeouts
- Observability (metrics, traces for outbound calls)

Building this into every service means duplicating logic and coupling the app to networking concerns. The ambassador externalizes it.

---

## How It Works

```
[App] ──→ localhost:5000 ──→ [Ambassador Proxy] ──→ external service / downstream API
                                   │
                              handles:
                              - retry + backoff
                              - circuit breaker
                              - auth headers
                              - load balancing
                              - timeout enforcement
```

The app is configured to send requests to `localhost:5000` (or similar). The ambassador receives them and forwards to the real upstream, applying all the outbound policies. From the app's perspective, it's just making a local call.

---

## Ambassador vs Sidecar vs API Gateway

| | Ambassador | Sidecar (mesh proxy) | API Gateway |
|---|---|---|---|
| Scope | Outbound (egress) calls | All traffic (ingress + egress) | Inbound (ingress) only |
| Per service | Yes (co-located) | Yes (co-located) | No (shared, centralized) |
| Use case | Simplify outbound calls for one app | Full mesh policies for all services | Edge routing, auth, rate limiting |

The ambassador is narrower than a full service mesh proxy. If you're already running Istio or Linkerd, the mesh proxy covers the same ground. The ambassador pattern is useful when you want outbound proxy behavior without the full overhead of a mesh.

---

## Real-World Example: Envoy as Ambassador

Envoy (the proxy used by Istio, AWS App Mesh, and others) is commonly used as a standalone ambassador. Configure Envoy to:
- Listen on `localhost:5000`
- Forward to `payment-service:443`
- Retry on 503 (up to 3 times with exponential backoff)
- Circuit break after 5 consecutive failures
- Inject the service's mTLS certificate for the upstream call

The payment client library in your app just does `POST http://localhost:5000/charge`. All the networking complexity lives in the Envoy config, managed by the platform team.

---

## When to Use

- Application needs to call external or internal services but shouldn't be responsible for retry/circuit-breaker logic
- Multiple apps in different languages all call the same upstream — the ambassador standardizes behavior without per-language library implementations
- You need to rotate credentials or certificates for outbound calls without redeploying the app

## When Not to Use

- You're already running a service mesh (the mesh proxy handles this)
- The overhead of an extra process per service isn't justified for the number of services
- Simple use cases where a client library in the app is sufficient and consistent across the team
