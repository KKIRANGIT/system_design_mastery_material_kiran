# Reusable ASCII Architecture Diagrams

## Basic Web System

```text
User -> DNS -> CDN -> Load Balancer -> App Servers -> DB
```

## Microservices

```text
Client
  |
API Gateway
  |
  +--> User Service -> User DB
  +--> Order Service -> Order DB
  +--> Payment Service -> Payment DB
```

## Cache-Aside

```text
Service -> Cache
   |        |
   | hit    | miss
   v        v
Return     DB -> Cache -> Return
```

## Async Queue

```text
Service -> Queue/Kafka -> Worker -> DB/External API
```

## Kafka

```text
Producer -> Topic[Partition-0, Partition-1, Partition-2] -> Consumer Group
```

## Read Replicas

```text
          Write
            |
            v
        Primary DB
          /     \
         v       v
   Replica 1   Replica 2
      ^           ^
      |           |
     Reads       Reads
```

## Sharding

```text
Router
 | userId hash
 +--> Shard 1
 +--> Shard 2
 +--> Shard 3
```

## Observability

```text
Services -> Logs
         -> Metrics
         -> Traces
              |
              v
       Dashboards + Alerts
```

## Multi-Region

```text
Users -> Global DNS
          |
          +--> Region A
          |      LB -> App -> DB
          |
          +--> Region B
                 LB -> App -> DB
```
