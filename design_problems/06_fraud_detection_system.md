# Design Problem - Fraud Detection System

## 1️⃣ Big Picture

Design a fraud detection platform for transactions.

## 2️⃣ Requirements

### Functional Requirements

- Evaluate transaction risk
- Return approve/decline/challenge
- Support rules and ML signals
- Store audit trail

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
Transaction API -> Fraud Gateway -> Feature Service
                                  -> Rule Engine
                                  -> ML Scoring
                                  -> Decision Service
                                  -> Audit/Event Store
                                  -> Kafka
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

Transaction arrives. Fraud service fetches user/device/account features, evaluates rules/ML model, returns decision, stores audit, emits event for monitoring/post-processing.

## 6️⃣ Scaling & Performance

- Hot path must be low-latency.
- Precompute features.
- Use Redis/feature store.
- Async post-processing for audit/analytics.

## 7️⃣ Trade-offs & Design Decisions

- Rules are explainable but less adaptive.
- ML detects complex patterns but requires monitoring.
- Strong audit is mandatory in fintech.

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
