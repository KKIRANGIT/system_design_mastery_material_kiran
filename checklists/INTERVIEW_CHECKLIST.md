# System Design Interview Checklist

## Before Drawing

```text
[ ] Clarified functional requirements
[ ] Clarified non-functional requirements
[ ] Confirmed scale assumptions
[ ] Identified read-heavy/write-heavy nature
[ ] Identified consistency requirements
```

## Architecture

```text
[ ] Client/web/mobile shown
[ ] DNS/CDN/LB/API Gateway considered
[ ] Services separated by domain
[ ] Database chosen with reason
[ ] Cache placed correctly
[ ] Queue/Kafka used for async flows
[ ] Object storage used for files/media
[ ] Search index used when needed
```

## Data

```text
[ ] Tables/entities/documents listed
[ ] Indexes mentioned
[ ] Sharding key considered
[ ] Replication considered
[ ] Data retention considered
[ ] Backups considered
```

## Reliability

```text
[ ] Timeouts
[ ] Retries with backoff
[ ] Circuit breaker
[ ] Idempotency
[ ] DLQ
[ ] Health checks
[ ] Multi-AZ
[ ] Failover
```

## Performance

```text
[ ] Hot path optimized
[ ] Cache strategy explained
[ ] Read scaling explained
[ ] Write scaling explained
[ ] Async processing used
[ ] P95/P99 latency considered
```

## Observability

```text
[ ] Logs
[ ] Metrics
[ ] Traces
[ ] Alerts
[ ] Dashboards
[ ] SLO/SLA
```

## Security

```text
[ ] Authentication
[ ] Authorization
[ ] Rate limiting
[ ] Encryption in transit
[ ] Encryption at rest
[ ] Audit logs
[ ] Secrets management
```

## Final Interview Summary

End with:

```text
This design handles the core use case using stateless services, scalable storage, caching for hot reads, queues for async work, and reliability patterns like retries, idempotency, DLQ, and observability. Main trade-off is between consistency, latency, and operational complexity.
```
