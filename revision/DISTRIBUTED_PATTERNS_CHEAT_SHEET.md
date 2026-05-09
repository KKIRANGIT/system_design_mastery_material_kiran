# Distributed System Patterns Cheat Sheet

| Pattern | Problem Solved | Common Use |
|---|---|---|
| Load Balancer | Distribute traffic | Scale app servers |
| API Gateway | Central API control | Auth, routing, rate limit |
| Cache-Aside | Reduce DB load | Product/user/profile reads |
| Circuit Breaker | Stop cascading failures | Remote service calls |
| Retry with Backoff | Handle temporary failure | Network/provider calls |
| Timeout | Avoid hanging calls | Every remote call |
| Bulkhead | Isolate failures | Thread/connection pools |
| Saga | Distributed workflow | Order-payment-inventory |
| Outbox | Reliable event publish | DB + Kafka consistency |
| Inbox | Idempotent consumption | Event consumers |
| DLQ | Store failed messages | Queue processing |
| CQRS | Separate read/write models | Complex reads |
| Event Sourcing | Store events as source | Audit-heavy systems |
| Sharding | Scale writes/storage | Huge DBs |
| Replication | Scale reads/availability | Read-heavy DB |
| Leader Election | One active coordinator | Schedulers/workers |
| Distributed Lock | Mutual exclusion | Rare critical sections |
| Backpressure | Prevent overload | Streaming/queues |
| Graceful Degradation | Partial functionality | Resilience |
| Canary Release | Safe rollout | Production deployments |
