# System Design: Session-Based Authentication

> Part of the [System Design](../index.md) series. For implementation details, see the auth notes folder.

---

## How Session Auth Works

The server creates a session after login and gives the client a session ID in a cookie. On every subsequent request, the browser sends the cookie, and the server looks up the session to identify the user.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    participant D as Session Store

    B->>S: POST /login (username, password)
    S->>D: CREATE session {user_id, roles, ...}
    D-->>S: session_id = "abc123"
    S-->>B: Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax

    B->>S: GET /dashboard (Cookie: session_id=abc123)
    S->>D: GET session abc123
    D-->>S: {user_id: 42, roles: ["admin"]}
    S-->>B: 200 OK (dashboard data)
```

---

## Session Storage Options

**In-process memory:** simplest. Session lives in the server's RAM. Fast. But: a request routed to a different server instance finds no session → user is logged out. Requires sticky sessions (load balancer always routes same user to same server). Bad for horizontal scaling.

**Shared store (Redis):** session stored in Redis, shared across all server instances. Any server can look up any session. No sticky sessions needed. Adds one Redis lookup per authenticated request (~1ms). **Standard production approach.**

**Database:** session in a SQL table. Persistent across Redis restarts. Slower than Redis (table scan or index lookup). Useful when sessions need durability or complex querying.

---

## Session vs JWT

| | Session Cookie | JWT |
|---|---|---|
| State location | Server-side (session store) | Client-side (token payload) |
| Server scalability | Requires shared store | Stateless — any server verifies |
| Revocation | Instant — delete from store | Difficult — wait for expiry |
| Payload size | Just a session ID in the cookie | All claims in the token |
| Use case | Traditional web apps | APIs, microservices, mobile |

**Session is not "worse"** — it's the right choice when you need instant revocation (logout is truly instant), the app is a traditional server-rendered web app, or simplicity is preferred over distributed scalability.

---

## Cookie Flags

**`HttpOnly`** — the cookie is inaccessible to JavaScript. `document.cookie` can't read it. Protects against XSS stealing the session ID.

**`Secure`** — the cookie is only sent over HTTPS. Prevents transmission over unencrypted connections.

**`SameSite=Lax`** — the cookie is sent on same-site requests and top-level navigations. Protects against CSRF (a request from evil.com won't include the cookie). `Strict` is even more restrictive but breaks OAuth redirects. `None` requires `Secure` and disables CSRF protection.

```
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400
```

---

## Session Expiry

**Fixed expiry:** session expires at an absolute time (e.g., 24 hours after creation). Simple; the user may be logged out mid-work.

**Sliding expiry:** session TTL resets on every request (e.g., "expire if no activity for 30 minutes"). Users who stay active stay logged in; inactive sessions clean themselves up.

**Absolute + idle:** a maximum session lifetime (7 days) combined with an idle timeout (30 minutes). Common for security-sensitive apps (banking: 10-minute idle, 1-day absolute max).

---

## Session Fixation

An attack where the attacker sets a known session ID on the victim's browser before login, then uses it after the victim logs in.

**Fix:** always regenerate the session ID on login. The old session ID (if any) becomes invalid. The user gets a fresh session ID with their authenticated identity.

---

## Distributed Session Invalidation

When a user logs out or changes their password:
1. Mark the session as invalid in the store (`DEL session:abc123` in Redis)
2. All servers immediately see the session as invalid on the next lookup
3. Set `Max-Age=0` on the cookie in the logout response to remove it from the browser

For **all sessions** (e.g., "log out all devices"): prefix session keys with `user:{id}:session:*` and delete all matching keys, or store a "valid_since" timestamp on the user record and reject sessions issued before it.
