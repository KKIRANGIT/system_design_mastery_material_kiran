# 18 - Low-Latency Systems

## 1️⃣ Big Picture

Low-latency systems optimize the critical path so responses/events are processed in microseconds or milliseconds.

## 2️⃣ Fundamentals

Think of a Formula 1 pit stop. Every movement is optimized; unnecessary steps are removed from the hot path.

## 3️⃣ Architecture Diagram

```text
Market/Event Source
      |
      v
Fast Ingestion
      |
      v
In-Memory Processing
      |
      v
Decision Engine
      |
      v
Async Persistence/Analytics
```

## 4️⃣ Component Breakdown

- Hot path: critical latency-sensitive flow.
- Cold path: non-urgent processing.
- In-memory data: avoid disk/network.
- Batching: improves throughput but may add latency.
- P99 latency: tail performance matters.

## 5️⃣ Data Flow / Request Flow

Event enters system, is parsed quickly, processed in memory, decision emitted. Persistence/logging happens asynchronously if acceptable.

## 6️⃣ Scaling & Performance

- Keep hot path small.
- Avoid blocking I/O.
- Preload reference data.
- Use efficient serialization.
- Pin critical services close to data source.

## 7️⃣ Trade-offs & Design Decisions

- Lower latency often reduces flexibility and increases complexity.
- Async persistence is fast but risks data loss if not designed carefully.
- Batching improves throughput but may increase per-message latency.

## 8️⃣ Real-World Scenarios

- GC pause increases tail latency.
- Network hop adds milliseconds.
- Logging synchronously slows critical flow.

## 9️⃣ Interview Perspective

Interviewers ask throughput vs latency and how to reduce p99. Common mistake: optimizing average latency only.

## 🔟 Quick Revision Notes

- Optimize hot path.
- Avoid blocking calls.
- Measure P95/P99/P999.
- Keep data in memory where possible.
- Async non-critical work.
