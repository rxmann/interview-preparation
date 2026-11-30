# System Design: OAuth 2.0 & OpenID Connect

> Part of the [System Design](../index.md) series. For implementation details, see the auth notes folder.

---

## OAuth 2.0 in One Sentence

OAuth 2.0 is an **authorization** framework that lets a user grant a third-party application limited access to their account on another service — without giving the third party their password.

**Classic example:** "Sign in with Google" — your app gets an access token to read the user's profile from Google. You never see the Google password.

---

## Roles

- **Resource Owner** — the user who owns the data
- **Client** — the application requesting access
- **Authorization Server** — issues tokens (Google, GitHub, Okta, Auth0, Cognito)
- **Resource Server** — the API holding the data the client wants to access

---

## Grant Flows

### Authorization Code Flow (Most Common)

For web apps and mobile apps where the client can keep a secret.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client App
    participant AS as Auth Server
    participant RS as Resource Server

    C->>AS: Redirect user to /authorize (scope, redirect_uri, state)
    AS->>U: Login page + consent screen
    U->>AS: Grants permission
    AS->>C: Redirect with authorization code
    C->>AS: Exchange code + client_secret → access_token + refresh_token
    C->>RS: API call with access_token
```

**Why two steps?** The auth code is short-lived and visible in the browser URL (logs, referrer headers). The token exchange happens server-to-server and never touches the browser.

**PKCE (Proof Key for Code Exchange):** for SPAs and mobile apps that can't keep a client_secret, PKCE replaces the secret with a cryptographic challenge. The client generates a `code_verifier`, sends a hashed `code_challenge` in the auth request, and proves it owns the verifier at token exchange. Prevents auth code interception attacks.

### Client Credentials Flow

For machine-to-machine (M2M) communication — no user involved. Service A authenticates to get a token to call Service B.

```
Service A → Auth Server: POST /token (client_id, client_secret, grant_type=client_credentials)
Auth Server → Service A: access_token
Service A → Service B: API call with access_token
```

**Used for:** microservice-to-microservice auth, background jobs, CI/CD pipelines calling internal APIs.

### Implicit Flow — Deprecated

Previously used for SPAs (access token returned directly in the URL fragment). Deprecated in OAuth 2.1 — use Authorization Code + PKCE instead.

---

## OpenID Connect (OIDC)

OIDC is an identity layer on top of OAuth 2.0. Where OAuth 2.0 is about *authorization* (what can this app do), OIDC is about *authentication* (who is this user).

**What OIDC adds:**
- **ID token** — a JWT containing user identity claims (`sub`, `email`, `name`, `picture`) issued alongside the access token
- **UserInfo endpoint** — `/userinfo` to fetch additional claims
- **Standard scopes** — `openid` (required), `profile`, `email`, `address`
- **Discovery document** — `/.well-known/openid-configuration` lists the server's endpoints and signing keys

**OAuth 2.0 vs OIDC:**
| | OAuth 2.0 | OIDC |
|---|---|---|
| Purpose | Authorization (access to resources) | Authentication (user identity) |
| Token returned | Access token (opaque or JWT) | Access token + ID token (JWT) |
| "Who is the user?" | Not defined | Yes, via ID token claims |
| Use when | Delegated access to APIs | Login ("sign in with X") |

---

## Token Types

**Access token:** short-lived (15m–1h). Sent in `Authorization: Bearer <token>` header on every API call. Can be opaque (server looks it up) or JWT (self-contained).

**Refresh token:** long-lived (days–months). Stored securely. Used to obtain new access tokens without re-login. If compromised, can be rotated (issue new on use, invalidate old).

**ID token (OIDC only):** JWT containing user claims. Only for the client to identify the user — not sent to resource servers.

---

## Design Decisions

**JWT vs opaque access tokens:**
- **JWT:** self-contained; resource server verifies without calling auth server. Faster, but can't be revoked until expiry. Use short TTL.
- **Opaque:** auth server must be called on every request to validate. Slower, but revocable immediately. Good for high-security contexts (banking).

**Token storage in browsers:**
- **HttpOnly cookies:** not accessible to JS → XSS-safe; requires CSRF protection
- **Memory (not localStorage):** lost on page refresh; not persisted; safer than localStorage
- **localStorage:** convenient but accessible to any JS on the page → XSS risk; avoid for sensitive tokens

See your auth notes for detailed implementation.
