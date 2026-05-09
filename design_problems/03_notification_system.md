# Design Problem - Notification System

## 1️⃣ Big Picture

Design a system to send email, SMS, push, and in-app notifications reliably.

## 2️⃣ Requirements

### Functional Requirements

- Send notifications through multiple channels
- Support templates
- Retry failed deliveries
- Track delivery status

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
API -> Notification Service -> Kafka/Queue
                         |
                         v
                  Notification Workers
                  /      |                     Email     SMS     Push
                         |
                         v
                  Status DB / DLQ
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

Producer requests notification. Service validates template and writes event. Workers consume by channel, call provider, update status, retry failures, send poison messages to DLQ.

## 6️⃣ Scaling & Performance

- Use queues for async delivery.
- Scale workers by channel.
- Use provider fallback.
- Rate limit provider calls.

## 7️⃣ Trade-offs & Design Decisions

- Async improves user latency but delivery is eventual.
- Provider abstraction allows switching vendors.
- Retrying can duplicate notifications unless idempotent.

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
