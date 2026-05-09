# 01 - Master Contents: System Design From Basics to Architect Level

## Part 1: Internet and Backend Foundations

| No | Topic | Why It Matters |
|---:|---|---|
| 1 | Client-Server Architecture | Foundation of every web/mobile application |
| 2 | DNS | Converts domain names to IP addresses |
| 3 | HTTP/HTTPS | Core request-response protocol |
| 4 | TCP vs UDP | Reliability vs speed trade-off |
| 5 | REST APIs | Common backend API style |
| 6 | gRPC | High-performance service-to-service communication |
| 7 | WebSockets | Real-time bidirectional communication |
| 8 | TLS/SSL | Secure communication |
| 9 | Reverse Proxy | Entry layer for routing and protection |
| 10 | Nginx/Envoy/HAProxy basics | Common production network components |

## Part 2: Core System Design Building Blocks

| No | Topic | Why It Matters |
|---:|---|---|
| 11 | Load Balancer | Distributes traffic across servers |
| 12 | API Gateway | Central entry point for APIs |
| 13 | CDN | Reduces latency for static/media content |
| 14 | Caching | Improves performance and reduces DB load |
| 15 | Rate Limiting | Protects systems from abuse and overload |
| 16 | Queues | Async processing and decoupling |
| 17 | Kafka | High-throughput event streaming |
| 18 | Search Engine | Fast text/product/content discovery |
| 19 | Object Storage | Stores images/videos/files |
| 20 | Blob vs Block vs File Storage | Storage architecture basics |

## Part 3: Databases and Data Scaling

| No | Topic | Why It Matters |
|---:|---|---|
| 21 | SQL Databases | Transactions and relational data |
| 22 | NoSQL Databases | Scale and flexible data models |
| 23 | Indexing | Query performance |
| 24 | Replication | High availability and read scaling |
| 25 | Sharding | Write/data scaling |
| 26 | Partitioning | Manage large data efficiently |
| 27 | Transactions | Correctness and consistency |
| 28 | Isolation Levels | Avoid concurrency issues |
| 29 | CAP Theorem | Distributed system trade-offs |
| 30 | Consistency Models | Strong/eventual/causal consistency |
| 31 | Data Modeling | Designing tables/entities/documents |
| 32 | Read Replica | Improve read throughput |
| 33 | CQRS | Separate read/write models |
| 34 | Event Sourcing | Persist state as events |
| 35 | Time-Series Databases | Metrics, trading, IoT data |

## Part 4: Microservices and Distributed Systems

| No | Topic | Why It Matters |
|---:|---|---|
| 36 | Monolith vs Microservices | Architecture evolution |
| 37 | Service Discovery | Services finding each other dynamically |
| 38 | Config Management | Externalized configuration |
| 39 | Circuit Breaker | Prevent cascading failures |
| 40 | Retry and Backoff | Safe recovery from transient failures |
| 41 | Timeout | Prevent resource blocking |
| 42 | Bulkhead Pattern | Isolate failures |
| 43 | Idempotency | Safe retries |
| 44 | Distributed Locking | Coordinate distributed workers |
| 45 | Saga Pattern | Distributed transaction management |
| 46 | Outbox Pattern | Reliable event publishing |
| 47 | Inbox Pattern | Reliable event consumption |
| 48 | Exactly Once Myth | Practical delivery semantics |
| 49 | Backpressure | Prevent overload |
| 50 | Service Mesh | Traffic/security/observability layer |

## Part 5: Cloud-Native Architecture

| No | Topic | Why It Matters |
|---:|---|---|
| 51 | Docker | Package applications consistently |
| 52 | Kubernetes | Container orchestration |
| 53 | Pods, Services, Deployments | K8s core objects |
| 54 | Ingress | HTTP routing to services |
| 55 | HPA/VPA | Autoscaling |
| 56 | ConfigMap/Secret | App configuration |
| 57 | Liveness/Readiness Probes | Health management |
| 58 | Rolling Deployment | Safe deployments |
| 59 | Blue-Green Deployment | Zero-downtime release |
| 60 | Canary Deployment | Gradual rollout |
| 61 | AWS Architecture Basics | Cloud services mapping |
| 62 | Multi-AZ Deployment | High availability |
| 63 | Disaster Recovery | Backup/failover planning |
| 64 | Infrastructure as Code | Repeatable infrastructure |

## Part 6: Observability and Reliability

