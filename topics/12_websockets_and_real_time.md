# 12 - WebSockets and Real-Time

## 1️⃣ Big Picture

WebSockets keep a persistent connection between client and server for low-latency bidirectional communication.

## 2️⃣ Fundamentals

Think of HTTP like sending letters. WebSocket is like keeping a phone call open.

## 3️⃣ Architecture Diagram

```text
Client App
   |
   | WebSocket Connection
   v
WebSocket Gateway
   |
   v
Pub/Sub Broker
   |
   +--> Chat Service
   +--> Notification Service
   +--> Presence Service
```

## 4️⃣ Component Breakdown

- Persistent connection: stays open.
- Bidirectional: client and server both send.
- Connection manager: tracks connected users.
- Pub/sub: routes messages across server instances.
- Heartbeat: detects dead connections.

## 5️⃣ Data Flow / Request Flow

Client connects and authenticates. Gateway stores connection mapping userId -> connectionId. Message arrives, service publishes event, gateway pushes to target user.

## 6️⃣ Scaling & Performance

- Use multiple WebSocket gateways.
- Store connection mapping in Redis or in-memory with consistent routing.
- Use pub/sub to deliver across nodes.
- Monitor connection count, memory, fanout.

## 7️⃣ Trade-offs & Design Decisions

- WebSockets are real-time but stateful.
- Scaling requires connection management.
- SSE is simpler for one-way server-to-client.
- Polling is simpler but inefficient.

## 8️⃣ Real-World Scenarios

- User switches network: reconnect logic needed.
- Gateway crashes: clients reconnect.
- Large group chat: fanout can overload server.

## 9️⃣ Interview Perspective

Interviewers ask WebSocket vs polling vs SSE, and how to scale connections. Common mistake: treating WebSocket services as stateless like REST.

## 🔟 Quick Revision Notes

- WebSocket = persistent two-way connection.
- Needs connection tracking.
- Use pub/sub for multi-node delivery.
- Heartbeats detect dead clients.
