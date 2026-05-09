# 07 - Database Sharding

## 1️⃣ Big Picture

Sharding splits a large database into smaller pieces so write throughput and storage can scale beyond one machine.

## 2️⃣ Fundamentals

Think of a huge school splitting students into multiple classrooms based on roll number. Each classroom handles a subset.

## 3️⃣ Architecture Diagram

```text
          App Service
              |
       Shard Router
       /     |            v      v       v
  Shard 1  Shard 2  Shard 3
 userId%3=0 userId%3=1 userId%3=2
```

## 4️⃣ Component Breakdown

- Shard key: field used to distribute data.
- Range sharding: ranges of values.
- Hash sharding: hash(key) decides shard.
- Directory-based: lookup table maps key to shard.
- Resharding: moving data when shards change.

## 5️⃣ Data Flow / Request Flow

Request arrives with userId/orderId. Router calculates shard. Query goes to one shard if key is known. Cross-shard queries are expensive.

## 6️⃣ Scaling & Performance

- Choose shard key based on query pattern.
- Avoid hot shards.
- Use consistent hashing for easier scaling.
- Keep cross-shard joins minimal.

## 7️⃣ Trade-offs & Design Decisions

- Hash sharding distributes evenly but range queries are harder.
- Range sharding supports range queries but risks hot partitions.
- Sharding improves scale but adds operational complexity.

## 8️⃣ Real-World Scenarios

- Celebrity user creates hot shard.
- Adding new shard requires data movement.
- Analytics across shards needs separate pipeline.

## 9️⃣ Interview Perspective

Interviewers ask when to shard and how to pick shard key. Common mistake: sharding too early or choosing bad shard key.

## 🔟 Quick Revision Notes

- Sharding scales writes/storage.
- Shard key is critical.
- Cross-shard operations are hard.
- Avoid hot partitions.
