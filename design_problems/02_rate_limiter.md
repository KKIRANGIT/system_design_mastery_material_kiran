# Design Problem - Rate Limiter

## 1️⃣ Big Picture

Design a distributed rate limiter for APIs.

## 2️⃣ Requirements

### Functional Requirements

- Limit requests per user/API key/IP
- Return 429 when exceeded
- Support different plans
- Work across multiple gateway instances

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
Client -> API Gateway -> Rate Limiter -> Redis
                   |
                   +-> Service if allowed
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

Request hits gateway. Gateway calls limiter with key. Limiter checks token bucket/counter in Redis. If allowed, decrements token and forwards request. Else returns 429.

## 6️⃣ Scaling & Performance

- Keep limiter near edge.
- Use Redis cluster.
- Use token bucket for bursts.
- Use local in-memory fallback for extreme performance.

## 7️⃣ Trade-offs & Design Decisions

- Fixed window is simple but bursty.
- Sliding window is accurate but expensive.
- Token bucket balances burst and average rate.
- Fail-open improves availability; fail-closed improves protection.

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
