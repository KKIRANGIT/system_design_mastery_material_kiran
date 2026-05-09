# 04 - CDN

## 1️⃣ Big Picture

CDN reduces latency by serving static and media content from edge locations near users instead of always hitting origin servers.

## 2️⃣ Fundamentals

Think of CDN like local grocery branches. Instead of everyone going to the main warehouse, users get common items from the nearest store.

## 3️⃣ Architecture Diagram

```text
User
 |
 v
Nearest CDN Edge
 |  cache hit
 v
Response

Cache miss:
User -> CDN Edge -> Origin Server -> Object Storage
```

## 4️⃣ Component Breakdown

- Edge Location: nearby server that caches content.
- Origin: source server/storage.
- Cache-Control: tells CDN how long to cache.
- TTL: time to live.
- Invalidation: remove stale content.

## 5️⃣ Data Flow / Request Flow

User requests image/video/static JS. DNS routes to nearest edge. If content exists in cache, CDN returns immediately. If not, CDN fetches from origin, caches, and returns.

## 6️⃣ Scaling & Performance

- Reduces origin load.
- Improves global latency.
- Use compression and image optimization.
- Use signed URLs for private content.

## 7️⃣ Trade-offs & Design Decisions

- Great for static content but tricky for dynamic/private data.
- Long TTL improves speed but risks stale content.
- Short TTL improves freshness but increases origin traffic.

## 8️⃣ Real-World Scenarios

- Viral video/image: CDN absorbs traffic.
- Origin outage: cached content may still be served.
- Wrong cache settings can expose private data.

## 9️⃣ Interview Perspective

Interviewers ask where CDN fits and what to cache. Common mistake: caching user-specific private responses without proper controls.

## 🔟 Quick Revision Notes

- CDN serves content near users.
- Best for static/media files.
- Cache hit is fast.
- Cache miss goes to origin.
- TTL/invalidation are key.
