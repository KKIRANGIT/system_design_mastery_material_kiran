# 01 - Monolith vs Microservices

## 1️⃣ Big Picture

Applications start simple as monoliths, but as teams, features, and traffic grow, we may split them into independently deployable services.

## 2️⃣ Fundamentals

Monolith means one deployable unit containing many modules. Microservices means multiple small services, each owning a business capability and usually its own data.

## 3️⃣ Architecture Diagram

```text
Client
  |
  v
+-----------------------------+
|        Monolith App          |
| UI/API + Order + Payment DB |
+-----------------------------+

Client
  |
  v
API Gateway
  |
  +--> User Service --> User DB
  +--> Order Service --> Order DB
  +--> Payment Service --> Payment DB
  +--> Notification Service --> Queue
```

## 4️⃣ Component Breakdown

- Monolith: simple deployment, easy local development, shared DB, but harder to scale independently.
- Microservices: independent deployment and scaling, but adds network, observability, consistency, and DevOps complexity.
- API Gateway: single entry point for microservices.
- Service DB: each service owns its data.
- Queue/Kafka: decouples services.

## 5️⃣ Data Flow / Request Flow

Request enters gateway, routes to the correct service, service may call another service or publish event. For example, order service creates order and publishes OrderCreated event for payment/inventory/notification.

## 6️⃣ Scaling & Performance

- Start with monolith when team/product is small.
- Move to modular monolith before microservices.
- Split services by business capability, not by technical layer.
- Scale hot services independently.

## 7️⃣ Trade-offs & Design Decisions

- Monolith is simpler but can become a bottleneck.
- Microservices scale teams and components but create distributed system problems.
- Shared database is easy but creates tight coupling.
- Database-per-service improves autonomy but needs eventual consistency.

## 8️⃣ Real-World Scenarios

- Payment service down: order should not fully fail if payment can be retried asynchronously.
- Network failures between services require timeout/retry/circuit breaker.
- Distributed tracing is mandatory to debug cross-service issues.

## 9️⃣ Interview Perspective

Interviewers ask when to use microservices, how to split services, and how to handle distributed transactions. Common mistake: saying microservices are always better.

## 🔟 Quick Revision Notes

- Monolith first for simplicity.
- Microservices when scale/team/domain complexity demands it.
- Split by business capability.
- Distributed systems require observability, retries, idempotency, and consistency strategy.
