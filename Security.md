# Security

How to lock down a Bernstein deployment for production use.

---

## Authentication

### API Authentication

By default, the task server has no authentication. Enable it for any non-local deployment:

```yaml
# bernstein.yaml
auth:
  enabled: true
  method: "jwt"         # jwt | oidc | bearer
  jwt_secret: "${BERNSTEIN_JWT_SECRET}"
  token_expiry_s: 3600
```

### SSO/OIDC Integration

For enterprise deployments:

```yaml
auth:
  enabled: true
  method: "oidc"
  oidc:
    issuer_url: "https://idp.yourcompany.com"
    client_id: "bernstein-prod"
    client_secret: "${OIDC_CLIENT_SECRET}"
    redirect_uri: "https://bernstein.yourcompany.com/auth/callback"
    scopes: ["openid", "profile", "email", "groups"]
    role_mapping:
      platform-admins: "admin"
      dev-team: "operator"
      default: "viewer"
```

### Dashboard Authentication

```yaml
dashboard_auth:
  enabled: true
  password: "${BERNSTEIN_DASHBOARD_PASSWORD}"
  session_timeout_s: 1800
```

---

## Network Security

### IP Allowlisting

```yaml
network:
  allowed_ips:
    - "10.0.0.0/8"
    - "172.16.0.0/12"
    - "203.0.113.0/24"
```

Localhost (127.0.0.1, ::1) is always allowed. Health endpoints are exempt from IP checks.

### Rate Limiting

```yaml
rate_limits:
  "/tasks":
    requests_per_minute: 100
    burst: 20
  "/tasks/*/complete":
    requests_per_minute: 50
    burst: 10
```

### TLS Termination

Bernstein does not terminate TLS directly. Use a reverse proxy (nginx, Caddy). See [Deployment](Deployment) for configuration examples.

---

## Model Routing Policy

CISO-level control over where code and data are sent:

```yaml
model_policy:
  # Only these providers touch your code
  allowed_providers: [anthropic]
  prefer: anthropic

  # Or deny specific providers
  denied_providers: [openai, cohere]
```

Policy is enforced **before** any routing decision. Denied providers are never offered to the router.

<details>
<summary>Example: Code never leaves Anthropic</summary>

```yaml
model_policy:
  allowed_providers: [anthropic]
  prefer: anthropic
```

Effect: All tasks use Anthropic. No fallback to other providers.
</details>

<details>
<summary>Example: Local models only (no cloud APIs)</summary>

```yaml
model_policy:
  allowed_providers: [ollama]
```

Effect: Only local Ollama models. Zero cloud API calls.
</details>

<details>
<summary>Example: Block specific providers (compliance)</summary>

```yaml
model_policy:
  denied_providers: [openai, cohere]
  prefer: anthropic
```

Effect: Use any provider except OpenAI/Cohere.
</details>

Validate with `bernstein config validate`.

---

## Audit Logging

### Immutable Audit Log

Bernstein uses HMAC-chained entries for tamper evidence:

```yaml
audit:
  enabled: true
  retention_days: 90
  archive_compressed: true
```

### SIEM Export

```yaml
audit_export:
  target: "splunk"      # splunk | elasticsearch | cloudwatch
  splunk:
    endpoint: "https://splunk.yourcompany.com:8088"
    token: "${SPLUNK_HEC_TOKEN}"
    index: "bernstein-audit"
```

### Integrity Verification

```bash
bernstein admin verify-audit-log
bernstein admin verify-audit-log --from 2026-01-01 --to 2026-03-31
```

### Secret Rotation

```bash
bernstein admin rotate-audit-key
```

---

## Agent Sandboxing

### File System Restrictions

```yaml
sandbox:
  allowed_paths:
    - "src/"
    - "tests/"
    - "docs/"
  denied_paths:
    - ".env"
    - ".sdd/config/"
    - "credentials/"
    - "*.pem"
    - "*.key"
```

### Command Restrictions

```yaml
command_policy:
  allowed:
    - "git *"
    - "npm *"
    - "python *"
    - "pytest *"
  denied:
    - "rm -rf /"
    - "curl * | sh"
    - "sudo *"
```

### Network Restrictions

```yaml
agent_network:
  allow_outbound: false
  allowed_hosts:
    - "api.anthropic.com"
    - "api.openai.com"
```

---

## Data Protection

### PII Detection

Scan agent outputs for sensitive data:

```yaml
pii_gate:
  enabled: true
  patterns:
    - "\\b\\d{3}-\\d{2}-\\d{4}\\b"    # SSN
    - "\\b[A-Z0-9._%+-]+@[A-Z0-9.-]+\\.[A-Z]{2,}\\b"  # Email
  action: "redact"      # redact | block | warn
```

### Data Residency

```yaml
data_residency:
  tenant_policies:
    eu-tenant:
      allowed_regions: ["eu-west", "eu-central"]
      enforce_strict: true
```

### Encryption at Rest

Encrypt the `.sdd` state directory:

```bash
# Linux (LUKS)
cryptsetup luksFormat /dev/sdb1
cryptsetup open /dev/sdb1 bernstein-state

# macOS (encrypted APFS)
diskutil apfs addVolume disk1 APFS bernstein-state -passphrase
```

---

## Dependency Scanning

```yaml
dependency_scan:
  enabled: true
  block_on_critical: true
  allowed_licenses:
    - "MIT"
    - "Apache-2.0"
    - "BSD-2-Clause"
    - "BSD-3-Clause"
```

---

## Production Checklist

Before deploying to production:

- [ ] Authentication enabled (JWT, OIDC, or bearer)
- [ ] TLS termination via reverse proxy
- [ ] IP allowlisting configured
- [ ] Rate limiting enabled
- [ ] Audit logging active and exported to SIEM
- [ ] Agent sandboxing configured (file paths, commands)
- [ ] Secrets in environment variables, not config files
- [ ] `.sdd` directory on encrypted volume
- [ ] Backup and restore tested
- [ ] PII detection enabled
- [ ] Dependency scanning enabled
- [ ] Dashboard password set
- [ ] Health checks configured in load balancer
- [ ] Model policy reviewed and validated
