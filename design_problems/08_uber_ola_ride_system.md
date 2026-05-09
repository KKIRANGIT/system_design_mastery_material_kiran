# Design Problem - Uber/Ola Ride System

## 1️⃣ Big Picture

Design a ride-hailing system.

## 2️⃣ Requirements

### Functional Requirements

- Rider requests ride
- Match nearby driver
- Track live location
- Calculate fare
- Send notifications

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
Rider App -> API Gateway -> Ride Service
Driver App -> Location Gateway -> Location Stream
                              -> Matching Service
                              -> Redis Geo/Spatial Index
                              -> Kafka -> Notification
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

Drivers send location updates. Location service stores latest location in geo index. Rider requests ride. Matching service finds nearby available drivers and sends offers.

## 6️⃣ Scaling & Performance

- Use geo partitioning/cells.
- WebSockets for live location.
- Kafka for location streams.
- Cache active drivers in memory/Redis.

## 7️⃣ Trade-offs & Design Decisions

- Real-time location is eventually consistent.
- Matching must balance distance, driver acceptance, fairness.
- Too many location writes require streaming architecture.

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
