# System Design: API Keys

> Part of the [System Design](../index.md) series.

---

## What API Keys Are

API keys are opaque tokens that identify and authenticate a client making API calls. Unlike OAuth tokens (user-delegated, short-lived), API keys represent the calling application itself — they're long-lived credentials issued once and used repeatedly.

**Typical use:** `curl -H "Authorization: Bearer sk_live_abc123..." https://api.example.com/v1/data`

---

## Design: Structure of a Key

A well-designed API key has three parts:

```
sk_live_a1b2c3d4e5f6...40-char-random...
│  │    └── random bytes (the secret)
│  └──── environment (live/test)
└─────── prefix (identifies key type: sk=secret key, pk=public key)
```

**Why a prefix?** Tools like GitHub secret scanning, truffleHog, and AWS GuardDuty can automatically detect and alert on leaked keys if they have a recognizable prefix. Stripe uses `sk_live_`, `sk_test_`; Twilio uses `SK`-prefixed keys.

**Random bytes:** 32+ bytes of cryptographically random data, base62 or base64url encoded. The full key is the identifier the user copies; the prefix + truncated key is what you display for reference.

---

## Storage: Never Store the Key Itself

API keys must be treated like passwords. Store only a **hash** of the key:

```
User generates key → server receives full key
Server: hash = SHA-256(full_key)
Server stores: { id, hash, user_id, name, scopes, created_at, last_used_at }
Server returns: full key to user ONCE — never again

On each request:
  hash = SHA-256(presented_key)
  lookup hash in DB
  if found: authenticated
```

**Why SHA-256 (not bcrypt)?**
API keys are long random strings — they don't need bcrypt's slow hashing (which prevents brute-force on short passwords). SHA-256 is fast enough for a 40-char random key because the keyspace is astronomically large already. Rate limiting on lookup is still important.

**Why not store the key itself?** A database breach exposing plaintext keys is a catastrophe — attackers can immediately use every key. Hashed keys mean a breach reveals nothing usable.

---

## Key Lookup by Prefix

The hash lookup is fast, but you need the full key to compute the hash. For displaying "last used" or finding which key was compromised, store a **non-secret prefix** (first 8 chars) alongside the hash:

```sql
CREATE TABLE api_keys (
  id          UUID PRIMARY KEY,
  prefix      VARCHAR(8),    -- first 8 chars, for display/lookup
  key_hash    VARCHAR(64),   -- SHA-256 of the full key (indexed)
  user_id     UUID,
  name        TEXT,
  scopes      TEXT[],
  last_used_at TIMESTAMPTZ,
  expires_at  TIMESTAMPTZ,
  created_at  TIMESTAMPTZ
);

CREATE INDEX ON api_keys (key_hash);
```

The user sees `sk_live_a1b2c3d4...` — enough to identify which key to revoke.

---

## Scoping and Least Privilege

A single key with all permissions is a liability. If leaked, the attacker can do everything.

**Scopes** limit what a key can do:
```
read:users     → GET /users only
write:orders   → POST/PUT/DELETE /orders
admin          → everything
```

Enforce scopes on every request:
```python
def require_scope(scope):
    def decorator(handler):
        def wrapper(request, *args, **kwargs):
            if scope not in request.api_key.scopes:
                raise Forbidden(f"Key missing scope: {scope}")
            return handler(request, *args, **kwargs)
        return wrapper
    return decorator
```

**Keys per use case:** a key for your mobile app, a key for your CI pipeline, a key for your analytics service. If the CI key is leaked, you revoke only that key; mobile and analytics are unaffected.

---

## Rate Limiting and Monitoring

Rate limit per API key — not just per IP. A key making 100,000 requests/minute is either a bug or an attack.

Track per-key:
- Requests/second (rate limit enforcement)
- Last used timestamp
- Request count (usage billing, anomaly detection)
- Error rate (consistently failing key = misconfigured client)

Alert on:
- Key used from a new geographic region
- Sudden spike in request volume
- Key used after being revoked (may indicate the key was cached somewhere)

---

## Rotation and Expiry

**Short-lived keys (preferred for automated systems):** keys expire after 90 days. CI/CD systems must rotate them before expiry. Forces regular hygiene; limits blast radius of a leaked key.

**Long-lived keys:** convenient but dangerous. If leaked and not monitored, the attacker has persistent access.

**Rotation:** issue a new key, update the secret in all systems, then revoke the old key. Provide overlap (both keys valid for N hours) to prevent downtime during rotation. AWS Secrets Manager automates this for supported services.

**Revocation:** a revoked key must fail immediately — no TTL, no grace period. Soft-delete the row or set `revoked_at`; check on every request.
