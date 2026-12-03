# System Design: Multi-AZ vs Multi-Region

> Part of the [System Design](../index.md) series.

---

## Availability Zones

An **Availability Zone (AZ)** is a physically separate datacenter (or cluster of datacenters) within a region, with independent power, cooling, and networking. AZs within a region are connected by high-bandwidth, low-latency links (~1–2ms).

A **Region** is a geographic area (us-east-1, eu-west-1, ap-southeast-1) containing multiple AZs (typically 3). Regions are isolated from each other — a failure in us-east-1 does not affect eu-west-1.

```
us-east-1 (Region)
├── us-east-1a (AZ)
├── us-east-1b (AZ)
└── us-east-1c (AZ)
```

---

## Multi-AZ (High Availability)

Distribute resources across multiple AZs within one region. Protects against: power outage, cooling failure, network issue, or hardware failure in one AZ.

**When one AZ fails:** the load balancer stops routing to that AZ, the remaining AZs absorb the traffic. If databases are in the failed AZ, the standby in another AZ is promoted.

**Latency between AZs:** ~1–2ms. Fast enough for synchronous replication without significant write latency impact.

**Cost:** minimal — you pay for resources in each AZ but intra-region traffic between AZs is cheap (or free for most AWS services within the same region).

### Multi-AZ in Practice

**Application tier:** ELB + ECS or ASG with tasks/instances spread across all AZs. If AZ-a fails, tasks in AZ-b and AZ-c handle all traffic. Use `AZRebalancing` to automatically maintain even distribution.

**Database:** RDS Multi-AZ — synchronous standby in a second AZ. Failover is automatic (~60s). Aurora Multi-AZ — 6 copies of data across 3 AZs (2 per AZ); survives losing an entire AZ without failover.

**Cache:** ElastiCache with Multi-AZ replication group — primary in one AZ, replicas in others. Automatic failover on primary failure.

**Object storage:** S3 replicates across a minimum of 3 AZs by default. Single AZ S3 (S3 One Zone-IA) exists but is explicitly single-AZ (cheaper, less durable).

---

## Multi-Region

Distribute resources across multiple regions. Protects against: regional outage, compliance/data residency requirements, latency for globally distributed users.

**When one region fails:** DNS routes traffic to the other region. Requires a full copy of the system (compute + data) in each region. The data layer is the hard part — replication across regions adds latency.

**Latency between regions:** 50–300ms depending on distance. Synchronous cross-region replication significantly impacts write latency. Usually async.

**Cost:** high — you're running a second full production environment and paying for cross-region data transfer.

### When Multi-Region Is Worth It

- **Regulatory compliance:** GDPR requires EU user data to stay in the EU. US users hit us-east-1; EU users hit eu-west-1.
- **Latency for global users:** a Singapore user hitting a US-only service experiences 150–200ms of network latency just for the first hop. A Singapore region brings that to <10ms.
- **True DR target:** regional outage protection for critical systems.

### Multi-Region Data Replication

**Active-passive:** one region serves all writes. The other region is a read replica / warm standby. Failover is manual or automated.

**Active-active:** both regions accept reads and writes. Writes in each region replicate to the other. Conflict resolution required for concurrent writes to the same record.

**Aurora Global Database:** sub-second cross-region replication. Primary region handles writes; secondary regions handle reads. Failover to secondary is achievable in < 1 minute.

**DynamoDB Global Tables:** multi-region, multi-active. Writes in any region replicate to all others. Last-Write-Wins conflict resolution (timestamp-based).

---

## Choosing Between Them

| | Multi-AZ | Multi-Region |
|---|---|---|
| Protects against | Single AZ failure | Regional failure |
| Failover speed | Automatic, ~60s | Minutes (auto) or hours (manual) |
| Data loss | Near-zero (synchronous) | Seconds to minutes (async lag) |
| Latency impact | Minimal (1–2ms) | Significant (50–300ms for sync writes) |
| Cost | Low | High |
| Complexity | Low | High |

**Default for production:** Multi-AZ within a primary region. This handles the vast majority of infrastructure failures.

**Add multi-region when:** you have users in multiple continents (latency), regulatory requirements, or the system's criticality justifies the cost and complexity of a full DR region.

---

## Common Architecture

```mermaid
graph TB
    subgraph us-east-1
        ALB1[ALB] --> App1a[App - AZ-a]
        ALB1 --> App1b[App - AZ-b]
        App1a & App1b --> DB1[(Aurora Primary)]
        DB1 -.->|sync| DB1s[(Aurora Standby - AZ-b)]
    end

    subgraph eu-west-1
        ALB2[ALB] --> App2a[App - AZ-a]
        App2a --> DB2[(Aurora Global Secondary)]
    end

    DB1 -.->|async ~100ms| DB2
    R53[Route 53] -->|primary| ALB1
    R53 -.->|failover| ALB2
```

Normal operation: all writes to us-east-1 Aurora; eu-west-1 handles reads for EU users. On us-east-1 failure: Route 53 health check flips to eu-west-1; Aurora Global Database promotes the secondary; RPO = replication lag at time of failure (~1–2s typically).
