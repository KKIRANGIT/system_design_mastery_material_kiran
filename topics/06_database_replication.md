# 06 - Database Replication

## 1️⃣ Big Picture

Replication copies data from one database node to others for high availability and read scaling.

## 2️⃣ Fundamentals

Imagine a main office and branch offices. The main office receives updates; branches keep copies for faster local reads.

## 3️⃣ Architecture Diagram

```text
          Writes
Client -----> Primary DB
                |
                | replication
                v
        +---------------+
        | Read Replica1 |
        | Read Replica2 |
        +---------------+
                ^
                |
              Reads
```

## 4️⃣ Component Breakdown

- Primary: accepts writes.
- Replica: copies data and serves reads.
- Sync replication: safer but slower.
- Async replication: faster but may lag.
- Replica lag: delay between primary and replica.

## 5️⃣ Data Flow / Request Flow

Writes go to primary. Primary commits and sends changes to replicas. Reads can go to replicas. If primary fails, replica can be promoted.

## 6️⃣ Scaling & Performance

- Use replicas for read-heavy workloads.
- Monitor replication lag.
- Use primary for read-after-write critical reads.
- Use multi-AZ replicas for availability.

## 7️⃣ Trade-offs & Design Decisions

- Async replication improves latency but risks stale reads.
- Sync replication improves durability but slows writes.
- Many replicas improve reads but increase replication load.

## 8️⃣ Real-World Scenarios

- User updates profile then immediately reads old data from replica.
- Primary failure requires failover.
- Replica lag can break business flows.

## 9️⃣ Interview Perspective

Interviewers ask how to scale DB reads and handle primary failure. Common mistake: ignoring replica lag.

## 🔟 Quick Revision Notes

- Primary handles writes.
- Replicas scale reads.
- Async = faster but stale risk.
- Sync = safer but slower.
- Watch replica lag.
