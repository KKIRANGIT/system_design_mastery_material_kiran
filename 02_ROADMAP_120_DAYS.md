# 02 - 120-Day System Design Roadmap

## Daily Study Method

Every day:

```text
30 min  - Read one concept
30 min  - Draw diagram
30 min  - Explain out loud
30 min  - Apply to one real-world example
30 min  - Interview-style answer practice
```

## Month 1: Strong Foundations

### Week 1: Internet and Backend Basics

| Day | Topic | Output |
|---:|---|---|
| 1 | Client-server architecture | Draw request-response flow |
| 2 | DNS | Explain domain-to-IP flow |
| 3 | HTTP/HTTPS | Explain headers, methods, status codes |
| 4 | TCP/UDP | Compare reliability and latency |
| 5 | REST API | Design basic CRUD API |
| 6 | Reverse Proxy | Draw Nginx-like flow |
| 7 | Revision | Explain complete web request path |

### Week 2: Scaling Entry Layer

| Day | Topic | Output |
|---:|---|---|
| 8 | Load Balancer basics | Draw L4/L7 LB |
| 9 | Load balancing algorithms | Round robin, least connections, consistent hashing |
| 10 | API Gateway | Compare with load balancer |
| 11 | CDN | Static content acceleration |
| 12 | Rate limiting | Token bucket and sliding window |
| 13 | TLS termination | Secure entry design |
| 14 | Design practice | Design scalable REST API entry layer |

### Week 3: Databases Basics

| Day | Topic | Output |
|---:|---|---|
| 15 | SQL vs NoSQL | Choose DB for 5 systems |
| 16 | Indexing | Explain B-tree mental model |
| 17 | Transactions | ACID examples |
| 18 | Isolation levels | Lost update/dirty read examples |
| 19 | Replication | Primary-replica flow |
| 20 | Sharding | User-id based shard design |
| 21 | Revision | Design user profile service DB |

### Week 4: Caching and Queues

| Day | Topic | Output |
|---:|---|---|
| 22 | Cache basics | Cache-aside diagram |
| 23 | Redis use cases | Sessions, counters, hot data |
| 24 | Cache invalidation | TTL/write-through/write-behind |
| 25 | Queue basics | Async order processing |
| 26 | Kafka basics | Topics, partitions, consumer groups |
| 27 | Backpressure | Failure and overload handling |
| 28 | Design practice | Notification system v1 |

## Month 2: Distributed Systems Core

### Week 5: Microservices

| Day | Topic | Output |
|---:|---|---|
| 29 | Monolith vs microservices | Migration diagram |
| 30 | Service discovery | Registry flow |
| 31 | Config server | External config model |
| 32 | Circuit breaker | Failure isolation |
| 33 | Retry, timeout, fallback | Safe remote calls |
| 34 | Idempotency | Duplicate request handling |
| 35 | Design practice | Order service architecture |

### Week 6: Data Consistency

| Day | Topic | Output |
|---:|---|---|
| 36 | CAP theorem | CP/AP examples |
| 37 | Consistency models | Strong vs eventual |
| 38 | Distributed transactions | Why hard |
| 39 | Saga pattern | Order-payment-inventory flow |
| 40 | Outbox pattern | Reliable event publish |
| 41 | Inbox pattern | Idempotent consumer |
| 42 | Design practice | Payment workflow |

### Week 7: Real-Time Systems

| Day | Topic | Output |
|---:|---|---|
| 43 | WebSockets | Connection lifecycle |
| 44 | SSE | One-way event streaming |
| 45 | Long polling | Legacy fallback |
| 46 | Presence system | Online/offline state |
| 47 | Pub/sub | Fanout architecture |
| 48 | Push notifications | Mobile delivery |
| 49 | Design practice | Chat system v1 |

### Week 8: Search and Feed Systems

| Day | Topic | Output |
|---:|---|---|
| 50 | Search basics | Inverted index mental model |
| 51 | Elasticsearch/OpenSearch concepts | Index, document, shard |
| 52 | Autocomplete | Trie/prefix search |
| 53 | Feed generation | Push vs pull |
| 54 | Ranking | Relevance and freshness |
| 55 | Pagination | Offset vs cursor |
| 56 | Design practice | Instagram feed v1 |

## Month 3: Cloud, Observability, Reliability

### Week 9: Kubernetes

| Day | Topic | Output |
|---:|---|---|
| 57 | Docker | Image/container model |
| 58 | Kubernetes pod | Smallest deployment unit |
| 59 | Deployment/ReplicaSet | Self-healing |
| 60 | Service | Stable networking |
| 61 | Ingress | HTTP routing |
| 62 | HPA | Autoscaling |
| 63 | Design practice | Deploy microservices on K8s |

### Week 10: Observability

| Day | Topic | Output |
|---:|---|---|
| 64 | Logging | Structured logs |
| 65 | Metrics | RED/USE methods |
| 66 | Tracing | Distributed request flow |
| 67 | Dashboards | Golden signals |
| 68 | Alerting | Actionable alerts |
| 69 | SLO/SLA | Reliability targets |
| 70 | Design practice | Monitoring platform |

### Week 11: High Availability

| Day | Topic | Output |
|---:|---|---|
| 71 | HA basics | Remove single points of failure |
| 72 | Multi-AZ | Availability zone design |
| 73 | Multi-region | Global system design |
| 74 | Failover | Active-passive/active-active |
| 75 | Disaster recovery | RPO/RTO |
| 76 | Backup and restore | Recovery planning |
| 77 | Design practice | Multi-region payment system |

### Week 12: Performance

| Day | Topic | Output |
|---:|---|---|
| 78 | Latency vs throughput | P50/P95/P99 |
| 79 | Connection pooling | DB and HTTP pools |
| 80 | Async processing | Worker pools |
| 81 | Batching | Throughput optimization |
| 82 | Hot path | Low-latency path |
| 83 | Tail latency | Reduce P99 |
| 84 | Design practice | Low-latency market data system |

## Month 4: Interview Mastery

| Day Range | Focus |
|---|---|
| 85-90 | URL shortener, rate limiter, cache |
| 91-96 | Chat, notification, feed |
| 97-102 | YouTube, Instagram, search |
| 103-108 | Uber, food delivery, ticket booking |
| 109-114 | Payment, wallet, fraud detection |
| 115-120 | Mock interviews + revision + architecture review |

## Final Target

By Day 120, you should be able to explain:

```text
Requirements
Capacity estimation
API design
Data model
High-level architecture
Deep component design
Scaling strategy
Failure handling
Consistency choices
Security
Observability
Trade-offs
```
