# 02 - Load Balancer

## 1️⃣ Big Picture

Load balancers distribute traffic across multiple servers so one server does not become overloaded and the system remains available when instances fail.

## 2️⃣ Fundamentals

Think of a load balancer like a traffic police officer. Users arrive, and the LB sends each request to a healthy backend server.

## 3️⃣ Architecture Diagram

```text
Users
  |
  v
DNS
  |
  v
+----------------+
| Load Balancer  |
+----------------+
 |      |      |
 v      v      v
App1   App2   App3
 |      |      |
 +------v------+
        DB
```

## 4️⃣ Component Breakdown

- L4 Load Balancer: works at TCP/UDP level, faster, less application awareness.
- L7 Load Balancer: works at HTTP level, can route by path/header/cookie.
- Health Checks: detect unhealthy instances.
- Algorithms: round robin, least connections, weighted, consistent hashing.

## 5️⃣ Data Flow / Request Flow

Client request reaches LB. LB checks routing rules and health of servers. It forwards request to one backend. Backend processes and returns response through LB.

## 6️⃣ Scaling & Performance

- Horizontal scaling: add more app instances behind LB.
- Use health checks to remove bad nodes.
- Use connection draining during deployment.
- Use sticky sessions only when required; prefer stateless services.

## 7️⃣ Trade-offs & Design Decisions

- L4 is faster but less intelligent.
- L7 is flexible but adds processing overhead.
- Sticky sessions simplify session state but reduce balanced distribution.
- Stateless app + shared session store is more scalable.

## 8️⃣ Real-World Scenarios

- App instance crashes: LB stops routing after failed health checks.
- Sudden traffic spike: autoscaling adds more instances.
- Bad deployment: connection draining avoids dropping active requests.

## 9️⃣ Interview Perspective

Interviewers ask L4 vs L7, algorithms, health checks, sticky sessions, and how LB improves availability. Common mistake: ignoring state/session management.

## 🔟 Quick Revision Notes

- LB distributes traffic.
- Removes unhealthy instances.
- Enables horizontal scaling.
- L4 = transport, L7 = HTTP/application.
- Prefer stateless app servers.
