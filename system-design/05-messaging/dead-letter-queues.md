# System Design: Dead Letter Queues

> Part of the [System Design](../index.md) series.

---

## What a DLQ Is

A dead letter queue (DLQ) is a secondary queue where messages are sent after they've failed processing a configured number of times. Instead of being dropped or looping forever in the main queue, failed messages are isolated for inspection, debugging, and reprocessing.

```mermaid
flowchart LR
    Q["Main Queue"] --> W["Worker"]
    W -->|success| D[("Done")]
    W -->|fail| Q
    Q -->|after maxRetries| DLQ["Dead Letter Queue"]
    DLQ --> Alert["Alert / Monitor"]
    DLQ -->|fix + replay| Q
```

---

## Why DLQs Matter

Without a DLQ, a message that fails every time (a "poison pill") will retry forever, blocking or slowing the queue. Common causes:

- **Bad message format** — the consumer can't parse the payload
- **Missing dependency** — the message references a resource that was deleted
- **Logic bug** — a code change made the consumer unable to handle the message
- **External service down** — but the service might not come back (payment processor stopped supporting a currency)

The DLQ lets you separate "this message will never succeed no matter how many retries" from "this message failed due to a transient error."

---

## Configuration

**Max receive count:** the number of times a message can be delivered before it's moved to the DLQ. Set this high enough that transient failures (a brief network blip) have time to recover, but low enough that poison pills don't thrash the queue for hours.

```
maxReceiveCount = 3    # after 3 failed deliveries, move to DLQ
visibilityTimeout = 30s  # each attempt has 30 seconds
# poison pill is in DLQ within ~90 seconds
```

**In AWS SQS:** configure DLQ as a redrive policy on the source queue. SQS manages the move automatically.

---

## Alerting on DLQ

A message in the DLQ is a signal that human attention is needed. Set up an alarm on DLQ depth:

- DLQ depth > 0 → alert (investigate why messages are failing)
- DLQ depth growing → escalate (systemic problem)

**In AWS:** CloudWatch alarm on `ApproximateNumberOfMessagesVisible` for the DLQ → SNS notification → email/PagerDuty. See your AWS notes for SNS details.

---

## Handling DLQ Messages

**Option 1 — Fix and replay:** identify the bug, deploy the fix, then replay the DLQ messages back into the main queue. Only valid if the fix makes the messages processable and replaying them is safe (idempotent).

**Option 2 — Manual intervention:** some messages require human action — a customer's data needs to be corrected before the message can succeed. Alert the team; process manually.

**Option 3 — Discard:** if the message is genuinely unprocessable and no longer meaningful (a notification for a deleted account), delete it from the DLQ after logging.

---

## DLQ for Pub/Sub

In SNS-to-SQS fan-out patterns, the DLQ goes on the SQS queue (each subscriber's queue), not on the SNS topic. If a subscriber's queue fails to process a message, it lands in that subscriber's DLQ — other subscribers are unaffected.

**SNS also has a DLQ** for delivery failures at the SNS layer (the message couldn't be delivered to the subscriber endpoint at all — e.g., an HTTP endpoint returned 5xx). This is separate from the SQS DLQ, which catches processing failures after delivery.

---

## Gotchas

- **Don't set maxReceiveCount too low** — transient network errors cause retries. Setting max=1 means every temporary failure lands in the DLQ.
- **Visibility timeout must be longer than max processing time** — if a worker takes 45s but visibilityTimeout=30s, the message re-appears in the queue while still being processed. Another worker picks it up. Both process it. DLQ should not receive double-processed messages; fix the visibility timeout first.
- **DLQ retention** — SQS messages expire (default 4 days, max 14 days). If you don't process DLQ messages in time, they're gone. Set retention to 14 days on DLQs and alert early.
- **DLQs for DLQs?** — no. DLQ messages should be monitored and handled, not retried automatically in an infinite chain.
