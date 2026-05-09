# System Design Terminology

| Term | Simple Meaning |
|---|---|
| QPS | Queries/requests per second |
| Latency | Time taken for one request |
| Throughput | Work handled per second |
| P99 | 99% of requests are faster than this value |
| Availability | System is usable when needed |
| Durability | Data survives failures |
| Consistency | All users see correct/latest data |
| Partition | Network split or data split depending on context |
| Replication | Copy data to multiple nodes |
| Sharding | Split data across nodes |
| Idempotency | Same request repeated gives same safe result |
| Backpressure | Slow down input when system is overloaded |
| DLQ | Dead letter queue for failed messages |
| SLO | Reliability target |
| SLA | Customer-facing reliability promise |
| RPO | Maximum acceptable data loss |
| RTO | Maximum acceptable recovery time |
| Hot Key | One key gets too much traffic |
| Hot Partition | One shard receives too much traffic |
| Fanout | One event/message sent to many recipients |
| Eventual Consistency | Data becomes consistent after delay |
