# 08 - CAP Theorem

## 1️⃣ Big Picture

CAP theorem explains trade-offs in distributed systems: under network partition, a system must choose between consistency and availability.

## 2️⃣ Fundamentals

Imagine two bank branches lose communication. Should both keep serving customers independently, or should one stop to avoid inconsistent balances?

## 3️⃣ Architecture Diagram

```text
Network Partition:
DB Node A   X   DB Node B

Choice 1: CP
- Keep consistency
- Reject some requests

Choice 2: AP
- Keep availability
- Allow temporary inconsistency
```

## 4️⃣ Component Breakdown

- Consistency: all nodes see same data.
- Availability: every request gets a non-error response.
- Partition tolerance: system continues despite network split.
- In distributed systems, partitions can happen, so the real choice is CP vs AP.

## 5️⃣ Data Flow / Request Flow

During normal state, system can be consistent and available. During partition, if nodes cannot communicate, you choose either reject requests to preserve consistency or accept requests and reconcile later.

## 6️⃣ Scaling & Performance

- Banking ledger prefers CP for money movement.
- Social likes/views may prefer AP.
- Shopping cart can often be AP with reconciliation.
- Inventory may need stronger consistency for limited stock.

## 7️⃣ Trade-offs & Design Decisions

- CP sacrifices availability during partition.
- AP sacrifices immediate consistency.
- Strong consistency is simpler mentally but costs latency and availability.
- Eventual consistency scales better but needs conflict handling.

## 8️⃣ Real-World Scenarios

- Payment debit cannot be double processed.
- Likes count can be eventually consistent.
- Cart updates can sync later.

## 9️⃣ Interview Perspective

Interviewers ask examples of CP/AP systems. Common mistake: saying choose all three during partition.

## 🔟 Quick Revision Notes

- CAP = Consistency, Availability, Partition tolerance.
- In distributed systems, partition tolerance is required.
- Real choice during partition: CP or AP.
- Critical money systems prefer consistency.
