# Design Problem - Payment System

## 1️⃣ Big Picture

Design a reliable payment processing system.

## 2️⃣ Requirements

### Functional Requirements

- Create payment
- Process payment through gateway
- Track status
- Handle retries/webhooks/refunds

### Non-Functional Requirements

```text
- High availability
- Low latency for user-facing operations
- Horizontal scalability
- Observability
- Security
- Failure tolerance
```

## 3️⃣ Architecture Diagram

```text
Client -> API Gateway -> Payment Service -> Payment DB
                              |
                              v
                         Provider Gateway
                              |
                              v
                         Webhook Handler
                              |
                              v
                         Kafka Events
```

## 4️⃣ Component Breakdown

```text
Client          - Web/mobile app
API Gateway     - Auth, routing, rate limiting
Core Service    - Main business logic
Database        - Durable source of truth
Cache           - Hot data and fast reads
Queue/Kafka     - Async processing
Workers         - Background processing
Monitoring      - Logs, metrics, traces
```

## 5️⃣ Data Flow / Request Flow

Client creates payment with idempotency key. Payment service stores pending transaction. Calls provider. Provider returns response or webhook later. Status is updated and event published.

## 6️⃣ Scaling & Performance

- Strong consistency for payment state.
- Use idempotency keys.
- Use outbox for events.
- Use reconciliation jobs.

## 7️⃣ Trade-offs & Design Decisions

- Sync provider call gives immediate status but can timeout.
- Async webhook is reliable but eventual.
- Never rely only on client callback.

## 8️⃣ Real-World Scenarios

```text
- Service crash: load balancer removes unhealthy node
- DB overload: cache and read replicas reduce pressure
- Duplicate request: idempotency key prevents duplicate processing
- Queue backlog: autoscale workers and monitor lag
- Bad deployment: rollback or canary stop
```

## 9️⃣ Interview Perspective

In interview, start with requirements, estimate rough traffic, draw high-level design, then deep dive into the most important bottleneck.

Common mistake: designing everything at once without explaining trade-offs.

## 🔟 Quick Revision Notes

```text
Clarify -> Estimate -> API -> Data -> Architecture -> Deep Dive -> Scale -> Failures -> Trade-offs
```
