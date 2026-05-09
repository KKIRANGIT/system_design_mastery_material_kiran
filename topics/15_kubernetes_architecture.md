# 15 - Kubernetes Architecture

## 1️⃣ Big Picture

Kubernetes runs and manages containers at scale with self-healing, service discovery, autoscaling, and rolling deployments.

## 2️⃣ Fundamentals

Think of Kubernetes like an automated data center manager. You tell desired state; it continuously works to maintain it.

## 3️⃣ Architecture Diagram

```text
Developer -> kubectl/API
              |
              v
        Kubernetes Control Plane
              |
              v
+----------------------------+
| Worker Nodes               |
| Pod A | Pod B | Pod C       |
| Service routes to pods     |
+----------------------------+
```

## 4️⃣ Component Breakdown

- Pod: smallest deployable unit.
- Deployment: manages replicas.
- Service: stable virtual endpoint.
- Ingress: external HTTP routing.
- ConfigMap/Secret: configuration.
- HPA: autoscaling.

## 5️⃣ Data Flow / Request Flow

Request hits ingress, routes to service, service load-balances to pods. Deployment ensures desired number of pod replicas. HPA adjusts replicas based on metrics.

## 6️⃣ Scaling & Performance

- Scale pods horizontally.
- Use readiness probes to avoid routing to unready pods.
- Use liveness probes to restart unhealthy pods.
- Use resource requests/limits.

## 7️⃣ Trade-offs & Design Decisions

- Kubernetes gives powerful orchestration but adds operational complexity.
- More replicas improve availability but increase cost.
- Too strict limits can cause OOM/restarts.

## 8️⃣ Real-World Scenarios

- Pod crashes: deployment creates replacement.
- Node fails: pods rescheduled.
- Bad rollout: rollback deployment.

## 9️⃣ Interview Perspective

Interviewers ask pod vs service vs deployment, readiness/liveness, autoscaling. Common mistake: thinking Kubernetes automatically fixes bad application design.

## 🔟 Quick Revision Notes

- K8s maintains desired state.
- Pod runs app.
- Service gives stable networking.
- Deployment manages replicas.
- Probes enable self-healing.
