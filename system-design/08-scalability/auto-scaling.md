# System Design: Auto Scaling

> Part of the [System Design](../index.md) series.

---

## Why Auto Scaling

A fixed fleet sized for peak traffic wastes money off-peak. A fixed fleet sized for average traffic falls over at peak. Auto scaling adjusts capacity in response to load — add instances when demand rises, remove them when it drops.

**Two dimensions:**
- **Horizontal (scale out/in):** add or remove instances. The standard approach for stateless services.
- **Vertical (scale up/down):** resize instances. Slower, requires a restart, bounded by the largest available instance. Used less often in auto scaling contexts.

---

## Reactive Auto Scaling

Scaling decisions are triggered by metrics that cross thresholds.

### Metric-Based Triggers

**CPU utilization:** scale out when average CPU > 70%; scale in when < 30%. Simple. Lags — CPU spikes before the fleet has time to scale up and serve traffic.

**Request count / RPS:** better for web services. Scale on requests per instance rather than CPU (CPU may be low even under high RPS if the service is I/O-bound).

**Queue depth:** for worker fleets, scale on the number of messages in the queue. Queue growing → add workers. Queue draining → remove workers. This decouples scaling from CPU entirely.

**Custom metrics:** application-specific metrics pushed to CloudWatch — active connections, in-flight transactions, p95 latency. Use when CPU doesn't reflect actual load.

### Scale-Out vs Scale-In Asymmetry

**Scale out aggressively, scale in conservatively.**

If the trigger fires for scale-out, add capacity immediately — the cost of being under-provisioned (users experience errors) is higher than the cost of a few extra instances.

For scale-in, wait longer. A sudden spike will recede on its own. Premature scale-in means adding instances again seconds later — thrashing. Use:
- Scale-in cooldown: wait N minutes after the last scale-in action before triggering another
- Scale-in protection: don't terminate instances that are actively processing requests (drain them first)

---

## Predictive Auto Scaling

Reactive scaling always lags — there's a delay between the spike and new capacity being ready. Predictive scaling uses historical patterns to provision capacity before it's needed.

**Scheduled scaling:** if you know traffic spikes every day at 9am (business hours), schedule a scale-out at 8:50am. Simple and reliable for predictable patterns.

**ML-based predictive scaling (AWS):** analyzes the past 14 days of traffic patterns and schedules capacity changes 1 hour in advance. Works well for recurring daily/weekly patterns.

**Traffic pattern signals:** a marketing email going out in 30 minutes → pre-warm before the spike. Instrument external events that drive traffic and trigger pre-scaling.

---

## Scaling in AWS

### EC2 Auto Scaling Groups

A fleet of EC2 instances that scales based on CloudWatch alarms. Configured with min, max, and desired capacity. Launch templates define the instance type, AMI, and user-data startup script.

**Warm pools:** pre-initialized instances sitting in a "stopped" state. When a scale-out event fires, warm pool instances start quickly (no AMI launch time). Reduces cold start latency from 3–5 minutes to ~30 seconds.

### ECS Service Auto Scaling

Scales ECS tasks (containers) rather than instances. Backed by Application Auto Scaling. Can scale on CPU, memory, or custom CloudWatch metrics. The underlying EC2 instances (if not using Fargate) must also scale — combine ECS service scaling with Cluster Auto Scaling (ECS capacity providers).

**Fargate:** removes instance management entirely. Each task gets its own compute. Auto scaling scales tasks directly; no EC2 fleet to manage.

### Lambda

Lambda is effectively auto scaling by default — it handles up to 1,000 concurrent executions per account per region (soft limit, can be raised). Scales from 0 to peak in seconds. No fleet management.

**Cold starts:** a Lambda function that hasn't been invoked recently must initialize its runtime (100ms–3s depending on language and package size). Mitigate with provisioned concurrency (pre-warmed instances) or by keeping functions warm with scheduled pings.

---

## Instance Lifecycle and Graceful Drain

When auto scaling terminates an instance, in-flight requests must complete. Without graceful draining:
- Connections are cut mid-request
- Background jobs are killed half-done
- Users see errors

**Graceful drain flow:**
1. Termination signal → load balancer stops sending new requests to the instance
2. Deregistration delay (30–60s) → in-flight requests complete
3. After delay, the instance is terminated

In AWS: ECS and ASG support connection draining via target group deregistration delay. Configure this to be longer than your longest request duration.

**SIGTERM handling:** when a process receives SIGTERM (shutdown signal), it should stop accepting new work, finish current work, flush buffers, and exit cleanly. This is the application's responsibility — framework defaults don't always do this.

---

## Scaling Gotchas

**Stateful services don't scale horizontally.** A WebSocket server that keeps in-memory connection state can't be replaced transparently. Externalize state (Redis, database) before expecting horizontal scaling to work.

**Slow startup time defeats reactive scaling.** If a new instance takes 5 minutes to start and the spike lasts 3 minutes, you scaled too late. Optimize startup (smaller images, pre-baked AMIs, warm pools) or lean on predictive scaling.

**Data layer is usually the bottleneck.** Adding app server instances is easy. The database (single primary) doesn't scale the same way. Plan for read replicas, connection pooling, and caching before the app tier becomes irrelevant.
