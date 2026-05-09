# Design Problem - Chat System

## 1️⃣ Big Picture

Design a real-time chat system for one-to-one and group messaging.

## 2️⃣ Requirements

### Functional Requirements

- Send/receive messages
- Store message history
- Show delivery/read status
- Support online/offline users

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
Client <-> WebSocket Gateway <-> Chat Service
                         |
                         +-> Message DB
                         +-> Redis Presence
                         +-> Kafka -> Push Worker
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

Client maintains WebSocket. Message is sent to gateway, persisted by chat service, published to Kafka, delivered to online users through gateway, offline users get push notification.

## 6️⃣ Scaling & Performance

- Partition messages by conversationId.
- Use Redis for presence.
- Use Kafka for delivery fanout.
- Store media in object storage.

## 7️⃣ Trade-offs & Design Decisions

- WebSockets are low-latency but stateful.
- Presence can be eventually consistent.
- Message persistence should happen before ack.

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
