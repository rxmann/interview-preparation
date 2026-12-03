# System Design: Error Budgets

> Part of the [System Design](../index.md) series.

---

## What an Error Budget Is

An error budget is the allowed amount of unreliability in a service over a time window, derived from the SLO.

If your SLO is 99.9% availability over 30 days:
- **Budget:** 100% - 99.9% = 0.1% of requests can fail
- **In time:** 0.1% × 30 days × 24 hours × 60 minutes = **43.2 minutes** of downtime per month

The error budget is a resource. You can spend it on risky deployments, experiments, or infrastructure changes. When it runs out, the expectation is that you stop risky work and focus on reliability until the window resets.

---

## Why Error Budgets Work

Without error budgets, reliability is a constant negotiation:
- Engineering: "we need to ship faster"
- SRE/Ops: "every deploy risks an outage"

Both are correct. The error budget quantifies the tradeoff. If the budget is healthy (lots of budget remaining), the team can ship aggressively. If the budget is depleted, shipping slows down — not because someone said so, but because the math says the system can't absorb more risk this month.

This makes reliability a data-driven business decision rather than an opinion war.

---

## Calculating Remaining Budget

```
Window: 30 days = 2,592,000 seconds
SLO: 99.9% availability
Budget: 0.1% = 2,592 seconds of allowed downtime

Incidents this month:
- Deploy on the 5th: 8 minutes of elevated errors = 480s
- Database failover on the 12th: 90 seconds = 90s
- Cascading failure on the 20th: 25 minutes = 1,500s

Total consumed: 480 + 90 + 1,500 = 2,070 seconds
Remaining: 2,592 - 2,070 = 522 seconds (8.7 minutes)

Budget remaining: 522 / 2592 = 20%
```

With 20% remaining for the last 10 days of the month: deploy conservatively. Avoid high-risk changes. No schema migrations this week.

---

## Error Budget Policy

A formal document agreed between engineering and SRE/product that defines what happens at different budget states:

| Budget remaining | Policy |
|---|---|
| > 50% | Full deployment velocity, experiments OK |
| 25–50% | Normal velocity, avoid high-risk changes |
| 10–25% | Slow down, review all deploys with SRE |
| < 10% | Feature freeze, focus on reliability work only |
| 0% (exhausted) | Only critical bug fixes, postmortem required |

The policy removes subjectivity. It's not the SRE's opinion that you should slow down — it's the agreed policy triggered by the budget state.

---

## Burn Rate

Burn rate measures how fast you're consuming the error budget relative to the SLO rate.

**Burn rate = 1:** consuming the budget at exactly the SLO rate — you'll exhaust it at the end of the window.
**Burn rate = 2:** consuming twice as fast — you'll exhaust it halfway through the window.
**Burn rate = 14.4:** you'll exhaust the entire month's budget in 50 hours.

Burn rate is used for alerting. See [alerting.md](alerting.md) for the burn rate alert formula.

```
Burn rate = (error rate now) / (1 - SLO target)

Example: SLO = 99.9%, current error rate = 1%
Burn rate = 0.01 / 0.001 = 10x

At burn rate 10x, the monthly budget is exhausted in 3 days (30 / 10).
```

---

## Multi-Window Burn Rate Alerts

Google SRE recommends alerting on burn rate at two window sizes:

| Alert | Window | Burn rate | Purpose |
|---|---|---|---|
| Fast burn (page now) | 1 hour | ≥ 14.4x | Catching rapid exhaustion |
| Slow burn (ticket) | 6 hours | ≥ 6x | Catching sustained degradation |

A short window + high burn rate catches incidents that would exhaust the budget quickly. A longer window + lower burn rate catches sustained-but-moderate degradation that the short window might miss.

---

## Error Budget as a Team Tool

**Postmortems:** when the budget is exhausted (or nearly so), a postmortem is required. The budget exhaustion is the trigger, not the specific incident. This surfaces systemic reliability issues.

**Reliability roadmap:** teams with chronically depleted error budgets have a data-driven case for investing in reliability infrastructure. "We've been in budget-exhausted state for 3 of the last 6 months" is a compelling argument for a reliability sprint.

**Shared ownership:** engineering and SRE share the same budget. SRE wants the team to ship. Engineering wants reliability. The error budget aligns incentives — everyone wants to maximize the remaining budget, which means shipping reliably, not slowly.
