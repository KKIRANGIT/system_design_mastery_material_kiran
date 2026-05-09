# Common System Design Interview Mistakes

## Mistake 1: Jumping Directly to Architecture

Bad:

```text
We will use Kafka, Redis, Kubernetes, microservices...
```

Good:

```text
Let me first clarify requirements and scale.
```

## Mistake 2: No Capacity Estimation

Interviewers need to see scale thinking.

Always estimate:

```text
Users
QPS
Storage
Bandwidth
Peak traffic
```

## Mistake 3: Wrong Database Choice Without Reason

Do not say:

```text
Use MongoDB because it is scalable.
```

Say:

```text
For transactional payments, I prefer relational DB because we need ACID guarantees.
For high-volume event logs, we can use append-only storage or NoSQL/time-series storage.
```

## Mistake 4: Ignoring Failure Cases

Always mention:

```text
What if service fails?
What if DB primary fails?
What if Kafka consumer fails?
What if duplicate request comes?
What if cache is stale?
```

## Mistake 5: Overusing Microservices

Microservices are not always better.

Use:

```text
For early stage, modular monolith is simpler.
At scale/team boundaries, we split into services by business capability.
```

## Mistake 6: Ignoring Consistency

For every system ask:

```text
Which data needs strong consistency?
Which data can be eventually consistent?
```

## Mistake 7: No Trade-offs

A top candidate explains why.

```text
Redis improves latency but introduces cache invalidation complexity.
Kafka improves decoupling but adds operational overhead.
Sharding improves write scale but makes cross-shard queries harder.
```

## Mistake 8: No Observability

Production systems need:

```text
Logs
Metrics
Traces
Alerts
Dashboards
SLOs
```

## Mistake 9: No Security

Mention:

```text
Authentication
Authorization
Rate limits
Encryption
Audit logs
Secrets management
```

## Mistake 10: Not Controlling Scope

If design is large, say:

```text
I will first design the core flow, then deep dive into scaling and reliability.
```