| No | Topic | Why It Matters |
|---:|---|---|
| 65 | Logging | Debugging and audit |
| 66 | Metrics | Performance monitoring |
| 67 | Distributed Tracing | Request path visibility |
| 68 | SLI/SLO/SLA | Reliability goals |
| 69 | Alerting | Fast incident detection |
| 70 | Dashboards | Operational visibility |
| 71 | Error Budgets | Balance reliability and speed |
| 72 | Incident Response | Production recovery |
| 73 | Chaos Engineering | Failure testing |
| 74 | Capacity Planning | Predict scaling needs |

## Part 7: Performance and Low Latency

| No | Topic | Why It Matters |
|---:|---|---|
| 75 | Throughput vs Latency | Core performance trade-off |
| 76 | Connection Pooling | Efficient resource usage |
| 77 | Threading Models | Concurrency foundations |
| 78 | Async I/O | Better scalability |
| 79 | Batching | Improve throughput |
| 80 | Compression | Reduce network transfer |
| 81 | Memory Caching | Fast access |
| 82 | Hot Path Optimization | Critical low-latency flows |
| 83 | Queue Depth | Hidden latency indicator |
| 84 | Tail Latency | P99/P999 performance |
| 85 | Zero-Copy Concepts | High-performance data transfer |
| 86 | Kernel Bypass Concepts | Ultra-low-latency systems |

## Part 8: Real-Time Systems

| No | Topic | Why It Matters |
|---:|---|---|
| 87 | WebSockets | Chat, dashboards, live updates |
| 88 | Server-Sent Events | One-way live streaming |
| 89 | Long Polling | Legacy real-time pattern |
| 90 | Push Notifications | Mobile engagement |
| 91 | Presence System | Online/offline tracking |
| 92 | Live Location Tracking | Uber/Ola style systems |
| 93 | Live Comments/Reactions | Social apps |
| 94 | Streaming Architecture | Video/audio/live feeds |
| 95 | Trading Market Data | High-frequency updates |
| 96 | Real-Time Analytics | Metrics dashboards |

## Part 9: Security and Compliance

| No | Topic | Why It Matters |
|---:|---|---|
| 97 | Authentication | Identify users |
| 98 | Authorization | Control permissions |
| 99 | OAuth2/OIDC | Modern identity flows |
| 100 | JWT | Stateless token authentication |
| 101 | API Security | Protect endpoints |
| 102 | Encryption at Rest | Protect stored data |
| 103 | Encryption in Transit | Protect network data |
| 104 | Secrets Management | Avoid credential leaks |
| 105 | Audit Logging | Trace sensitive actions |
| 106 | PCI/Fintech Security Basics | Payment and banking systems |

## Part 10: Interview Design Problems

| No | Problem |
|---:|---|
| 1 | Design URL Shortener |
| 2 | Design Rate Limiter |
| 3 | Design Notification System |
| 4 | Design Chat System |
| 5 | Design WhatsApp |
| 6 | Design Instagram Feed |
| 7 | Design YouTube/Netflix |
| 8 | Design Uber/Ola |
| 9 | Design Food Delivery |
| 10 | Design Payment System |
| 11 | Design Wallet System |
| 12 | Design Fraud Detection System |
| 13 | Design Stock Trading Platform |
| 14 | Design Search Autocomplete |
| 15 | Design Distributed Cache |
| 16 | Design File Storage System |
| 17 | Design Metrics Monitoring System |
| 18 | Design Logging Platform |
| 19 | Design E-commerce Platform |
| 20 | Design Ticket Booking System |
| 21 | Design News Feed |
| 22 | Design Web Crawler |
| 23 | Design API Gateway |
| 24 | Design Kafka-like Event Platform |
| 25 | Design Real-Time Leaderboard |

## Part 11: Architect-Level Thinking

| No | Skill |
|---:|---|
| 1 | Requirement clarification |
| 2 | Capacity estimation |
| 3 | API design |
| 4 | Data model design |
| 5 | Component separation |
| 6 | Scaling reads |
| 7 | Scaling writes |
| 8 | Handling failures |
| 9 | Choosing consistency |
| 10 | Choosing storage |
| 11 | Async vs sync decision |
| 12 | Cost estimation |
| 13 | Deployment design |
| 14 | Observability planning |
| 15 | Security planning |
| 16 | Migration strategy |
| 17 | Multi-region design |
| 18 | DR strategy |
| 19 | Operational readiness |
| 20 | Interview storytelling |
