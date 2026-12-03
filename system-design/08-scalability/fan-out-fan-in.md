# System Design: Fan-out / Fan-in

> Part of the [System Design](../index.md) series.

---

## What Fan-out / Fan-in Is

**Fan-out:** one request or event splits into many parallel sub-tasks.
**Fan-in:** results from many parallel sub-tasks are collected and combined into one response.

Together they form the **scatter-gather** pattern — scatter work across parallel workers, then gather results.

```mermaid
flowchart LR
    R["Request"] --> A["Fan-out"]
    A --> W1["Worker 1"]
    A --> W2["Worker 2"]
    A --> W3["Worker 3"]
    W1 & W2 & W3 --> B["Fan-in"]
    B --> Resp["Response"]
```

**Goal:** reduce wall-clock time by doing independent work in parallel rather than sequentially.

---

## Sequential vs Parallel (Why It Matters)

```
Sequential: fetch user + fetch orders + fetch recommendations
  = 50ms + 80ms + 120ms = 250ms total

Parallel (fan-out): all three fetched simultaneously
  = max(50, 80, 120) = 120ms total
```

For independent operations, parallel is strictly better. The latency is bounded by the slowest sub-task, not the sum of all sub-tasks.

---

## Implementation Patterns

### Async Gather (In-Process)

Kick off all tasks concurrently and await all results:

```python
# Python asyncio
import asyncio

async def build_feed(user_id):
    user, posts, friends = await asyncio.gather(
        fetch_user(user_id),
        fetch_posts(user_id),
        fetch_friends(user_id)
    )
    return merge(user, posts, friends)
```

```javascript
// Node.js
const [user, posts, friends] = await Promise.all([
  fetchUser(userId),
  fetchPosts(userId),
  fetchFriends(userId),
]);
```

**All-or-nothing:** if any task throws, the whole gather fails. Use `Promise.allSettled()` or `asyncio.gather(return_exceptions=True)` to let some tasks fail without killing the rest.

### Worker Queues (Distributed Fan-out)

For large-scale fan-out (send a notification to 1 million users), fan out into a message queue. A fleet of workers processes the sub-tasks independently.

```
"Send campaign email" event
  → Fan-out worker: query all 1M user IDs
  → Enqueue 1M "send email to user X" tasks into SQS
  → 100 email workers consume and send
  → Fan-in: a completion counter; when all tasks done, mark campaign complete
```

The fan-in here uses a counter in Redis or a "completion" record per task. When the counter reaches 1M, the campaign is complete.

### GraphQL DataLoader (Batching Fan-out)

DataLoader batches multiple individual requests that arrive within one tick into a single batch call — turning N individual DB queries into one:

```
Request: 5 posts → each post needs author
Naive: 5 × SELECT * FROM users WHERE id = $1
DataLoader: collect IDs → SELECT * FROM users WHERE id = ANY([1,2,3,4,5])
```

This is "fan-out as batching" — the individual sub-requests are fanned out to a single efficient operation.

---

## Timeout Handling

Fan-out introduces a new failure mode: one slow sub-task delays the entire response.

**Fail fast with a deadline:**
```python
try:
    results = await asyncio.wait_for(
        asyncio.gather(*tasks, return_exceptions=True),
        timeout=2.0  # don't wait more than 2 seconds total
    )
except asyncio.TimeoutError:
    # return partial results or fallback
```

**Partial results:** when timeout fires, return what's ready. If recommendations didn't load, return user + posts without recommendations. Degrade gracefully.

**Speculative execution (hedged requests):** if one sub-task is slow, send the same request to a second replica after a delay and use whichever responds first. Reduces tail latency at the cost of slightly more load. See [06-distributed-systems/retry-backoff.md](../06-distributed-systems/retry-backoff.md).

---

## Fan-out in Pub/Sub

The pub/sub pattern is fan-out at the event level: one event goes to N subscribers, each processing independently. This is unbounded fan-out — adding a new subscriber requires no change to the publisher.

```
Order placed → SNS topic
  → SQS queue (email service)
  → SQS queue (inventory service)
  → SQS queue (analytics service)
  → Lambda (fraud check)
```

Each subscriber processes at its own pace. The fan-in is implicit — there's no aggregated response; each service independently emits its own events when done.

For pub/sub patterns, see [05-messaging/pub-sub.md](../05-messaging/pub-sub.md).

---

## News Feed Fan-out (System Design Classic)

The Twitter/Instagram news feed is the canonical fan-out example.

**Fan-out on write (push model):**
- When Alice posts, fan out her post to all N followers' feed caches
- Each follower's read is O(1) — just read their pre-built feed cache
- Write is expensive: 1 post × 10M followers = 10M cache writes
- Used for most users

**Fan-out on read (pull model):**
- Each follower computes their feed on read by fetching all followees' posts and merging
- Read is expensive; write is cheap (just store the post)
- Used for celebrity accounts (10M followers) where fan-out on write would be prohibitive

**Hybrid:** fan-out on write for regular users; fan-out on read for celebrities. On read, merge the user's pre-built feed (from followed regular users) with the celebrity's posts fetched on demand.
