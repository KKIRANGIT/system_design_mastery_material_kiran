# System Design Answer Template

## 1. Problem Statement

We are designing:

```text
<system name>
```

## 2. Functional Requirements

```text
-
-
-
```

## 3. Non-Functional Requirements

```text
- Availability:
- Latency:
- Consistency:
- Scale:
- Security:
```

## 4. Capacity Estimation

```text
DAU:
Requests/user/day:
Average QPS:
Peak QPS:
Storage/day:
Retention:
```

## 5. API Design

```http
POST /v1/...
GET  /v1/...
```

## 6. Data Model

```text
Table/Collection:
- id
- fields
- indexes
```

## 7. High-Level Architecture

```text
Client -> LB -> API Gateway -> Services -> Cache/DB/Queue
```

## 8. Deep Dive

Choose critical component:

```text
-
-
```

## 9. Scaling Strategy

```text
Read scaling:
Write scaling:
Cache:
Sharding:
Async:
```

## 10. Reliability

```text
Retries:
Timeout:
Circuit breaker:
DLQ:
Failover:
Backups:
```

## 11. Observability

```text
Logs:
Metrics:
Traces:
Alerts:
Dashboards:
```

## 12. Trade-offs

```text
Choice:
Why:
Pros:
Cons:
Alternative:
```
