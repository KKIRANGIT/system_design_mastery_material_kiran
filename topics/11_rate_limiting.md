# 11 - Rate Limiting

## 1️⃣ Big Picture

Rate limiting protects services from abuse, accidental overload, and unfair usage by controlling how many requests a user/client can make.

## 2️⃣ Fundamentals

Think of it like a water tap regulator. It allows steady flow but prevents flooding.

## 3️⃣ Architecture Diagram

```text
Client
  |
  v
API Gateway
  |
  v
Rate Limiter --> Redis Counter/Token Bucket
  |
  +-- allowed --> Service
  |
  +-- rejected --> 429 Too Many Requests
```

## 4️⃣ Component Breakdown

- Fixed window: simple counter per time window.
- Sliding window: smoother but more storage.
- Token bucket: allows bursts with average limit.
- Leaky bucket: smooth constant output.
- Redis: common shared store.

## 5️⃣ Data Flow / Request Flow

Request arrives. Gateway checks user/IP/API key quota. If allowed, forward. If not, return 429 with retry-after.

## 6️⃣ Scaling & Performance

- Use distributed Redis/cluster for shared limits.
- Apply per user, per IP, per API key, per endpoint.
- Keep limiter fast and close to edge.
- Use local cache for extreme performance.

## 7️⃣ Trade-offs & Design Decisions

- Fixed window is simple but bursty at boundaries.
- Sliding window is accurate but heavier.
- Token bucket handles bursts well.
- Central Redis is consistent but can become bottleneck.

## 8️⃣ Real-World Scenarios

- Bot attacks login endpoint.
- Premium users need higher limits.
- Redis down: fail-open or fail-closed depending on risk.

## 9️⃣ Interview Perspective

Interviewers ask token bucket, sliding window, distributed rate limiter. Common mistake: only limiting by IP.

## 🔟 Quick Revision Notes

- Protects backend.
- Return HTTP 429.
- Token bucket is common.
- Use Redis for distributed counters.
- Decide fail-open vs fail-closed.
