# 04 - Architect Thinking Framework

## 1. Requirement Clarification

Ask:

```text
Functional:
- What should the system do?
- Who are the users?
- What are the main actions?
- What are the read/write flows?

Non-functional:
- How many users?
- How much traffic?
- Availability target?
- Latency target?
- Data consistency target?
- Security/compliance needs?
```

## 2. Capacity Estimation Template

```text
DAU = Daily Active Users
QPS = requests per second
Storage = daily data generated × retention period
Bandwidth = average payload size × QPS
Cache size = hot dataset size
Partitions = total throughput / per-partition capacity
```

Example:

```text
10M DAU
Each user sends 20 requests/day
Total requests/day = 200M
Average QPS = 200M / 86400 ≈ 2315 QPS
Peak QPS = 3x to 10x average = 7000 to 23000 QPS
```

## 3. API Design

Good API design shows clarity.

Example:

```http
POST /v1/orders
GET  /v1/orders/{orderId}
GET  /v1/users/{userId}/orders?cursor=xxx&limit=20
POST /v1/payments
POST /v1/notifications
```

## 4. Data Model Design

Ask:

```text
What entities exist?
What are the relationships?
What are the query patterns?
What needs indexing?
What needs sharding?
What data is immutable?
What data changes often?
```

## 5. Component Design

Think in layers:

```text
Edge Layer:
- DNS
- CDN
- Load Balancer
- WAF
- API Gateway

Service Layer:
- Domain services
- Auth
- Business logic
- Workers

Data Layer:
- Cache
- SQL/NoSQL DB
- Search index
- Object storage

Event Layer:
- Queue
- Kafka
- Stream processors

Ops Layer:
- Logs
- Metrics
- Tracing
- Alerts
```

## 6. Scaling Decisions

| Problem | Common Solution |
|---|---|
| Too many requests | Add load balancer + more app instances |
| DB read bottleneck | Cache + read replicas |
| DB write bottleneck | Sharding + async writes |
| Slow external call | Queue + worker |
| Large media delivery | CDN + object storage |
| Search is slow | Elasticsearch/OpenSearch |
| Hot key | Replication, request coalescing, key splitting |
| Large fanout | Async fanout + queues |

## 7. Failure Handling

Always discuss:

```text
Timeouts
Retries with exponential backoff
Circuit breakers
Fallbacks
Dead letter queue
Idempotency keys
Graceful degradation
Multi-AZ deployment
Backup and restore
Monitoring and alerting
```

## 8. Trade-off Language

Interviewers like trade-off thinking:

```text
I choose cache-aside because it is simple and works well for read-heavy workloads,
but it can serve stale data. For critical data, I would use shorter TTL or explicit invalidation.

I choose Kafka for high-throughput event streaming,
but it adds operational complexity compared to a simple queue.

I choose sharding by userId because most queries are user-scoped,
but cross-user analytics becomes harder.
```

## 9. Senior Architect Checklist

Before finalizing design:

```text
Is there any single point of failure?
Can the system handle peak traffic?
Can we recover data?
Can we observe failures?
Can we deploy safely?
Can we scale independently?
Can we secure sensitive data?
Can we handle duplicate events?
Can we handle partial failures?
Is the design too complex for the requirement?
```
