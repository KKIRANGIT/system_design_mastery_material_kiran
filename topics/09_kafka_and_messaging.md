# 09 - Kafka and Messaging

## 1️⃣ Big Picture

Messaging decouples services and enables asynchronous, reliable, high-throughput event processing.

## 2️⃣ Fundamentals

Think of Kafka like a durable railway track. Producers put events on tracks, consumers read them at their own speed.

## 3️⃣ Architecture Diagram

```text
Producer Services
   |
   v
+----------------+
| Kafka Topic    |
| P0 | P1 | P2    |
+----------------+
   |      |
   v      v
Consumer Group A
Consumer Group B
```

## 4️⃣ Component Breakdown

- Producer: writes events.
- Topic: event category.
- Partition: ordered log segment.
- Consumer group: parallel event readers.
- Offset: consumer read position.
- Broker: Kafka server.
- Retention: how long events are stored.

## 5️⃣ Data Flow / Request Flow

Service publishes event to topic. Kafka appends event to a partition. Consumers poll events, process them, and commit offsets.

## 6️⃣ Scaling & Performance

- Add partitions to increase parallelism.
- Use key-based partitioning for ordering per entity.
- Tune batch size, linger, compression.
- Monitor lag.

## 7️⃣ Trade-offs & Design Decisions

- Kafka is great for event streams but operationally complex.
- Queues are simpler for task processing.
- Ordering only guaranteed within partition.
- At-least-once delivery requires idempotent consumers.

## 8️⃣ Real-World Scenarios

- Consumer crash: resumes from last committed offset.
- Poison message: send to DLQ or retry topic.
- Broker failure: replication protects data.

## 9️⃣ Interview Perspective

Interviewers ask Kafka vs queue, partitioning, ordering, consumer groups, exactly-once. Common mistake: assuming global ordering.

## 🔟 Quick Revision Notes

- Kafka = durable distributed log.
- Partitions enable scale.
- Ordering is per partition.
- Consumers track offsets.
- Always design idempotent consumers.
