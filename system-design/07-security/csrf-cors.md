# System Design: CSRF & CORS

> Part of the [System Design](../index.md) series. For implementation details, see the auth notes folder.

---

## CSRF (Cross-Site Request Forgery)

### The Attack

CSRF tricks a victim's browser into making a request to your site while the victim is logged in. The browser automatically includes the session cookie — so the request looks authenticated.

```
1. Alice is logged into bank.com (has session cookie)
2. Alice visits evil.com
3. evil.com has: <img src="https://bank.com/transfer?to=attacker&amount=1000">
4. Alice's browser sends GET to bank.com with her session cookie
5. Bank transfers $1000 — it looks like Alice authorized it
```

**Why it works:** browsers automatically attach cookies to every request to the matching domain, regardless of which site initiated the request.

---

### Defenses

**SameSite=Lax/Strict cookie attribute (best defense):**
- `Strict`: cookie only sent on same-site requests. Cross-site requests (from evil.com to bank.com) don't include the cookie. Breaks some OAuth redirect flows.
- `Lax`: cookie sent on same-site requests and top-level navigations (GET from a link). POST from a cross-site form does NOT include the cookie — blocks most CSRF.
- `None`: no CSRF protection. Requires `Secure`. Use only for intentional cross-site cookies (embedded widgets).

Modern browsers default to `Lax` if no SameSite attribute is set.

**CSRF Token:**
A secret, user-specific, unpredictable value embedded in every form or state-changing request. The server validates it. Evil.com can't read the CSRF token (same-origin policy prevents cross-site reads), so it can't forge a valid request.

```html
<form method="POST" action="/transfer">
  <input type="hidden" name="csrf_token" value="a1b2c3d4...">
  ...
</form>
```

```
Server: validate that request's csrf_token matches the token in the user's session
If mismatch → reject
```

**Double-submit cookie:** store the CSRF token in both a cookie and a request parameter. Same-origin code can read both and submit matching values. Evil.com can send the cookie (browser auto-attaches) but can't read the cookie value to put in the form field — the tokens won't match.

**When CSRF doesn't apply:** APIs that use `Authorization: Bearer <token>` in a header are not vulnerable to CSRF — evil.com can't set custom headers cross-site. CSRF is a cookie-only problem.

---

## CORS (Cross-Origin Resource Sharing)

### The Same-Origin Policy

Browsers restrict JavaScript from reading responses from a different origin (protocol + domain + port). `evil.com` can't use `fetch()` to read `bank.com`'s responses.

CORS is the controlled way to relax this restriction — let specific trusted origins access your API from a browser.

---

### How CORS Works

**Simple requests** (GET/POST with simple headers): the browser sends the request with an `Origin` header. If the server responds with `Access-Control-Allow-Origin: https://app.example.com`, the browser lets JS read the response.

**Preflight (OPTIONS) requests:** for complex requests (custom headers, PUT/DELETE, JSON body), the browser first sends an `OPTIONS` request to ask if the cross-origin request is allowed:

```
Browser → Server: OPTIONS /api/data
  Origin: https://app.example.com
  Access-Control-Request-Method: POST
  Access-Control-Request-Headers: Content-Type, Authorization

Server → Browser: 200 OK
  Access-Control-Allow-Origin: https://app.example.com
  Access-Control-Allow-Methods: GET, POST, PUT, DELETE
  Access-Control-Allow-Headers: Content-Type, Authorization
  Access-Control-Max-Age: 86400   ← cache preflight for 24h

Browser: now sends the actual POST request
```

If the preflight fails, the browser blocks the actual request.

---

### CORS Configuration

**Allowed origins — never use `*` with credentials:**

```
Access-Control-Allow-Origin: *
```

`*` allows any origin to read responses. If combined with `Access-Control-Allow-Credentials: true`, browsers refuse it (security rule). Don't use `*` for authenticated APIs.

**Correct configuration:**
```
Access-Control-Allow-Origin: https://app.example.com    ← specific trusted origin
Access-Control-Allow-Credentials: true                  ← send cookies
```

**Dynamic origin validation:** for APIs serving multiple frontends, maintain an allowlist of trusted origins and reflect the request's `Origin` back only if it's in the list:

```python
ALLOWED_ORIGINS = {"https://app.example.com", "https://admin.example.com"}

def cors_middleware(request, response):
    origin = request.headers.get("Origin")
    if origin in ALLOWED_ORIGINS:
        response.headers["Access-Control-Allow-Origin"] = origin
        response.headers["Vary"] = "Origin"  # tell caches this header varies
```

The `Vary: Origin` header tells CDNs and proxies to cache separately per origin — without it, the CDN might serve a response with the wrong `Access-Control-Allow-Origin` to a different origin.

---

### CORS vs Authentication

CORS is a **browser-enforced** mechanism. It doesn't protect server-to-server calls (cURL, Postman, server-side code ignore CORS). It only restricts which browser-based JavaScript can read cross-origin responses.

CORS is not authentication — it doesn't prevent a request from reaching your server, only from the response being read by JS on a different origin. Combine CORS with actual authentication (tokens, session cookies) for security.
