# System Design: Disaster Recovery

> Part of the [System Design](../index.md) series.

---

## What Disaster Recovery Covers

Disaster recovery (DR) is the plan and infrastructure for restoring service after a major failure — not the occasional server crash (handled by auto-scaling and health checks), but events that take out an entire availability zone, region, or datacenter:

- AZ outage (power failure, cooling failure)
- Region-wide outage (AWS us-east-1 had a major outage in Dec 2021)
- Data corruption (a bad deploy writes garbage to the database)
- Accidental deletion (someone runs `DROP TABLE orders`)
- Ransomware

DR is distinct from high availability (HA). HA handles component-level failures transparently. DR handles catastrophic failures that overwhelm HA mechanisms.

---

## The Four DR Strategies (AWS Pyramid)

Listed from cheapest/slowest to most expensive/fastest:

### 1. Backup & Restore (Cold DR)

**What it is:** Regular backups to S3 or another durable store. Recovery means spinning up new infrastructure and restoring from backup.

**RPO:** hours (time since last backup)
**RTO:** hours (restore, configure, validate, cut over)
**Cost:** very low — only pay for backup storage

**Use when:** non-critical systems, development environments, systems where multi-hour downtime is acceptable.

**Implementation:** daily RDS snapshots to S3, database exports, infrastructure defined in code (IaC) so it can be recreated quickly.

### 2. Pilot Light

**What it is:** A minimal version of the production environment running in the DR region. Core data infrastructure (databases) is replicated continuously. Application servers are not running — they're defined in IaC and can be launched quickly.

**RPO:** minutes (continuous replication lag)
**RTO:** 30 minutes to a few hours (launch and configure app servers, DNS cutover)
**Cost:** low — only database instance and storage running in DR region

**Use when:** moderate criticality; can tolerate 30+ minutes of downtime; data must not be lost.

**Implementation:** RDS cross-region read replica (promoted on failover), Route 53 health check with DNS failover, app servers launched from AMIs via CloudFormation on declaration.

### 3. Warm Standby

**What it is:** A scaled-down but fully functional version of production running in the DR region. App servers are running (at reduced capacity). On failover, scale them up to handle full load.

**RPO:** seconds to minutes
**RTO:** minutes (scale up, DNS switch)
**Cost:** medium — running instances in DR region, just smaller than production

**Use when:** RTO must be under 15 minutes; partial traffic could be handled immediately.

**Implementation:** RDS Multi-Region replica promoted on failover; small ECS service or ASG in DR region scaled up on failover; Route 53 weighted routing (99% primary, 1% DR in normal operation for validation).

### 4. Active-Active (Multi-Site)

**What it is:** Both regions serve live traffic simultaneously. If one region fails, traffic shifts to the other with no manual intervention.

**RPO:** 0 (zero data loss if writes are synchronous) or seconds (if async)
**RTO:** seconds (DNS or load balancer cutover)
**Cost:** 2× infrastructure — full production capacity in each region

**Use when:** zero downtime tolerance, global user base requiring low latency, financial or healthcare systems.

**Implementation:** Aurora Global Database (sub-second cross-region replication), Route 53 latency or geolocation routing, stateless app tier, session state in a globally replicated store. Conflicts in write-write scenarios require resolution strategy.

---

## DR Strategy Comparison

| Strategy | RPO | RTO | Cost |
|---|---|---|---|
| Backup & Restore | Hours | Hours | $ |
| Pilot Light | Minutes | 30min–2h | $$ |
| Warm Standby | Seconds | Minutes | $$$ |
| Active-Active | 0–seconds | Seconds | $$$$ |

---

## Data Corruption and Accidental Deletion

Regional failover doesn't help if the data itself is corrupt — the corruption replicates to the standby. These scenarios require a different mechanism:

**Point-in-time recovery (PITR):** restore the database to any point in the past within the retention window (up to 35 days for RDS). The database applies WAL logs from the last snapshot to reach the target timestamp. See [pitr.md](pitr.md).

**Soft deletes:** instead of actually deleting records, mark them as `deleted = true`. A "deleted" record can be undeleted. Add a time-delayed hard delete job for compliance.

**Object versioning (S3):** S3 versioning keeps every version of every object. An accidental overwrite or delete can be undone by restoring the previous version. Enable versioning on buckets containing important data.

**Database backups to immutable storage:** enable S3 Object Lock (WORM — write once, read many) on backup buckets. Even an admin with full permissions cannot delete backups within the lock period. Protects against ransomware and insider threat.

---

## DR Runbook

A DR runbook is a documented, tested procedure for each failure scenario:

1. **Detection:** how is the failure detected? (CloudWatch alarm, PagerDuty, customer report)
2. **Decision:** what threshold triggers DR activation? (AZ down > 5 min → warm standby; region down → active failover)
3. **Execution:** step-by-step commands and UI actions. Automated where possible.
4. **Validation:** how do you confirm recovery is complete? (synthetic transaction, smoke test suite)
5. **Communication:** who to notify, what to say, when to update status page

**Test it:** a runbook that's never been executed will fail in the actual incident. Run DR drills quarterly. See [rpo-rto.md](rpo-rto.md) for testing guidance.
