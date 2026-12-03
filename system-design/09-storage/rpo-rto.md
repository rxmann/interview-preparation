# System Design: RPO vs RTO

> Part of the [System Design](../index.md) series.

---

## The Two Recovery Metrics

**RPO (Recovery Point Objective):** the maximum amount of data loss acceptable, measured in time. "If a failure happens right now, how old can the data be when we recover?"

**RTO (Recovery Time Objective):** the maximum amount of time the system can be down before recovery must be complete. "How long can the business tolerate downtime?"

These are business requirements, not technical ones. They come from stakeholders and must be defined before choosing a DR strategy — the right architecture depends entirely on how much data loss and downtime are acceptable.

---

## Examples

| Scenario | RPO | RTO | Meaning |
|---|---|---|---|
| Payment processing | 0 (zero data loss) | < 1 minute | No transactions can be lost; near-instant failover |
| E-commerce orders | 1 minute | 5 minutes | Lose at most 1 minute of orders; recover in 5 minutes |
| Internal reporting | 24 hours | 4 hours | Daily backup is fine; can be down for half a business day |
| Cold archive | 1 week | 48 hours | Weekly backup; long recovery acceptable |

---

## How RPO and RTO Drive Architecture

### RPO → Data Replication Strategy

**RPO = 0 (zero data loss):**
- Synchronous replication — every write is confirmed on at least two nodes before ack to client
- Multi-AZ databases (Aurora Multi-AZ, RDS Multi-AZ) — synchronous standby in another AZ
- Expensive: write latency increases by one network round-trip to the standby

**RPO = seconds to minutes:**
- Asynchronous replication — primary acks the write, replicates in the background
- Replication lag = RPO. Under normal conditions, lag is seconds. Under load, it can grow.

**RPO = hours:**
- Regular snapshots or backups — hourly EBS snapshots, WAL archiving to S3
- Simpler, cheaper, but you lose all data since the last snapshot on failure

### RTO → Recovery Automation

**RTO < 1 minute:**
- Automated failover — health checks detect failure, promote standby, DNS update
- No manual steps. Aurora Multi-AZ failover typically completes in 30–60 seconds.

**RTO < 15 minutes:**
- Automated restore from snapshot + DNS update — a new instance launched from the latest snapshot
- Requires a runbook that executes automatically (CloudFormation, scripted restore)

**RTO < 4 hours:**
- Manual restore with documented runbook
- Restore from backup, reconfigure, test, cut over

**RTO = days:**
- Bare-metal or complex multi-step recovery
- Cold DR — a minimal standby environment that takes significant time to bring up

---

## The RPO-RTO Cost Tradeoff

```
RPO/RTO → Cost:

Zero RPO + 1min RTO:   Active-active multi-region (expensive)
Zero RPO + 5min RTO:   Multi-AZ synchronous standby
Minutes RPO + 15min:   Async replication + automated failover
Hours RPO + hours RTO: Snapshots + scripted restore
Days RPO + days RTO:   Tape backup (not recommended)
```

Tighten either metric and cost increases. Achieving RPO=0 requires synchronous replication which adds latency to every write. Achieving RTO<1min requires a hot standby running 24/7.

**Most production systems:** RPO of seconds to minutes (async replication to Multi-AZ), RTO of minutes (automated failover). True RPO=0 / RTO<1min is reserved for systems where outage cost exceeds standby infrastructure cost.

---

## Testing RPO and RTO

Defining RPO/RTO without testing is wishful thinking. A DR plan that's never been executed will not work when it's needed.

**Chaos engineering (GameDay):** regularly simulate failures in a controlled way. AWS runs "game days" where they deliberately fail services to validate that recovery mechanisms work and that actual RTO matches the target.

**Recovery drills:** restore from backup to a test environment quarterly. Measure the actual time. Update the runbook. Identify gaps (the backup was corrupt, the IAM role doesn't have restore permissions, DNS TTL was 3600 and failover took 60 minutes instead of 1).

**The measure-commit pattern:** measure your actual RPO/RTO from drills, then commit to the number you can actually achieve — not an aspirational target.
