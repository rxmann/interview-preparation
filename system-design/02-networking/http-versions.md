# System Design: HTTP Versions

> Part of the [System Design](../index.md) series.

---

## HTTP/1.0

Each request opens a new TCP connection. After the response, the connection closes. For a page with 20 resources, that's 20 TCP handshakes (and 20 TLS handshakes over HTTPS).

**Problem:** connection overhead dominates latency for small responses.

---

## HTTP/1.1 (1997, still widely used)

**Persistent connections (`Keep-Alive`)** — the connection stays open for multiple requests. Eliminates repeated handshakes for resources on the same host.

**Pipelining** — the client can send multiple requests without waiting for each response. The server must respond in order. Rarely used in practice because a slow response blocks all pipelined requests behind it (head-of-line blocking).

**Chunked transfer encoding** — stream a response body before the total size is known (useful for server-generated content).

**Virtual hosting** — the `Host` header lets one server handle multiple domains on the same IP.

**Limitation:** one request at a time per connection (pipelining barely helped). To parallelize, browsers open 6–8 TCP connections per domain — connection overhead returns at scale.

---

## HTTP/2 (2015)

HTTP/2's headline feature is **multiplexing**: multiple requests and responses share one TCP connection simultaneously, with no head-of-line blocking at the HTTP layer.

### Key Features

**Binary framing** — HTTP/2 uses binary frames instead of text. Frames carry a stream ID, so the recipient can reassemble independent requests. No delimiter parsing, more compact.

**Multiplexing** — multiple streams over one connection. The server can respond to request 3 before finishing request 1. Browsers no longer need to open 6+ connections.

**Server push** — the server can proactively send resources the client will need. Example: when a client requests `index.html`, the server pushes `style.css` and `app.js` before the client asks. Largely abandoned in practice — clients implemented it poorly and it was removed from Chrome in 2022.

**Header compression (HPACK)** — headers are compressed using a shared dictionary between client and server. Repeated headers (like `Authorization` or `Accept`) are sent as tiny references instead of full strings.

**Stream prioritization** — clients can signal which streams matter most (critical CSS before analytics JS).

### HTTP/2 Limitation

**TCP head-of-line blocking:** multiplexing is at the HTTP layer, but everything still runs over one TCP stream. If a single TCP packet is lost, all streams stall while TCP retransmits it. Under high packet loss (mobile networks), HTTP/2 can be slower than HTTP/1.1 with multiple connections.

---

## HTTP/3 (2022)

HTTP/3 replaces TCP with **QUIC** (built on UDP). This solves TCP's head-of-line blocking at the transport layer.

| Feature | HTTP/2 | HTTP/3 |
|---|---|---|
| Transport | TCP | QUIC (UDP) |
| HOL blocking | At TCP level | Eliminated |
| Handshake | TCP + TLS | QUIC (combined, 1 RTT) |
| Connection migration | No | Yes (connection ID) |
| Header compression | HPACK | QPACK |

**QUIC streams are truly independent** — a lost packet for stream A doesn't affect stream B.

**0-RTT resumption** — returning clients can send data immediately, with no handshake latency.

**Connection migration** — switching networks (WiFi → LTE) doesn't drop the connection because QUIC uses a connection ID rather than IP+port.

---

## Comparison Table

| | HTTP/1.0 | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|---|
| Connections | 1 per request | Persistent | 1 multiplexed | 1 multiplexed |
| Multiplexing | No | No (sort of) | Yes | Yes |
| HOL blocking | — | Yes | At TCP level | No |
| Header compression | No | No | HPACK | QPACK |
| Server push | No | No | Yes (deprecated) | Yes |
| Transport | TCP | TCP | TCP | QUIC/UDP |
| TLS | Optional | Optional | Optional | Required |

---

## Interview Note

"I'd serve HTTP/2 by default — it's supported everywhere and multiplexing eliminates the need for domain sharding or sprite sheets. For high-latency or lossy connections (mobile), HTTP/3 is worth enabling where the CDN supports it. The main operational concern with HTTP/3 is that UDP is firewalled more aggressively than TCP in corporate networks — most implementations fall back to HTTP/2 gracefully."
