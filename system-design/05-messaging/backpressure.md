# System Design: Backpressure

> Part of the [System Design](../index.md) series.

---

## What Backpressure Is

Backpressure is a mechanism for a downstream consumer to signal to an upstream producer that it's overwhelmed and to slow down. Without backpressure, a fast producer can flood a slow consumer, causing unbounded queue growth, out-of-memory crashes, or message loss.

The word comes from plumbing: a valve that resists flow — the downstream pipe pushes back against the upstream pressure.

```
Producer (fast) → Queue (growing) → Consumer (slow)
                                     ↑
                              backpressure signal
```

---

## Why Backpressure Matters

Without backpressure, a producer that outpaces its consumer either:

1. **Drops messages** — if the queue has a size limit and messages are discarded when full
2. **Crashes the consumer** — unbounded memory growth (the consumer buffers messages it can't process fast enough)
3. **Crashes the queue** — if the queue itself grows without bound
4. **Causes cascading failure** — the queue grows, latency increases, timeouts cascade upstream

Backpressure transforms unbounded growth into bounded, controlled slowdown.

---

## Backpressure Strategies

### Bounded Queue (Drop or Block)

The simplest: cap the queue size. When the queue is full:
- **Drop the message** (acceptable for metrics, logs, real-time sensor data where staleness makes the message worthless anyway)
- **Block the producer** (the producer's `enqueue()` call returns only when space is available)

Blocking backpressure propagates the pressure upstream: the producer slows down because the consumer is slow. This is how TCP flow control works — the receiver's buffer fills, the window size drops to 0, the sender stops sending.

### Rate Limiting / Throttling

The consumer signals its capacity, and the producer limits its send rate. Explicit backpressure.

```
Consumer: "I can process 1,000 events/sec"
Producer: "I'll publish at most 1,000/sec"
```

**Token bucket:** the producer is given tokens at a rate equal to the consumer's capacity. Each message costs one token. If tokens run out, the producer waits.

### Consumer-Controlled Pull

The consumer pulls messages when it's ready — it never receives more than it requests. Pull-based queues (SQS, Kafka) naturally implement this: the consumer polls for a batch, processes it, then polls again. If the consumer is slow, it polls less often; the queue buffers the difference.

This is why pull is preferred over push for most high-volume systems. With push, the broker floods the consumer; with pull, the consumer takes what it can handle.

### Load Shedding

Under sustained overload, deliberately reject new requests rather than accepting them and degrading quality for all. Return 429 Too Many Requests early, before the system is fully overwhelmed.

**Shed at the edge:** an API gateway or load balancer that rejects traffic when queue depth or CPU exceeds a threshold, before the request reaches a downstream service. The user gets a clear error quickly instead of a 30-second timeout.

---

## Reactive Streams and Backpressure in Code

Reactive libraries (RxJava, Project Reactor, Node.js streams) build backpressure into the programming model:

- A subscriber declares its capacity: "I'll take 10 items"
- The publisher sends exactly 10, then waits
- When the subscriber is ready for more, it requests another batch

This prevents the publisher from producing faster than the subscriber can consume, without external coordination.

---

## Queue Depth as a Backpressure Signal

Queue depth (number of messages waiting) is the leading indicator of a consumer falling behind. Use it to:

- **Autoscale consumers:** when queue depth grows above threshold → add consumers; when it drops → remove them. SQS + ECS or Lambda with autoscaling does this natively.
- **Alert on lag:** rising queue depth that doesn't come back down = consumer is slower than producer. Investigate before it cascades.
- **Rate limit the producer:** if queue depth > N, the producer throttles its publish rate.

**In AWS:** CloudWatch metric `ApproximateNumberOfMessagesVisible` on SQS. Scale consumer ECS tasks when this exceeds a threshold using Application Auto Scaling. See your AWS notes.
