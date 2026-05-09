# 14 - Distributed Locking

## 1️⃣ Big Picture

Distributed locking coordinates multiple machines so only one worker performs a critical operation at a time.

## 2️⃣ Fundamentals

Imagine multiple people trying to edit the same file. A lock allows only one editor at a time.

## 3️⃣ Architecture Diagram

```text
Worker A ----Worker B -----+--> Lock Service/Redis/ZooKeeper
Worker C ----/         |
                       v
                 Critical Section
```

## 4️⃣ Component Breakdown

- Lock key: resource identifier.
- TTL: lock expiry to avoid deadlock.
- Ownership token: proves who owns lock.
- Fencing token: prevents stale lock owner from writing.
- Lease renewal: extend lock while working.

## 5️⃣ Data Flow / Request Flow

Worker tries to acquire lock. If successful, it performs critical work. It releases lock after completion. If it crashes, TTL expires.

## 6️⃣ Scaling & Performance

- Use for rare coordination, not high-throughput hot paths.
- Keep lock duration short.
- Use TTL and fencing tokens.
- Prefer partitioned ownership when possible.

## 7️⃣ Trade-offs & Design Decisions

- Locks simplify coordination but reduce availability and throughput.
- Redis lock is simple but subtle under failures.
- ZooKeeper/etcd offer stronger coordination but more complexity.

## 8️⃣ Real-World Scenarios

- Worker pauses due to GC and lock expires; another worker takes over.
- Without fencing, old worker may still write stale result.
- Lock service failure blocks progress.

## 9️⃣ Interview Perspective

Interviewers ask when distributed locks are needed and risks. Common mistake: ignoring TTL and fencing token.

## 🔟 Quick Revision Notes

- Use locks carefully.
- Always use TTL.
- Fencing token prevents stale writes.
- Prefer idempotent design over locking when possible.
