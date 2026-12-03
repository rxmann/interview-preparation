# System Design: Alerting

> Part of the [System Design](../index.md) series.

---

## What Makes a Good Alert

An alert should fire when a human needs to do something right now. Everything else is noise.

**Alert on symptoms, not causes.** Alert on "users are experiencing errors" (HTTP 5xx rate > 1%), not "CPU is at 80%". High CPU might not impact users; a 1% error rate always does. Cause-based alerts fire too often for things that don't matter and miss the cases where a different cause produces the same symptom.

**Every alert should have:**
1. A clear description of what is wrong (the symptom)
2. A runbook link (what to investigate, what to do)
3. Severity (page someone now vs. create a ticket for tomorrow)
4. Known context (what dashboard to check, which service is likely involved)

---

## Alert Severity Tiers

| Tier | Response | Example |
|---|---|---|
| P0 / Critical | Wake someone up now | Error rate > 5%, service down, data loss |
| P1 / High | Respond within 15 minutes | Latency degraded, error rate elevated (< 5%) |
| P2 / Medium | Respond during business hours | Elevated queue depth, slow non-critical path |
| P3 / Low | Create a ticket | Approaching a threshold, minor degradation |

**Avoid P0 for things that resolve themselves.** Alert fatigue is the biggest killer of on-call effectiveness. If the team learns to ignore pages because half of them are transient, they'll ignore a real P0 too.

---

## Common Alerts (The Four Golden Signals)

See [metrics.md](metrics.md) for the golden signals. Translate them to alerts:

**Error rate:**
```yaml
# Prometheus alerting rule
- alert: HighErrorRate
  expr: |
    rate(http_requests_total{status=~"5.."}[5m])
    / rate(http_requests_total[5m]) > 0.01
  for: 2m  # must be true for 2 minutes (avoid transient spikes)
  labels:
    severity: critical
  annotations:
    summary: "Error rate {{ $value | humanizePercentage }} on {{ $labels.service }}"
    runbook: "https://wiki/runbooks/high-error-rate"
```

**Latency:**
```yaml
- alert: HighP99Latency
  expr: |
    histogram_quantile(0.99,
      rate(http_request_duration_seconds_bucket[5m])
    ) > 1.0
  for: 5m
  labels:
    severity: high
```

**Saturation:**
```yaml
- alert: QueueDepthHigh
  expr: sqs_queue_depth{queue="orders"} > 10000
  for: 10m
  labels:
    severity: high
  annotations:
    summary: "Order queue depth {{ $value }} — consumers may be falling behind"
```

---

## Alert Routing and Escalation

**PagerDuty / OpsGenie:** receives alerts, routes to the on-call engineer based on a schedule, escalates if unacknowledged.

Routing: not every alert should go to the same team. Alert on payment failures → payments team. Alert on database saturation → platform team. Configure routing by label.

**Escalation policy:**
1. Alert fires → on-call engineer paged
2. If unacknowledged in 10 minutes → backup on-call paged
3. If unacknowledged in 20 minutes → manager paged

**Silencing and inhibition:** during a known incident or maintenance window, silence related alerts so the on-call isn't flooded with downstream symptoms of one root cause. If the database is known-down, suppress all alerts that are caused by it.

---

## Alert Anti-Patterns

**Alert on causes, not symptoms:** "disk I/O wait > 50%" — fires constantly during normal batch jobs, doesn't tell you if users are affected.

**Too many alerts:** if on-call gets paged 20 times per week for things that resolve themselves, they'll start ignoring everything. Review alert firing frequency monthly. If an alert fires more than twice per week without action, it should be tuned or removed.

**Missing `for` duration:** an alert with no `for` clause fires on the first scrape that crosses the threshold, including momentary spikes. Set a minimum duration (2–5 minutes) to filter transient noise.

**No runbook:** an alert that fires but no one knows what to do is as bad as no alert. Every P0/P1 alert must link to a runbook.

**Alerting at the wrong layer:** don't alert at the infrastructure layer for symptoms that surface at the application layer. If a VM is restarted by the auto-healer and the service recovers in 30 seconds, there's no need for a human to be paged.

---

## Alerting on SLOs

The most principled approach: define SLOs ([sli-slo-sla.md](sli-slo-sla.md)), compute an error budget ([error-budgets.md](error-budgets.md)), and alert when the error budget is burning too fast.

**Burn rate alert:** alert when you're consuming the error budget at a rate that would exhaust it before the end of the SLO window.

```
SLO: 99.9% availability over 30 days
Error budget: 0.1% = 43.2 minutes/month
Burn rate 1x = consuming the budget exactly at the SLO rate
Burn rate 14.4x over 1 hour = you'll exhaust 1 hour * 14.4 = 14.4 hours equivalent = alert!
```

This approach is noisy-resistant (doesn't fire for small transient errors), business-aligned (fires when you're at risk of breaking your SLO), and actionable (a burn rate alert tells you the urgency).
