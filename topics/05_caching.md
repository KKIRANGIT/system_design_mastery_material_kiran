# 05 - Caching

## 1️⃣ Big Picture

Caching stores frequently accessed data in fast storage to reduce latency and database load.

## 2️⃣ Fundamentals

Think of cache like keeping frequently used books on your desk instead of going to the library every time.

## 3️⃣ Architecture Diagram

```text
Client
  |
  v
Service
  |
  +--> Redis Cache
  |      |
  |   hit -> return
  |
  +--> DB on miss
          |
          v
      store in cache
```

## 4️⃣ Component Breakdown

- Cache-aside: app checks cache first, then DB.
- Write-through: write cache and DB together.
- Write-behind: write cache first, DB later.
- TTL: auto-expire data.
- Eviction: LRU/LFU when memory is full.

## 5️⃣ Data Flow / Request Flow

Request comes to service. Service checks cache by key. On hit, return fast. On miss, fetch DB, store in cache, return response.

## 6️⃣ Scaling & Performance

- Cache hot data.
- Use TTL to control staleness.
- Prevent cache stampede with locking/request coalescing.
- Use consistent hashing in distributed cache.

## 7️⃣ Trade-offs & Design Decisions

- Cache-aside is simple but can return stale data.
- Write-through is consistent but slower writes.
- Write-behind is fast but risks data loss.
- Too much caching can create correctness bugs.

## 8️⃣ Real-World Scenarios

- Cache node down: fallback to DB, but DB may get overloaded.
- Hot key: one key gets too much traffic.
- Stampede: many requests miss at same time.

## 9️⃣ Interview Perspective

Interviewers ask cache patterns, invalidation, Redis use cases, and cache failures. Common mistake: saying cache solves all performance problems.

## 🔟 Quick Revision Notes

- Cache reduces latency and DB load.
- Main challenge: invalidation and staleness.
- Use cache-aside for common read-heavy cases.
- Protect against stampede and hot keys.
