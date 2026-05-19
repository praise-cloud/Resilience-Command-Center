# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x     | ✅ Active development |

## Reporting a Vulnerability

The Resilience Command Center (RCC) manages infrastructure and credentials across multiple client projects. A security vulnerability here is especially critical. Please report any issues immediately and confidentially.

**Please do NOT report security vulnerabilities through public GitHub issues.**

Report via email to: **security@rcc.dev**

You should receive a response within 24 hours (critical) or 48 hours (standard). If you do not receive a response, escalate via the same channel.

### What to Include

- Type of vulnerability and severity assessment
- Affected component (multi-tenant isolation, connector framework, secret vault, AI engine, etc.)
- Step-by-step reproduction instructions
- Proof-of-concept (if available)
- Potential business impact

## Security Architecture

### Multi-Tenant Isolation

- **Data Segregation:** Each client project is fully isolated. No project can access another project's data, credentials, pipelines, or infrastructure
- **Row-Level Security:** Database queries enforce project-scoped access at the query level, not just the application layer
- **Credential Isolation:** Encrypted credentials per project use unique encryption keys. Compromise of one project does not leak others

### Credential & Secret Management

- **Encryption at Rest:** All stored credentials (API keys, tokens, cloud access keys) are encrypted using AES-256-GCM with per-project keys
- **Encryption in Transit:** All API traffic uses TLS 1.3. Connector-to-external-service traffic is encrypted end-to-end
- **Ephemeral Credentials:** RCC prefers OAuth and short-lived tokens over long-lived secrets. Tokens are never logged or exposed in error messages
- **No Plaintext:** Secrets are never stored, cached, or logged in plaintext at any layer (application, database, cache, or logs)

### Authentication & Authorization

- **User Authentication:** Supports OAuth 2.0 / OIDC (GitHub, Google, SSO) with optional MFA enforcement
- **Role-Based Access Control (RBAC):** Three-tier roles: Owner, Editor, Viewer. Granular permissions per project
- **Session Management:** Short-lived JWT tokens with refresh rotation. Sessions are invalidated on password change or MFA reset
- **API Authentication:** All API endpoints require valid bearer tokens. Rate limiting and brute-force protection applied

### Connector Security

- **Scope Limitation:** Each connector requests the minimum scope/ permission required (e.g., read-only repo access, not admin)
- **Token Rotation:** Connector tokens are stored encrypted and rotated on a schedule or on security events
- **Webhook Verification:** Incoming webhooks are verified using HMAC signatures before processing
- **Outbound Controls:** Connector outbound traffic is restricted to authorized endpoints only (no arbitrary URL fetching)

### AI Engine Security

- **Data Minimization:** Only relevant context (pipeline logs, metrics, infra state) is sent to LLM providers. Full credential values, raw secrets, and PII are stripped
- **Provider Agnostic:** Supports local LLMs (Ollama) for air-gapped or compliance-sensitive deployments. No vendor lock-in for AI
- **Audit Logging:** All AI queries and responses are logged for compliance and review. Sensitive data is masked before logging

### Infrastructure Security (RCC Itself)

- **RCC's Own Infrastructure:** RCC eats its own dog food — deployed via Terraform with IaC scanning, CI/CD with security gates, and full observability
- **Database:** PostgreSQL with encryption at rest, audit logging, and connection pooling with auth
- **Redis:** Password-protected with ACLs. Used for cache and pub/sub — no persistent secrets stored in Redis
- **Container Security:** RCC containers run as non-root users with read-only filesystems where possible

### Incident Response

- **Monitoring:** 24/7 monitoring of authentication failures, unusual API patterns, and data access anomalies
- **Containment:** Automated credential revocation on detection of a potential breach. Multi-tenant isolation prevents blast radius expansion
- **Forensics:** Full audit trail of user actions, API calls, and data access for post-incident analysis
- **Notification:** Affected project owners are notified within 24 hours of confirmed security incidents per our SLA

## Compliance

RCC is designed to support compliance with:

- **SOC 2** — Access controls, data encryption, monitoring
- **GDPR** — Data segregation, right to deletion, audit trails
- **ISO 27001** — Information security management

## Responsible Disclosure

We ask that you:

- Allow 90 days for remediation before public disclosure
- Do not access, modify, or exfiltrate data belonging to other tenants
- Do not perform denial-of-service testing or destructive actions
- Report in good faith

## Bug Bounty

We maintain a private bug bounty program for validated security researchers. Please contact security@rcc.dev for details.

## Recognition

Researchers who report valid vulnerabilities will be acknowledged in our security hall of fame (with permission).
