# System Design: Connection Pooling

> Part of the [System Design](../index.md) series.

---

## Why Connection Pooling

Opening a database connection is expensive: TCP handshake, TLS negotiation, authentication, and session setup take 10–100ms per connection. Doing this for every query is unacceptable.

More critically, databases have a hard connection limit. Postgres forks a backend process per connection — a server with 1 GB RAM and default settings handles ~100 connections before it starts swapping. With 20 app servers each running 50 threads, you need 1,000 connections, which is well beyond most database configurations.

**Connection pooling** maintains a pool of persistent, pre-authenticated connections and lends them to application threads on demand.

---

## Pooling Modes

### Session Pooling

One pooled connection is assigned to a client for the lifetime of the client's session. The connection is returned to the pool when the client disconnects.

**Use case:** when connection overhead is the only problem (long-lived connections that make many queries). Doesn't reduce peak connection count — if you have 500 app threads, you still need 500 database connections in the pool.

### Transaction Pooling

A connection is assigned from the pool for the duration of a single transaction. After COMMIT or ROLLBACK, the connection is returned. The same connection can serve a different client's transaction immediately.

**Result:** 50 pooled connections can serve thousands of application threads, because most threads are not in a transaction at any given moment.

**Limitation:** prepared statements, SET commands, and advisory locks don't survive connection reassignment. Libraries and ORMs must be configured for transaction pooling (disable prepared statement caching, or use named prepared statements through the pool).

### Statement Pooling

A connection is assigned for a single statement, then immediately returned. Extremely aggressive — but incompatible with multi-statement transactions.

**Used by:** PgBouncer supports it; rarely used in practice.

---

## PgBouncer

PgBouncer is the standard external connection pooler for Postgres. It runs as a lightweight proxy between application and database.

```
App servers → PgBouncer (5432) → Postgres (5433)
```

**Configuration example:**
```ini
[databases]
mydb = host=db.internal port=5432 dbname=mydb

[pgbouncer]
listen_port = 5432
pool_mode = transaction
max_client_conn = 10000   # app threads can connect freely
default_pool_size = 20    # only 20 real Postgres connections per database
```

This setup allows 10,000 application connections while holding only 20 connections to Postgres.

**PgBouncer is single-threaded** but handles thousands of connections efficiently due to low per-connection overhead in transaction mode. For very high connection rates, run multiple PgBouncer instances behind a load balancer.

---

## RDS Proxy

RDS Proxy is AWS's managed connection pooler for Aurora and RDS. It's built into the AWS managed service infrastructure.

**Advantages over PgBouncer:**
- **Failover-aware:** during Aurora failover (~30s), RDS Proxy holds connections and replays them against the new primary. Applications don't disconnect.
- **IAM authentication:** credentials never leave the VPC; connections use short-lived IAM tokens.
- **Secret rotation:** integrates with AWS Secrets Manager; rotates database passwords without application restarts.
- **Automatic scaling:** managed service, no need to provision or scale.

**Cost:** per vCPU per hour on the target database, plus connection overhead. For small services, PgBouncer is cheaper. For Lambda (which opens connections on every invocation), RDS Proxy is essential — it prevents Lambda from exhausting database connections.

---

## Application-Level Pools

ORMs and database drivers also pool connections internally:

- **SQLAlchemy:** `pool_size=10, max_overflow=20, pool_pre_ping=True`
- **node-postgres (pg):** `Pool({ max: 10 })`
- **HikariCP (Java):** `maximumPoolSize=10`

These pools sit inside the application process. Each app server has its own pool. With 10 app servers, each with a pool of 10, that's 100 database connections — often acceptable without an external pooler.

**pool_pre_ping / test_on_borrow:** test connections before use to detect stale connections (the database closed them, but the pool doesn't know yet). Adds one ping per connection checkout — small overhead, avoids "connection closed" errors.

---

## Connection Pool Sizing

The optimal pool size is not "as large as possible." More connections means more context switching and memory on the database server.

**Rule of thumb from HikariCP:** `pool_size = (num_cores * 2) + num_disks`. A 4-core, 2-disk server: 10 connections is often optimal.

**Key insight:** a database with 10 connections can process more queries per second than the same database with 100 connections, because the OS doesn't thrash switching between 100 backend processes. Test under realistic load rather than guessing.

**Signs your pool is too small:** `Connection timeout: pool exhausted` errors, queries queuing in the pool, response time spikes during traffic bursts.

**Signs your pool is too large:** high database memory usage, OS context switching overhead, `max_connections` exceeded on the database side.
