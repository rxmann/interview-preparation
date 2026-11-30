# System Design: WebSockets, SSE, and Polling

> Part of the [System Design](../index.md) series.

---

## The Problem

HTTP is request-response: the client asks, the server answers, the connection closes (or returns to idle). For real-time features — live chat, notifications, collaborative editing, live dashboards — the server needs to push data to the client without the client asking first.

There are three main approaches, each with different tradeoffs.

---

## Short Polling

The client sends a request every N seconds asking "anything new?"

```
Client → Server: GET /messages (t=0)
Server → Client: [] (empty)
Client → Server: GET /messages (t=5)
Server → Client: [] (empty)
Client → Server: GET /messages (t=10)
Server → Client: [{id: 1, text: "hi"}]
```

**Pros:** dead simple, works everywhere, stateless.

**Cons:** high latency (up to N seconds), wasteful (mostly empty responses), burns server resources with constant requests. With 10,000 clients polling every 5 seconds, that's 2,000 req/s of pure overhead.

**Use when:** low-traffic dashboards where stale data is acceptable, or when simpler infrastructure outweighs real-time needs.

---

## Long Polling

The client sends a request; the server holds the connection open until there's data to send (or a timeout expires). When the server responds, the client immediately issues the next request.

```
Client → Server: GET /messages (holds connection open)
                 ... server waits ...
Server → Client: [{id: 1, text: "hi"}]  (data arrives, respond immediately)
Client → Server: GET /messages (reconnects immediately)
```

**Pros:** lower latency than short polling (data arrives within milliseconds of being ready), simpler than WebSockets (plain HTTP).

**Cons:** many concurrent open connections can exhaust server thread/process capacity; still creates one new HTTP connection per message cycle.

**Use when:** reasonable real-time latency needed but WebSockets add complexity; works through aggressive firewalls and proxies.

---

## Server-Sent Events (SSE)

SSE is a one-directional channel from server to client over a persistent HTTP connection. The server streams `text/event-stream` chunks; the client reads them with the `EventSource` API.

```
Client → Server: GET /events (Upgrade: text/event-stream)
Server → Client: data: {"type": "message", "text": "hello"}\n\n
Server → Client: data: {"type": "typing", "user": "alice"}\n\n
Server → Client: data: {"type": "message", "text": "world"}\n\n
...
```

**Browser API:**
```javascript
const es = new EventSource('/events');
es.onmessage = (event) => console.log(JSON.parse(event.data));
```

**Pros:**
- Built-in reconnection — `EventSource` automatically reconnects if the connection drops, using the `Last-Event-ID` header to resume from where it left off
- Works over HTTP/1.1 and HTTP/2
- Passes through most proxies and firewalls (plain HTTP)
- Simple to implement server-side (stream newline-delimited data)

**Cons:**
- One-directional — the client can only receive, not send over the same connection (needs separate POST calls for client-to-server)
- Limited to text; binary data must be base64-encoded
- HTTP/1.1 browsers have a limit of 6 SSE connections per domain

**Use when:** notifications, live feeds, dashboards — anything where data flows primarily from server to client. Chat notifications, election results, sports scores.

---

## WebSockets

WebSockets establish a full-duplex, persistent, bidirectional connection over a single TCP connection. The upgrade happens over HTTP:

```
Client → Server: GET /ws HTTP/1.1
                 Upgrade: websocket
                 Connection: Upgrade
                 Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==

Server → Client: HTTP/1.1 101 Switching Protocols
                 Upgrade: websocket
                 Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

After the upgrade, both sides can send frames at any time. The connection stays open until explicitly closed.

**Browser API:**
```javascript
const ws = new WebSocket('wss://api.example.com/ws');
ws.onmessage = (event) => console.log(event.data);
ws.send(JSON.stringify({ type: 'message', text: 'hello' }));
```

**Pros:**
- True bidirectional, low-latency communication
- Very low per-message overhead (2–10 byte frame header vs HTTP headers)
- Supports binary frames natively
- Sub-10ms latency possible

**Cons:**
- Stateful — the server must track open connections; horizontal scaling needs a pub/sub backend (Redis) so any server can push to any client
- Harder to pass through some proxies, CDNs, and firewalls (port 443 is fine; port 80 sometimes blocked)
- No built-in reconnection — the application must implement it
- Load balancing requires sticky sessions or a shared connection registry

**Use when:** real-time bidirectional communication — live chat, multiplayer games, collaborative editing (Figma, Google Docs), live trading platforms.

---

## Scaling WebSockets

The key challenge: if a client connects to Server A, and a message should be delivered to that client, the message might arrive at Server B.

**Standard pattern — pub/sub backend:**

```mermaid
graph LR
    C1[Client 1] -->|WS| S1[Server 1]
    C2[Client 2] -->|WS| S2[Server 2]
    S1 <-->|subscribe/publish| R[(Redis Pub/Sub)]
    S2 <-->|subscribe/publish| R
```

Each server subscribes to channels for its connected clients. When a message needs to be delivered, it's published to the channel; whichever server has the client receives it and pushes it over the open WebSocket.

---

## Comparison

| | Short Polling | Long Polling | SSE | WebSockets |
|---|---|---|---|---|
| Direction | Client → Server | Client → Server | Server → Client | Bidirectional |
| Latency | High (interval) | Low | Low | Very low |
| Overhead | High | Medium | Low | Very low |
| Reconnection | App handles | App handles | Built-in | App handles |
| Browser support | Universal | Universal | Universal | Universal |
| Proxy-friendly | Yes | Yes | Yes | Usually |
| Stateful server | No | Somewhat | Yes | Yes |
| Binary support | Via base64 | Via base64 | Via base64 | Native |
| Use case | Simple dashboards | Fallback | Notifications, feeds | Chat, games, collab |
