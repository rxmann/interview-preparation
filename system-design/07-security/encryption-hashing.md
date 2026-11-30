# System Design: Encryption & Hashing

> Part of the [System Design](../index.md) series.

---

## Encryption vs Hashing

**Encryption** is reversible — the original value can be recovered with the right key. Use it when you need to store data that must be read back (credit card numbers, SSNs, API keys).

**Hashing** is a one-way function — the original cannot be recovered from the hash. Use it when you only need to verify a value (passwords, API key lookup), never to retrieve it.

---

## Symmetric Encryption

One key encrypts and decrypts. Fast. The key must be kept secret and shared between all parties that need to encrypt/decrypt.

**AES-256-GCM** is the standard: AES in Galois/Counter Mode. GCM provides both confidentiality (encryption) and integrity/authenticity (authentication tag — detects tampering).

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import os

key = AESGCM.generate_key(bit_length=256)
aesgcm = AESGCM(key)
nonce = os.urandom(12)  # 12 bytes, unique per encryption
ciphertext = aesgcm.encrypt(nonce, plaintext, associated_data)
# store: nonce + ciphertext (nonce is not secret; it must be unique)
```

**Never reuse a nonce with the same key.** GCM security breaks catastrophically if a nonce repeats.

**Key management:** the encryption key is itself a secret. Store it in a secrets manager (AWS KMS, Vault), not in code or environment variables.

---

## Asymmetric Encryption

A key pair: public key encrypts, private key decrypts. No need to share a secret — anyone can encrypt with your public key; only you (with the private key) can decrypt.

**RSA-OAEP:** standard asymmetric encryption. Slower than AES. Used for encrypting small values (symmetric keys, tokens) or for key exchange.

**Common pattern — envelope encryption:**
1. Generate a random AES key (data encryption key / DEK)
2. Encrypt the actual data with the DEK (fast, symmetric)
3. Encrypt the DEK with the master key (RSA or via KMS)
4. Store the encrypted data + the encrypted DEK together

If you need to re-key (rotate the master key), you only re-encrypt the small DEKs, not the entire dataset. AWS KMS uses this model — `GenerateDataKey` returns a plaintext DEK (use it, then discard) and an encrypted DEK (store with the data).

---

## Encryption at Rest vs in Transit

**In transit:** data encrypted as it moves over a network. TLS handles this — see [../02-networking/tls-ssl.md](../02-networking/tls-ssl.md). Minimum TLS 1.2; prefer 1.3.

**At rest:** data encrypted on disk. Database files, S3 objects, EBS volumes, backups are encrypted so physical disk theft yields nothing.
- **Full-disk encryption:** the whole disk is encrypted. Transparent to the application.
- **Database-level encryption:** database files encrypted on disk (Postgres with encryption extensions, MySQL InnoDB encryption). Still decrypted in memory — a compromised running server can read all data.
- **Application-level encryption:** the application encrypts specific fields before writing to the database. Even a compromised database admin can't read sensitive columns without the application-layer key.

**Application-level encryption is the strongest** but adds complexity (key management, query limitations — you can't do `WHERE encrypted_ssn = $1` without decrypting first). Use it for PII, payment data, health records.

---

## Hashing Passwords

Passwords must be hashed before storage. If the database is breached, attackers should not be able to recover passwords.

**Rules:**
1. **Never use MD5 or SHA-1/SHA-256 for passwords** — fast hash functions; GPUs can compute billions/second; rainbow tables and brute force are practical.
2. **Use a slow, purpose-built password hash:** bcrypt, Argon2, scrypt

**bcrypt:**
```python
import bcrypt

# Hash (at registration)
hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt(rounds=12))

# Verify (at login)
bcrypt.checkpw(password.encode(), hashed)
```

`rounds=12` means 2^12 iterations — slow enough to make brute force impractical but fast enough for real users (~100ms). Increase as hardware speeds up.

**Argon2** (recommended for new systems): winner of the Password Hashing Competition. Memory-hard (requires large amounts of RAM per hash), making GPU/ASIC attacks expensive. `argon2-cffi` in Python.

**Salt:** both bcrypt and Argon2 include a random salt automatically. Never hash passwords without salt — without it, two users with the same password produce the same hash, enabling precomputed rainbow table attacks.

---

## Hashing for Integrity (Non-Password Use Cases)

For checksums, digital signatures, and non-password verification, use SHA-256 or SHA-3. These are fast and that's fine — the value being hashed is random (API keys, file content), not guessable.

```python
import hashlib
api_key_hash = hashlib.sha256(api_key.encode()).hexdigest()
```

**HMAC** (Hash-based Message Authentication Code): a hash that includes a secret key. Used to verify that a message came from someone who knows the key and hasn't been tampered with. Used in JWT signature (HS256), webhook signature verification, API request signing.

```python
import hmac, hashlib
mac = hmac.new(secret_key, message, hashlib.sha256).hexdigest()
# Receiver recomputes and compares with hmac.compare_digest() (constant-time)
```

---

## Data Classification

Not all data needs the same protection:

| Classification | Examples | Treatment |
|---|---|---|
| Public | Product descriptions, blog posts | No encryption needed |
| Internal | Business logic, analytics | Encryption at rest (disk-level) |
| Confidential | User emails, order history | Encryption at rest + access controls |
| Restricted (PII) | SSN, DOB, government IDs | Application-level field encryption |
| Payment data | Card numbers, CVVs | PCI-DSS scope; tokenize, don't store |
| Health data | Medical records | HIPAA scope; end-to-end encryption |

**Tokenization:** replace sensitive values (card numbers) with a non-sensitive token (a random ID). The token maps to the real value only in a secure vault (Stripe, Braintree). Your systems never touch the real card number — no PCI scope.
