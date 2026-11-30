# System Design: TLS / SSL

> Part of the [System Design](../index.md) series.

---

## What TLS Does

TLS (Transport Layer Security) is the cryptographic protocol that secures HTTPS. It sits between TCP and HTTP, encrypting everything that flows through the connection. SSL (Secure Sockets Layer) is the predecessor — deprecated and insecure. When people say "SSL" today, they mean TLS.

**Three goals:**
1. **Confidentiality** — data is encrypted; interception yields ciphertext
2. **Integrity** — tampering is detectable via message authentication codes (MAC)
3. **Authentication** — the server proves it owns the domain via a certificate

---

## TLS Handshake (TLS 1.2 — 2 RTT)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: ClientHello (supported cipher suites, TLS version, random)
    S->>C: ServerHello (chosen cipher, certificate, random)
    C->>S: Key exchange (encrypted pre-master secret)
    S->>C: Finished
    C->>S: Finished
    Note over C,S: Encrypted data can flow (2 round trips before first byte)
```

1. **ClientHello** — client announces what TLS versions and cipher suites it supports, plus a random nonce.
2. **ServerHello** — server picks the highest mutually supported version, picks a cipher, sends its certificate.
3. **Certificate verification** — client checks the cert is signed by a trusted CA and the domain matches.
4. **Key exchange** — client and server derive the same session key (symmetric) without sending it over the wire, using asymmetric cryptography (RSA or ECDH).
5. **Finished** — both sides confirm they derived the same key; encrypted communication begins.

**Cost:** 2 round trips before the first byte of HTTP data. For a client in a different region, this can be 200–400ms of latency just for setup.

---

## TLS 1.3 (Faster — 1 RTT)

TLS 1.3 reduces the handshake to **1 round trip** by combining steps:

```
Client: ClientHello + key share
Server: ServerHello + certificate + Finished
Client: Finished
(data flows)
```

**0-RTT resumption:** for returning connections, the client can send data in the very first message using a session ticket from a previous connection. Zero extra round trips — but 0-RTT data is vulnerable to replay attacks, so only use it for idempotent requests.

**TLS 1.3 also dropped:** RC4, 3DES, MD5, SHA-1, RSA key exchange, CBC mode cipher suites — only modern, secure algorithms remain.

---

## Certificates and Certificate Authorities

A **certificate** (X.509) contains:
- The domain name it's valid for
- The public key
- Validity period
- The issuer (CA) and their signature

A **Certificate Authority (CA)** is a trusted third party that signs certificates after verifying domain ownership. Browsers ship with a list of trusted root CAs. If a cert is signed by a trusted CA, the browser trusts it.

**Chain of trust:** root CA → intermediate CA → server cert. Root CA certs are self-signed and baked into the OS/browser trust store. Servers send the full chain.

**Let's Encrypt** — free, automated CA. Issues 90-day certs with ACME protocol automation. Standard for most web servers today.

**Wildcard certificates:** `*.example.com` covers all subdomains. `example.com` itself is not covered (use a SANs cert that explicitly lists both).

---

## Symmetric vs Asymmetric Encryption

**Asymmetric (public-key) cryptography:** mathematically linked key pair — public key encrypts, private key decrypts. Used during the TLS handshake to establish a shared secret without transmitting it. Slow (RSA: thousands of operations/sec).

**Symmetric cryptography:** one shared key encrypts and decrypts. Fast (AES: millions of operations/sec). Used for the actual data transfer.

TLS uses asymmetric only for the key exchange, then switches to symmetric (AES-GCM, ChaCha20) for data. The handshake establishes the shared symmetric key securely.

---

## Common Cipher Suite Example

`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`:
- **ECDHE** — Elliptic Curve Diffie-Hellman Ephemeral (key exchange — provides forward secrecy)
- **RSA** — certificate signature algorithm
- **AES_256_GCM** — symmetric encryption (256-bit AES in Galois/Counter Mode)
- **SHA384** — hash for integrity (MAC)

**Forward secrecy** (from ECDHE): session keys are ephemeral — not derived from the private key. Capturing traffic today and stealing the private key later doesn't decrypt past sessions.

---

## Interview Note

"I'd enforce TLS 1.2+ and prefer 1.3. I'd terminate TLS at the load balancer — servers communicate over HTTP inside the VPC trusted network, reducing per-server cert management. For internal service-to-service traffic in a zero-trust network, I'd keep mTLS (mutual TLS) so both sides authenticate."
