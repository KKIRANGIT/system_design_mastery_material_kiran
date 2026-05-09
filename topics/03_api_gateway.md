# 03 - API Gateway

## 1️⃣ Big Picture

API Gateway is the controlled front door for backend services. It centralizes routing, authentication, rate limiting, request transformation, and sometimes aggregation.

## 2️⃣ Fundamentals

Imagine a shopping mall security gate. Customers enter from one place, security checks them, then routes them to the right shop.

## 3️⃣ Architecture Diagram

```text
Client
  |
  v
+-------------------+
|    API Gateway    |
| Auth | Routing    |
| Rate Limit | Logs |
+-------------------+
 |        |        |
 v        v        v
User    Order    Payment
Svc     Svc      Svc
```

## 4️⃣ Component Breakdown

- Routing: maps paths to services.
- Authentication: validates JWT/session.
- Authorization: checks access.
- Rate limiting: protects backend.
- Aggregation: combines multiple service responses.
- Observability: logs, metrics, tracing.

## 5️⃣ Data Flow / Request Flow

Client sends request to gateway. Gateway validates token, applies rate limit, attaches correlation ID, routes to service, returns response.

## 6️⃣ Scaling & Performance

- Gateway must be horizontally scalable.
- Use caching for common metadata/auth introspection.
- Avoid too much business logic in gateway.
- Keep gateway stateless.

## 7️⃣ Trade-offs & Design Decisions

- Centralized policy is simpler but gateway can become bottleneck.
- Backend-for-frontend gives UI-specific APIs but increases number of gateways.
- Service mesh can handle service-to-service concerns, gateway handles external traffic.

## 8️⃣ Real-World Scenarios

- Invalid token: gateway rejects before service.
- Order service down: gateway returns controlled error.
- Heavy traffic from one user: gateway rate limits.

## 9️⃣ Interview Perspective

Interviewers ask API Gateway vs Load Balancer. LB distributes traffic; gateway understands APIs and policies. Common mistake: putting all business logic in gateway.

## 🔟 Quick Revision Notes

- Gateway = smart API front door.
- Handles auth, routing, throttling, logging.
- Keep it stateless and scalable.
- Do not overload it with domain logic.
