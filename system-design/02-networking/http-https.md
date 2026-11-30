# System Design: HTTP & HTTPS

> Part of the [System Design](../index.md) series.

---

## HTTP

HTTP (HyperText Transfer Protocol) is the application-layer protocol the web runs on. It's **stateless** — each request is independent; the server holds no memory of previous requests. Session state is managed by the client (cookies, tokens) or a shared store (Redis).

### Methods

| Method | Meaning | Idempotent? | Safe? |
|---|---|---|---|
| **GET** | Retrieve a resource | Yes | Yes |
| **POST** | Create a resource or trigger action | No | No |
| **PUT** | Replace a resource entirely | Yes | No |
| **PATCH** | Partially update a resource | No | No |
| **DELETE** | Remove a resource | Yes | No |
| **HEAD** | Like GET but response body omitted | Yes | Yes |
| **OPTIONS** | Ask what methods the server supports | Yes | Yes |

**Safe** means the request has no side effects (read-only). **Idempotent** means making the same request multiple times has the same effect as making it once — critical for safe retries.

### Status Codes

| Range | Category | Key codes |
|---|---|---|
| 1xx | Informational | 100 Continue, 101 Switching Protocols |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirect | 301 Moved Permanently, 302 Found, 304 Not Modified |
| 4xx | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable, 429 Too Many Requests |
| 5xx | Server error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout |

**Key distinctions:**
- **401 vs 403:** 401 means not authenticated (no valid credentials); 403 means authenticated but not authorized (not allowed).
- **502 vs 503:** 502 Bad Gateway means the upstream server returned an invalid response; 503 Service Unavailable means the server is temporarily down (overloaded, maintenance).
- **304 Not Modified:** the client sent `If-None-Match` or `If-Modified-Since`; content hasn't changed, use your cache.

### Key Headers

**Request headers:**
- `Authorization: Bearer <token>` — credentials
- `Content-Type: application/json` — body format
- `Accept: application/json` — desired response format
- `Cache-Control: no-cache` — caching directives
- `If-None-Match: "etag-value"` — conditional request

**Response headers:**
- `Content-Type: application/json` — body format
- `Cache-Control: max-age=3600` — how long the client can cache
- `ETag: "abc123"` — version identifier for the response
- `Location: /orders/42` — redirect target or new resource URL
- `Retry-After: 60` — when to retry after a 429 or 503

### Statelessness

HTTP being stateless means every request must carry all context the server needs. For authenticated requests, this is the `Authorization` header (JWT or session token). The server verifies the token on every request rather than remembering the session.

This is what makes HTTP servers easy to scale horizontally — any server can handle any request because there's no server-side session to route to.

---

## HTTPS

HTTPS = HTTP + TLS. The same protocol, running over an encrypted channel.

**What TLS provides:**
- **Confidentiality** — data is encrypted; eavesdroppers see ciphertext
- **Integrity** — data cannot be tampered with without detection (MAC)
- **Authentication** — the server proves its identity via a certificate signed by a trusted CA

HTTPS uses port 443 by default; HTTP uses port 80.

For the TLS handshake mechanics, see [tls-ssl.md](tls-ssl.md).

---

## HTTP Caching

HTTP has a built-in caching model using headers:

**`Cache-Control`** — the primary directive:
- `max-age=3600` — cache for 3600 seconds
- `no-cache` — always revalidate before using the cache
- `no-store` — never cache (sensitive data)
- `public` — cacheable by CDNs and browsers
- `private` — cacheable only in the browser (not CDN)

**`ETag`** — a version fingerprint of the response. The client stores it and sends `If-None-Match: <etag>` on the next request. If unchanged, the server returns 304 with no body — saves bandwidth.

**`Last-Modified` / `If-Modified-Since`** — time-based equivalent of ETags.

This caching layer is why CDNs work — they respect `Cache-Control: public, max-age=3600` and serve responses from the edge without hitting the origin.
