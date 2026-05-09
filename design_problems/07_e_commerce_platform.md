# Design Problem - E-commerce Platform

## 1️⃣ Big Picture

Design an e-commerce backend with catalog, cart, order, payment, and inventory.

## 2️⃣ Requirements

### Functional Requirements

- Browse products
- Add to cart
- Place order
- Pay
- Reserve inventory
- Notify user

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
Client -> API Gateway
          |-> Catalog Service -> Search/DB/Cache
          |-> Cart Service -> Redis/DB
          |-> Order Service -> Order DB -> Kafka
                                  |-> Payment
                                  |-> Inventory
                                  |-> Notification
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

User browses catalog via cache/search. Cart stored in Redis/DB. Order created. Order event triggers payment, inventory reservation, and notification through saga.

## 6️⃣ Scaling & Performance

- Catalog is read-heavy: CDN/cache/search.
- Cart can be eventually persistent.
- Order/payment require durable DB.
- Use saga for distributed workflow.

## 7️⃣ Trade-offs & Design Decisions

- Synchronous checkout is simpler but fragile.
- Saga is resilient but eventually consistent.
- Inventory reservation avoids overselling but adds complexity.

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
