# System Design Interview Answer Framework

## 1. Clarify Requirements

Start with:

```text
Before jumping into design, I want to clarify the scope.
Are we designing for web, mobile, or both?
What are the core features?
What scale should we assume?
Do we need strong consistency or eventual consistency?
```

## 2. Define Functional Requirements

Example for chat:

```text
- Send one-to-one messages
- Send group messages
- Show online/offline presence
- Store message history
- Deliver push notifications
```

## 3. Define Non-Functional Requirements

```text
- Low latency message delivery
- High availability
- Horizontal scalability
- Durable message storage
- Eventually consistent presence
- Secure communication
```

## 4. Capacity Estimation

Use simple numbers:

```text
DAU = 10M
Messages/user/day = 50
Total messages/day = 500M
Average messages/sec = 500M / 86400 ≈ 5.8K/sec
Peak = 5x = 29K/sec
```

## 5. API Design

```http
POST /v1/messages
GET  /v1/conversations/{id}/messages?cursor=xxx
POST /v1/groups
GET  /v1/users/{id}/presence
```

## 6. Data Model

```text
User(id, name, status)
Conversation(id, type)
Message(id, conversationId, senderId, content, createdAt)
DeliveryStatus(messageId, userId, status)
```

## 7. High-Level Architecture

```text
Client
  |
API Gateway
  |
Chat Service
  |
  +--> Message DB
  +--> Redis Presence
  +--> Kafka
          |
          v
   Notification Worker
```

## 8. Deep Dive

Choose 1-2 critical parts:

```text
- Message delivery
- Presence system
- Data partitioning
- WebSocket scaling
- Offline delivery
```

## 9. Scale and Reliability

Discuss:

```text
- Stateless services behind load balancer
- Sharding by userId/conversationId
- Kafka for async processing
- Redis for presence
- DLQ for failed notifications
- Multi-AZ deployment
```

## 10. Trade-offs

Use mature language:

```text
I choose eventual consistency for presence because showing online/offline with slight delay is acceptable.
But message persistence should be durable before acknowledging send success.
```

## Golden Interview Flow

```text
Requirements
  -> Estimation
  -> APIs
  -> Data Model
  -> High-Level Design
  -> Deep Dive
  -> Scale
  -> Reliability
  -> Trade-offs
```
