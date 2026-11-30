# System Design: Secrets Management

> Part of the [System Design](../index.md) series.

---

## What a Secret Is

A secret is any value that must be kept confidential: database passwords, API keys, private keys, encryption keys, OAuth client secrets, Stripe API keys. If it's in a `.env` file and you'd be nervous about it ending up in a log, it's a secret.

---

## Where Secrets Should NOT Live

**In source code:** checked into git, secrets end up in every developer's machine, CI logs, deploy artifacts, and git history (even after deletion via force push — git history is widely mirrored). The most common secret leak vector.

**In plain environment variables passed through config files checked into git:** `.env` files, `docker-compose.yml`, Kubernetes ConfigMaps — all risky if committed.

**In logs:** logging a request body or config struct that contains a secret. Logs are often retained for months and accessed by many people.

**In error messages:** stack traces, database connection strings in exception messages.

---

## The Right Approach: Secrets Managers

A secrets manager stores secrets encrypted, provides access control, tracks who accessed what, and supports rotation.

### AWS Secrets Manager

Stores secrets encrypted at rest (KMS). Applications fetch the secret at startup or on-demand via SDK:

```python
import boto3
import json

def get_db_password():
    client = boto3.client("secretsmanager", region_name="us-east-1")
    response = client.get_secret_value(SecretId="prod/myapp/db")
    return json.loads(response["SecretString"])["password"]
```

**Key features:**
- **Automatic rotation:** integrates with RDS/Aurora to rotate database passwords automatically. The old password remains valid briefly during the rotation window; applications fetch the new password.
- **IAM access control:** secrets are accessed with IAM permissions — no secret to access the secrets manager itself (the IAM role of the service is the credential).
- **Audit trail:** CloudTrail logs every GetSecretValue call. See your AWS notes for details.

**AWS Parameter Store** (SSM) is a cheaper alternative for non-sensitive config and low-rotation secrets — no automatic rotation, no cross-account access, but free for standard parameters.

### HashiCorp Vault

Open-source, cloud-agnostic secrets manager. More powerful than AWS Secrets Manager for complex multi-cloud or on-prem setups.

**Key features:**
- **Dynamic secrets:** instead of storing a database password, Vault generates a short-lived credential on demand (`vault read database/creds/my-role` → new Postgres user valid for 1h). The credential self-destructs. No long-lived DB passwords at all.
- **Secret leasing and renewal:** secrets have a TTL; applications renew leases while they need the secret.
- **Multiple auth backends:** AppRole (for services), AWS IAM, Kubernetes service accounts, LDAP.
- **Encryption as a service:** Vault can encrypt/decrypt data on behalf of applications without exposing keys.

---

## Delivery Patterns

### Inject at Startup

Fetch secrets from the secrets manager when the application starts, store in memory:

```
Container starts → fetch secrets from Secrets Manager → store in memory → app serves requests
```

**Risk:** if the secret is rotated, the in-memory value becomes stale. Restart or periodic refresh needed.

### Sidecar/Init Container (Kubernetes)

A secrets-fetching container runs before the main container, writes secrets to a shared volume:

```
init-container: fetch from Vault → write to /secrets/db-password
main-container: reads /secrets/db-password at startup
```

**Risk:** secret lives as a file on disk. Use in-memory tmpfs mounts.

### Environment Variable Injection (CI/CD)

CI/CD pipelines (GitHub Actions, CircleCI) have native secrets stores. Inject as env vars at build/deploy time:

```yaml
# GitHub Actions
- name: Deploy
  env:
    DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
  run: ./deploy.sh
```

Secrets are masked in logs. Rotate in GitHub Secrets UI; next run picks up the new value.

---

## Rotation

**Why rotate?** Limits blast radius — if a secret leaks, rotation terminates the attacker's access. Required by compliance frameworks (SOC2, PCI-DSS).

**Rotation strategies:**
1. **Generate new secret** at the secrets manager
2. **Update the downstream system** (change the DB password on the RDS instance)
3. **Wait for applications to fetch the new secret** (or restart them)
4. **Deprecate the old secret** (keep it valid briefly for in-flight connections)

AWS Secrets Manager automates steps 1–4 for RDS, Redshift, DocumentDB via Lambda rotation functions.

**Zero-downtime rotation:** have two valid versions during the transition. Applications that cached the old password will get a credential error, re-fetch the new password, and retry. Requires the application to handle credential errors gracefully (fetch-and-retry).

---

## Least Privilege for Secrets

Each service should only access the secrets it needs:

```
payment-service  → access: stripe_api_key, db_password_payments
email-service    → access: sendgrid_api_key, db_password_email
admin-service    → access: (none — uses SSO, not static secrets)
```

If `email-service` is compromised, it cannot access `stripe_api_key`. Enforce with IAM conditions or Vault policies scoped per service identity.
