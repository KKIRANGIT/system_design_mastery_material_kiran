# 17 - High Availability and Fault Tolerance

## 1️⃣ Big Picture

High availability keeps systems running despite failures. Fault tolerance means the system continues operating when components fail.

## 2️⃣ Fundamentals

Imagine a city with multiple roads, backup power, and emergency teams. One road/power line can fail, but life continues.

## 3️⃣ Architecture Diagram

```text
Users
  |
  v
Global DNS / Traffic Manager
  |
  +--> Region A
  |      LB -> App -> DB Primary
  |
  +--> Region B
         LB -> App -> DB Replica/Primary
```

## 4️⃣ Component Breakdown

- Redundancy: multiple instances.
- Failover: switch to healthy component.
- Multi-AZ: survive zone failure.
- Multi-region: survive regional failure.
- RPO: acceptable data loss.
- RTO: acceptable recovery time.

## 5️⃣ Data Flow / Request Flow

Traffic goes to healthy region/AZ. Load balancers remove unhealthy instances. Replicated DB allows failover. Monitoring detects failure and triggers response.

## 6️⃣ Scaling & Performance

- Remove single points of failure.
- Use health checks and auto-restart.
- Use backups and tested restores.
- Use graceful degradation.

## 7️⃣ Trade-offs & Design Decisions

- Active-active improves availability but increases consistency complexity.
- Active-passive is simpler but has failover delay.
- Multi-region improves resilience but costs more.

## 8️⃣ Real-World Scenarios

- DB primary fails: promote replica.
- Region fails: DNS/traffic manager shifts users.
- Cache fails: service degrades but continues from DB.

## 9️⃣ Interview Perspective

Interviewers ask how to make a system highly available. Common mistake: saying add more servers but ignoring database and dependency failures.

## 🔟 Quick Revision Notes

- HA removes single points of failure.
- Use redundancy + failover.
- Define RPO/RTO.
- Test disaster recovery.
