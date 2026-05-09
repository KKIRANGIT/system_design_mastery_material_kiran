# 03 - System Design Mental Model

## One Universal Architecture Picture

Most large systems are variations of this:

```text
Users / Mobile / Web
        |
        v
      DNS
        |
        v
      CDN
        |
        v
 Load Balancer / WAF
        |
        v
    API Gateway
        |
        v
+----------------------+
| Backend Services     |
| Auth                 |
| User                 |
| Order                |
| Payment              |
| Inventory            |
| Notification         |
+----------------------+
   |       |        |
   v       v        v
 Cache    DB      Queue/Kafka
 Redis  Postgres   Events
   |       |        |
   v       v        v
Search  Object   Workers
Index   Storage  Consumers
```

## Architect Thinking: The 10 Questions

Before designing anything, ask:

1. Who are the users?
2. What are the core features?
3. Read-heavy or write-heavy?
4. What is the scale?
5. What data is stored?
6. What must be strongly consistent?
7. What can be eventually consistent?
8. What should be cached?
9. What can be async?
10. What happens when something fails?

## Request Flow Mental Model

Imagine every request as a package moving through a city:

```text
Browser
  -> DNS finds address
  -> CDN serves nearby static content
  -> Load balancer chooses healthy server
  -> API gateway checks auth/routing/rate limit
  -> Service applies business logic
  -> Cache gives fast data if available
  -> DB gives durable data
  -> Queue handles slow work asynchronously
  -> Response returns to user
```

## Scaling Mental Model

System scaling is usually done in layers:

```text
Layer 1: Add more app servers
Layer 2: Add cache
Layer 3: Add read replicas
Layer 4: Partition/shard database
Layer 5: Make slow work async
Layer 6: Use event streaming
Layer 7: Multi-region deployment
```

## Failure Mental Model

Every component can fail:

```text
Client fails       -> retries, offline mode
Network fails      -> timeout, retry, circuit breaker
Service fails      -> load balancer removes instance
Cache fails        -> fallback to DB
DB primary fails   -> replica promotion
Queue fails        -> retry/DLQ
Region fails       -> traffic failover
```

## Interview Mental Model

For every system design answer:

```text
Clarify Requirements
        |
        v
Estimate Scale
        |
        v
Define APIs
        |
        v
Design Data Model
        |
        v
High-Level Architecture
        |
        v
Deep Dive Critical Components
        |
        v
Scale + Reliability
        |
        v
Trade-offs
```
