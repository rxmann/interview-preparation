# Design Pattern: Strangler Fig

> Part of the [System Design](../index.md) series.

---

## What It Is

The Strangler Fig pattern incrementally migrates a monolith to microservices (or rewrites any legacy system) by routing traffic to a new implementation one piece at a time, until the old system is fully replaced and can be removed.

The name comes from the strangler fig tree, which grows around a host tree, eventually replacing it as the host dies.

**The alternative — a "big bang" rewrite** — rewrites the entire system at once and deploys it on a fixed date. This almost always fails: the rewrite takes longer than estimated, the new system lacks feature parity, and the team has no way to validate behavior in production until launch day.

---

## How It Works

```mermaid
sequenceDiagram
    participant Client
    participant Facade as API Gateway / Facade
    participant New as New Service
    participant Legacy as Legacy Monolith

    Note over Facade: Phase 1: all traffic to legacy
    Client->>Facade: request
    Facade->>Legacy: forward all
    Legacy-->>Client: response

    Note over Facade: Phase 2: some routes migrated
    Client->>Facade: GET /users
    Facade->>New: forward to new service
    New-->>Client: response
    Client->>Facade: POST /orders
    Facade->>Legacy: not yet migrated
    Legacy-->>Client: response

    Note over Facade: Phase 3: legacy retired
    Client->>Facade: any request
    Facade->>New: all routes migrated
    New-->>Client: response
```

1. **Place a facade** in front of the legacy system. An API gateway, reverse proxy (nginx), or thin routing layer. All traffic flows through it.
2. **Extract one capability at a time.** Pick a bounded context, build it as a new service, wire it to the facade.
3. **Route that slice to the new service.** The facade sends matching requests to the new service, everything else still goes to the legacy.
4. **Validate in production.** Shadow traffic, canary releases, A/B comparisons. Fix discrepancies.
5. **Repeat** until all capabilities are migrated.
6. **Retire the legacy.** Delete it. The facade stays (or becomes a permanent API gateway).

---

## Key Decisions

**What to migrate first:** start with capabilities that are least coupled to the rest of the monolith. A self-contained feature with clear inputs/outputs is easiest. Avoid starting with the most complex, most central part of the system.

**Data migration:** the hardest part. While migrating, both systems may need to read and write the same data. Options:
- **Shared database** (pragmatic, creates coupling): both old and new code write to the same DB during transition
- **Dual writes**: new service writes to its own store; a sync process keeps legacy DB in sync
- **Strangler + event sourcing**: new service replays events from the old system to seed its own store

**Traffic routing:** the facade can route by URL path, headers, feature flags, or user cohort. Feature flags let you migrate 1% of traffic to the new service and ramp up gradually.

---

## When to Use

- Migrating a monolith to microservices without stopping feature development
- Replacing a legacy system that cannot be safely rewritten all at once
- Migrating between cloud providers or database technologies

## When Not to Use

- Small systems where a full rewrite is straightforward
- When the legacy system cannot be put behind a facade (embedded systems, tight hardware coupling)
- When the team doesn't have the discipline to actually retire the legacy (strangler patterns that never complete leave you running two systems forever)
