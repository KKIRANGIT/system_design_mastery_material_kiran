# Design Problem - URL Shortener

## 1️⃣ Big Picture

Design a service like bit.ly that converts long URLs into short codes and redirects users quickly.

## 2️⃣ Requirements

### Functional Requirements

- Create short URL
- Redirect short URL to long URL
- Track basic analytics
- Optional custom alias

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
Client -> API Gateway -> URL Service -> DB
                         |
                         v
                       Cache
Redirect:
Client -> CDN/LB -> Redirect Service -> Cache -> DB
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

Create flow: client submits long URL, service generates short code, stores mapping in DB, returns short URL.

Redirect flow: client requests short code, service checks cache, falls back to DB, returns HTTP 301/302 redirect.

## 6️⃣ Scaling & Performance

- Redirect path is read-heavy, cache aggressively.
- Use Base62 IDs.
- Partition by short code hash.
- CDN/edge can cache popular redirects.

## 7️⃣ Trade-offs & Design Decisions

- 301 permanent is cache-friendly but hard to change.
- 302 flexible but less cache-friendly.
- Random code avoids coordination but can collide.
- Counter-based ID is simple but reveals volume.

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
