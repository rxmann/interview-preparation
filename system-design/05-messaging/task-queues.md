# System Design: Task Queues

> Part of the [System Design](../index.md) series.

---

## What a Task Queue Is

A task queue is a queue purpose-built for distributing units of work (tasks/jobs) to a pool of workers. The producer enqueues a task; a worker picks it up, executes it, and marks it complete.

Task queues are queues used specifically for async background job execution — image resizing, email sending, report generation, data import — work that is too slow or too risky to do inline in a web request.

---

## Why Not Do It in the Request

Blocking a web request for slow work has three problems:

1. **Latency** — the user waits. A 10-second image resize makes the UI feel broken.
2. **Reliability** — if the process crashes mid-resize, was the work done? Did the user get confirmation?
3. **Resource contention** — a sudden burst of uploads can saturate all available workers, making everything else slow.

A task queue solves all three: return 202 Accepted immediately, process in the background, retry on failure, scale workers independently.

---

## Anatomy of a Task Queue

```mermaid
flowchart LR
    API["API Server"] -->|enqueue task| Q["Queue"]
    Q --> W1["Worker"]
    Q --> W2["Worker"]
    Q --> W3["Worker"]
    W1 & W2 & W3 -->|on repeated failure| DLQ["Dead Letter Queue"]
```

**Task payload:** the work the worker needs to do, serialized to JSON.

```json
{
  "task": "resize_image",
  "image_key": "uploads/user_42/photo.jpg",
  "sizes": [800, 400, 100],
  "user_id": "user_42"
}
```

**Worker:** a long-running process that polls the queue, executes the task, and acknowledges success (deletes the message) or lets it time out (the queue redelivers to another worker).

---

## Common Task Types

**Fire-and-forget:** send a welcome email after user signup. No result needed. If it fails, retry; eventually give up and move to DLQ.

**Scheduled tasks (cron jobs):** "run this task every hour." Enqueued on a schedule by a scheduler process. Workers execute when the message arrives. SQS with EventBridge Scheduler, or Celery beat.

**Chained tasks:** output of task A is input to task B. Worker A enqueues task B when it completes. Create a pipeline of processing steps without coupling services.

**Priority queues:** urgent tasks (password reset email) jump ahead of batch tasks (weekly report). Implemented with multiple queues at different priority levels; workers poll the high-priority queue first.

---

## AWS: SQS as a Task Queue

SQS is the standard task queue in AWS. Workers poll SQS, process the task, and call `DeleteMessage` on success. If the worker crashes without deleting, the message becomes visible again after the **visibility timeout** expires and another worker picks it up.

**Visibility timeout:** the time SQS hides a message from other consumers after one consumer receives it. If the worker doesn't finish and delete within the timeout, SQS assumes it failed and re-delivers. Set the visibility timeout to slightly longer than your maximum expected task duration.

**SES** (Simple Email Service) often appears as the destination for email-sending tasks: the task queue receives "send this email" tasks, workers call SES to deliver them. This decouples your application from the actual email sending and absorbs SES rate limits gracefully. See your AWS notes for SES details.

---

## Idempotency in Task Workers

At-least-once delivery means a task can run more than once (network glitch after processing but before the ack reaches the queue). Workers must be idempotent — running the same task twice produces the same result.

**Natural idempotency:** resizing an image to 800px twice produces the same file. The second run is wasted work but harmless.

**Explicit idempotency:** sending a payment twice is not harmless. Use an idempotency key in the task payload; workers check if the key was already processed before executing.

See [idempotency.md](idempotency.md) for strategies.

---

## Scaling Workers

Add more workers to increase throughput — they compete for tasks from the same queue. This is horizontal scaling with no coordination required.

**Limit concurrency per worker:** a worker that processes 10 tasks simultaneously uses 10× the resources. Set `concurrency` to match the worker's available CPU/memory.

**Autoscaling:** scale the number of workers based on queue depth. If the queue grows above N messages, add workers; if it falls below M, remove them. AWS Lambda can be triggered directly by SQS — it scales automatically per message volume.

---

## Tools

| Tool | Language | Queue Backend | Notes |
|---|---|---|---|
| **Celery** | Python | Redis, RabbitMQ, SQS | Standard Python background jobs |
| **RQ (Redis Queue)** | Python | Redis | Simpler than Celery; Redis only |
| **Sidekiq** | Ruby | Redis | High-performance; thread-based |
| **BullMQ** | Node.js | Redis | Feature-rich; supports flows |
| **Temporal** | Any | Its own cluster | Durable workflows, complex orchestration |
| **SQS + Lambda** | Any | SQS | Zero-ops; AWS-native |
