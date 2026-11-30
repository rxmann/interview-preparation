# System Design: REST vs GraphQL vs gRPC

> Part of the [System Design](../index.md) series.

---

## REST

REST (Representational State Transfer) is an architectural style for designing APIs around **resources** and standard HTTP methods. It's not a protocol — it's a set of constraints.

### Core Constraints

- **Stateless** — each request contains all context; no server-side session
- **Uniform interface** — resources identified by URLs, manipulated via HTTP methods
- **Client-server** — concerns are separated; the client doesn't know how data is stored
- **Cacheable** — responses declare their cacheability; GET responses can be cached by default

### How REST Works

```
GET    /users/42         → fetch user 42
POST   /users            → create a new user
PUT    /users/42         → replace user 42
PATCH  /users/42         → partial update on user 42
DELETE /users/42         → delete user 42
GET    /users/42/orders  → fetch orders for user 42
```

Resources are nouns, not verbs. `POST /createUser` is not REST — `POST /users` is.

### REST Strengths

- Simple — HTTP everywhere, any language can call it
- HTTP caching works natively on GET requests
- Stateless design makes horizontal scaling trivial
- Mature tooling (OpenAPI, Postman, curl)
- Idempotency is baked in for GET/PUT/DELETE

### REST Weaknesses

**Over-fetching:** the server returns a fixed schema; the client gets fields it doesn't need. A mobile client displaying just a user's name still gets their full profile.

**Under-fetching (N+1):** to render a feed of posts with author names, you fetch `/posts`, then `/users/:id` for each. That's N+1 requests.

**Versioning:** when the schema changes, you have to version the API (`/v1/`, `/v2/`) or use content negotiation — both are painful to maintain.

---

## GraphQL

GraphQL is a query language for APIs. The client specifies **exactly what data it needs**, and the server returns precisely that — no more, no less.

### How GraphQL Works

```graphql
query {
  user(id: "42") {
    name
    email
    orders(last: 5) {
      id
      total
      items {
        name
        price
      }
    }
  }
}
```

This one request fetches the user, their last 5 orders, and each order's items — data that REST would need 7+ requests to assemble.

### GraphQL Strengths

- **No over/under-fetching** — the client asks for exactly what it needs
- **Single endpoint** (`POST /graphql`) — no URL versioning
- **Introspection** — clients can query the schema itself; enables type-safe code generation
- **Great for complex, nested data** — social feeds, dashboards, mobile clients with tight bandwidth budgets

### GraphQL Weaknesses

**N+1 problem moves to the server:** if 100 posts each need their author, naively that's 100 user queries. Solution: **DataLoader** (batching + deduplication per request).

**Caching is harder:** GET requests are cacheable by HTTP; `POST /graphql` is not. Clients must implement their own caching (Apollo Client, Relay). CDN caching is effectively impossible without persisted queries.

**Complexity:** schema design, resolvers, DataLoader, auth at the field level — higher upfront cost than REST.

**Not great for public APIs:** REST with OpenAPI docs is easier for third parties to consume.

---

## gRPC

gRPC is a high-performance RPC framework from Google that uses **Protocol Buffers (protobuf)** for serialization and **HTTP/2** for transport.

### How gRPC Works

You define a service contract in a `.proto` file:

```protobuf
service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc StreamUsers (Empty) returns (stream User);
}

message GetUserRequest { string id = 1; }
message User {
  string id = 1;
  string name = 2;
  string email = 3;
}
```

Code is generated for client and server in any supported language. The client calls `GetUser(req)` like a local function; gRPC handles serialization, HTTP/2 framing, and transport.

### gRPC Strengths

- **Fast** — protobuf binary is 3–10× smaller than JSON; HTTP/2 multiplexing
- **Strongly typed** — the `.proto` contract is the source of truth; breaking changes surface at compile time
- **Streaming** — server streaming, client streaming, bidirectional streaming over one HTTP/2 connection
- **Polyglot** — generated clients/servers in Go, Python, Java, Node, etc., from one schema
- **Deadlines/timeouts** — first-class in the protocol

### gRPC Weaknesses

- **Not browser-native** — browsers can't send raw HTTP/2 frames with gRPC framing. Need gRPC-Web (a proxy) for browser clients
- **Less human-readable** — protobuf is binary; debugging with curl is not straightforward
- **Schema overhead** — `.proto` changes require regenerating code on both sides; can slow iteration
- **Limited ecosystem** outside of Google/microservices contexts

---

## Comparison

| | REST | GraphQL | gRPC |
|---|---|---|---|
| Protocol | HTTP/1.1 or 2 | HTTP/1.1 or 2 | HTTP/2 |
| Format | JSON (or XML) | JSON | Protobuf (binary) |
| Schema | OpenAPI (optional) | Schema required | Proto required |
| Client flexibility | Fixed endpoints | Full query control | Generated stubs |
| Browser support | Native | Native | gRPC-Web only |
| Streaming | SSE / WebSocket | Subscriptions | Native |
| Caching | HTTP cache (GET) | Manual | Manual |
| Performance | Good | Good | Excellent |
| Best for | Public APIs, simple CRUD | Complex client data needs | Internal microservices |

---

## When to Use Which

**REST** — public-facing APIs, simple CRUD services, third-party integrations, anything that benefits from HTTP caching.

**GraphQL** — mobile clients (bandwidth-sensitive), product APIs serving multiple front-end clients with different data needs, BFF (backend for frontend) layer.

**gRPC** — internal service-to-service communication, low-latency high-throughput requirements, real-time streaming, polyglot microservice meshes.

**Common pattern:** REST or GraphQL for the client-facing layer; gRPC for the internal service mesh.
