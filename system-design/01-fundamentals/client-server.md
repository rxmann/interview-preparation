# System Design: Client-Server Architecture

> Part of the [System Design](../index.md) series.

---

## What It Is

Client-server is the foundational model of networked communication. A **client** initiates a request; a **server** receives it, processes it, and sends a response. The client and server are separate processes — usually on separate machines — communicating over a network protocol.

```mermaid
flowchart LR
    C([Client]) -->|request| S[Server]
    S -->|response| C
```

**Client** — anything that initiates a request. A browser, a mobile app, another service (in microservices, every service is both a client and a server).

**Server** — a process listening on a port, waiting for requests. It owns some resource or capability the client wants: data, computation, file storage, authentication.

**Protocol** — the agreed format for communication. HTTP for web, WebSocket for real-time, gRPC for internal services, SMTP for email.

---

## How a Request Actually Reaches a Server

1. User types `example.com` in a browser.
2. **DNS resolution** — browser asks a DNS resolver to translate `example.com` to an IP address (e.g., `93.184.216.34`).
3. **TCP connection** — browser opens a connection to that IP on port 443 (HTTPS).
4. **TLS handshake** — browser and server negotiate encryption.
5. **HTTP request** — browser sends `GET / HTTP/1.1`.
6. **Server processes** — hits application logic, queries the database if needed.
7. **HTTP response** — server sends back HTML/JSON with a status code.
8. **Connection closed** (or kept alive for the next request).

---

## Tiers

**2-tier (client + server):** client talks directly to the database server. Simple, used in desktop apps and small internal tools. No separation between application logic and data.

**3-tier (client + application server + database):** the most common web architecture. The application server contains business logic and sits between the client and the database. The client never talks to the database directly.

```mermaid
flowchart LR
    C([Client]) --> A[App Server]
    A --> DB[(Database)]
```

**N-tier / distributed:** the application tier is itself split into multiple services (microservices), each with its own database, behind a load balancer and API gateway. This is what "system design" interviews are mostly about.

---

## Key Properties

**Stateless server** — the server holds no memory of previous requests. Each request is self-contained (carries a token, session ID, or all needed data). Stateless servers are easy to scale horizontally — any instance can handle any request.

**Stateful server** — the server remembers client state between requests (e.g., a WebSocket connection, an FTP session). Harder to scale because the client must reconnect to the same server instance.

**Synchronous** — the client blocks and waits for the server to respond before continuing. Standard HTTP.

**Asynchronous** — the client sends a request and moves on; the response arrives later via a callback, webhook, or polling. Used for long-running jobs (video processing, report generation).

---

## Gotchas

- **Latency is not zero.** A network round trip between regions can be 50–150ms. Every extra hop (reverse proxy, API gateway, internal service call) adds latency. Design with the number of hops in mind.
- **The network can fail.** Servers go down, packets get dropped, DNS can fail. Design for retries, timeouts, and graceful degradation.
- **Clients lie.** Never trust input from the client — validate on the server, enforce authorization on the server.
- **Servers become bottlenecks.** A single server handling all clients has a ceiling. This is the problem that load balancers, horizontal scaling, caching, and databases are all solving.
