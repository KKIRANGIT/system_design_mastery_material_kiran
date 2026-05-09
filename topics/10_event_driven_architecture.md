# 10 - Event-Driven Architecture

## 1️⃣ Big Picture

Event-driven architecture lets services communicate through events instead of direct synchronous calls, improving decoupling and resilience.

## 2️⃣ Fundamentals

Imagine a newsroom. One team announces an event; many teams react independently without the announcer knowing them.

## 3️⃣ Architecture Diagram

```text
Order Service
   |
   | OrderCreated
   v
Event Bus / Kafka
   |        |         |
   v        v         v
Payment  Inventory  Notification
```

## 4️⃣ Component Breakdown

- Event: fact that happened.
- Producer: emits event.
- Consumer: reacts to event.
- Event bus: transports events.
- Schema: event contract.
- Outbox: reliable event publication.

## 5️⃣ Data Flow / Request Flow

Order service saves order and publishes OrderCreated. Payment consumes and charges. Inventory reserves stock. Notification sends message.

## 6️⃣ Scaling & Performance

- Scales well for async workflows.
- Reduces synchronous dependency chain.
- Use schema registry/versioning.
- Use DLQ and retries.

## 7️⃣ Trade-offs & Design Decisions

- Loose coupling but harder debugging.
- Eventual consistency instead of immediate consistency.
- Requires idempotency and observability.
- Event ordering can be tricky.

## 8️⃣ Real-World Scenarios

- Duplicate event arrives: consumer must ignore repeated eventId.
- Downstream service down: it catches up later.
- Event schema change breaks old consumers if not versioned.

## 9️⃣ Interview Perspective

Interviewers ask how to design orders/payments/inventory without distributed transactions. Event-driven + Saga is expected.

## 🔟 Quick Revision Notes

- Events represent facts.
- Services react independently.
- Great for async scale.
- Requires idempotency, tracing, schema versioning.
