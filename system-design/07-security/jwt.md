# System Design: JWT & Tokens

> Part of the [System Design](../index.md) series. For implementation details, see the auth notes folder.

---

## What a JWT Is

A JWT (JSON Web Token) is a self-contained, signed token that encodes claims as a JSON object. The receiver can verify the token's integrity and extract its claims without calling back to the issuer.

**Structure:** three base64url-encoded sections separated by dots:

```
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9    ← Header
.eyJzdWIiOiJ1c2VyXzQyIiwiZXhwIjoxNzAwfQ  ← Payload (claims)
.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQ  ← Signature
```

**Header:** algorithm and token type
```json
{ "alg": "RS256", "typ": "JWT" }
```

**Payload (claims):**
```json
{
  "sub": "user_42",        // subject (user ID)
  "iss": "auth.example.com",  // issuer
  "aud": "api.example.com",   // audience (intended recipient)
  "iat": 1700000000,       // issued at
  "exp": 1700003600,       // expiry (1 hour)
  "roles": ["user", "admin"]  // custom claims
}
```

**Signature:** `sign(base64(header) + "." + base64(payload), secret_or_private_key)`

---

## Signing Algorithms

**HS256 (HMAC-SHA256) — symmetric:**
- One shared secret signs and verifies
- Fast
- Every service that needs to verify must know the secret — secret distribution problem
- Use for single-service or tightly controlled environments

**RS256 (RSA-SHA256) — asymmetric:**
- Private key signs; public key verifies
- Auth server keeps the private key; anyone can get the public key from `/.well-known/jwks.json`
- Services verify without knowing the private key
- **Preferred for multi-service architectures**

**ES256 (ECDSA-SHA256):** like RS256 but smaller keys and faster verification. Increasingly preferred over RS256.

---

## JWT Verification

A resource server verifies a JWT by:
1. Decoding the header to find the algorithm and key ID (`kid`)
2. Fetching the public key from JWKS endpoint (cached with the key's expiry)
3. Verifying the signature
4. Checking `exp` (not expired), `iss` (trusted issuer), `aud` (this service)
5. Extracting claims from the payload

**No network call needed** (after key fetch and cache) — verification is pure cryptography. This is JWT's main advantage over opaque tokens.

---

## The Revocation Problem

JWTs are valid until they expire. You can't invalidate a JWT before its expiry — there's no central store to check.

**If a user logs out or a token is compromised:**
- Opaque token: delete from the store → instantly invalid
- JWT: nothing you can do until expiry

**Mitigations:**
- **Short expiry (15–30m):** limits the damage window. Pair with refresh tokens for seamless renewal.
- **Token blocklist:** maintain a Redis set of revoked token JTIs. Check on every request. Reintroduces the network call JWT was supposed to avoid, but only for revoked tokens.
- **Short-lived access + long-lived refresh:** rotate often; compromise window is small.

---

## Access Token + Refresh Token Pattern

```mermaid
sequenceDiagram
    participant C as Client
    participant AS as Auth Server
    participant RS as Resource Server

    C->>AS: Login
    AS-->>C: access_token (15m) + refresh_token (30d)
    C->>RS: Request with access_token
    RS-->>C: 401 (token expired)
    C->>AS: POST /token with refresh_token
    AS-->>C: new access_token + new refresh_token (rotation)
    C->>RS: Retry with new access_token
```

**Refresh token rotation:** issue a new refresh token every time one is used; invalidate the old one. If a stolen refresh token is used, the legitimate user's next refresh attempt fails → alert/re-login required.

---

## JWT as an Architectural Decision

**Use JWT when:**
- Multiple services need to verify tokens without central coordination
- Stateless horizontal scaling is required
- Tokens carry claims that services need (roles, tenant ID, feature flags)

**Don't use JWT when:**
- You need instant revocation (financial, healthcare — use opaque + introspection endpoint)
- Payload size matters (JWTs grow with claims — headers add bytes to every request)
- You're a small app with one service (session cookies are simpler and equally secure)

**JWT is not a session:** a JWT is a credential, not a session. Don't put sensitive data in it — it's base64-encoded, not encrypted. Anyone with the token can decode the payload (but not forge the signature). Use JWE (JSON Web Encryption) if the claims must be confidential.
