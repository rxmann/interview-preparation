# System Design: Event Bus

> Part of the [System Design](../index.md) series.

---

## What an Event Bus Is

An event bus is a shared communication channel that lets services publish events and subscribe to them without knowing each other. It's the infrastructure layer that implements pub/sub at a system level.

The key idea: when something happens in Service A ("order placed"), it publishes an event to the bus. Services B, C, and D are subscribed — they each receive a copy and react independently. Service A has no knowledge of B, C, or D.

---

## Event Bus vs Message Queue vs Pub/Sub

These terms overlap and are often used interchangeably. The practical distinction:

| | Message Queue | Pub/Sub | Event Bus |
|---|---|---|---|
| Consumers | One consumer group processes each message | Each subscriber gets a copy | Each subscriber gets a copy |
| Direction | Work distribution | Event broadcast | Event broadcast (domain-level) |
| Scope | Task handoff between services | Generic topic fan-out | Domain events within/between bounded contexts |
| Primary concern | Throughput, reliability, task completion | Fan-out to many subscribers | Decoupled service integration |

**Event bus** usually implies semantic events that mean something in the business domain (`OrderPlaced`, `UserRegistered`, `PaymentFailed`), not just any task. The bus routes domain events to interested services.

---

## Domain Events

A domain event represents something that happened in the system — past tense, immutable fact.

```json
{
  "eventId": "evt_01HZXYZ",
  "eventType": "OrderPlaced",
  "occurredAt": "2024-11-30T10:15:30Z",
  "source": "order-service",
  "data": {
    "orderId": "order_42",
    "customerId": "user_7",
    "total": 149.99,
    "items": [...]
  }
}
```

Events are facts — they don't tell subscribers what to do, they report what happened. Subscribers decide what that means for them: the email service sends a confirmation, analytics updates a counter, inventory decrements stock.

---

## Event-Driven Architecture

```mermaid
flowchart LR
    OS[Order Service] -->|OrderPlaced| EB(["Event Bus"])
    EB --> EM[Email Service]
    EB --> INV[Inventory Service]
    EB --> AN[Analytics Service]
    EB --> FR[Fraud Service]

    INV -->|InventoryReserved| EB
    EB --> OS
```

Each service publishes its own events and subscribes to others. No service calls another directly for reactive work. This creates a loosely coupled system where services can be added, removed, or replaced independently.

**In AWS:** SNS as the event bus topic, with SQS queues per subscriber service. Each service processes its own queue at its own pace. See your AWS notes for SNS/SQS details.

---

## Synchronous vs Asynchronous Events

**Asynchronous (default):** the publisher fires the event and continues. Subscribers process eventually. Subscriber failures don't affect the publisher. High availability, loose coupling.

**Synchronous event dispatch:** the publisher waits for all subscribers to process before continuing. Tight coupling; a slow subscriber slows the publisher. Rarely done over a true event bus — usually means you should use a direct API call instead.

**Rule:** if you need to know the result of the subscriber's work before continuing, use a direct API call, not an event. If you're broadcasting something that happened and don't need a response, use an event.

---

## Event Schema and Versioning

Events are part of your API contract. Consumers depend on their structure. Breaking changes (removing a field, changing a type) break all subscribers at once.

**Strategies:**
- **Backward-compatible additions only:** add new optional fields; don't remove or rename. Consumers ignore unknown fields.
- **Event versioning:** include `eventType: "OrderPlaced.v2"`. Subscribers can consume both versions during a migration period.
- **Schema registry:** a central store of event schemas (Confluent Schema Registry). Producers and consumers validate against it. Breaking changes are rejected at publish time.

---

## Gotchas

**Event ordering:** events from the same source arrive in order within a partition, but not globally. If `InventoryReserved` must be processed before `OrderConfirmed`, use a single partition key (order ID) and process within a consumer that handles both event types, or design events to be order-independent.

**Fat vs thin events:** "thin" events carry only the event ID (`{eventType: "OrderPlaced", orderId: "42"}`); consumers must call back to get data. "Fat" events carry the full payload. Fat events are simpler for consumers (no extra call) but increase coupling to the event's data model and add size. For most use cases, include enough data that consumers don't need to make a follow-up call.

**Event storms:** a cascade of events that trigger each other in a cycle. Service A publishes event X, Service B reacts and publishes event Y, Service A reacts and publishes event X again. Design with idempotency and cycle detection; track correlation IDs through the chain.
