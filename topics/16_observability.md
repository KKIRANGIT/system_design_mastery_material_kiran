# 16 - Observability

## 1️⃣ Big Picture

Observability helps understand what is happening inside production systems using logs, metrics, and traces.

## 2️⃣ Fundamentals

Imagine a hospital ICU. Logs are notes, metrics are vital signs, traces are patient journey across departments.

## 3️⃣ Architecture Diagram

```text
User Request
    |
    v
API Gateway --traceId--> Service A --traceId--> Service B
    |                     |                    |
    v                     v                    v
  Logs                 Metrics              Traces
    \                    |                    /
     v                   v                   v
        Dashboard + Alerts + Incident Response
```

## 4️⃣ Component Breakdown

- Logs: detailed event records.
- Metrics: numeric time-series measurements.
- Traces: end-to-end request path.
- Correlation ID: connects logs across services.
- SLI/SLO: reliability measurement.

## 5️⃣ Data Flow / Request Flow

Every request gets trace/correlation ID. Services emit logs, metrics, and spans. Monitoring tools aggregate and alert on anomalies.

## 6️⃣ Scaling & Performance

- Monitor golden signals: latency, traffic, errors, saturation.
- Use structured JSON logs.
- Sample traces at high traffic.
- Alert on symptoms, not noise.

## 7️⃣ Trade-offs & Design Decisions

- More logs help debugging but cost more.
- High-cardinality metrics can overload monitoring.
- Tracing gives deep visibility but adds overhead.

## 8️⃣ Real-World Scenarios

- Payment failures spike: alert fires.
- One service has high p99 latency: trace identifies slow DB call.
- Customer complaint: correlation ID finds request path.

## 9️⃣ Interview Perspective

Interviewers ask how to debug distributed systems. Common mistake: only mentioning logs and ignoring metrics/traces.

## 🔟 Quick Revision Notes

- Observability = logs + metrics + traces.
- Golden signals: latency, traffic, errors, saturation.
- Use correlation IDs.
- Alert on user-impacting symptoms.
