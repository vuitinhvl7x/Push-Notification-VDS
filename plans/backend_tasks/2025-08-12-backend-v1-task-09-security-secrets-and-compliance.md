# Security, Secrets, and Compliance

- Origin: Backend – Voucher Handler, EMQX, and Strapi Integration Plan (v1)
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v1.md:1
- Task Number: 9
- Status: Not Started

Objective
- Protect credentials, minimize data exposure, and enforce least privilege across systems.

Secrets Management
- Store JWT signing keys, EMQX webhook secrets, Push API credentials in a managed secrets store. Rotate regularly with dual-publish windows.

Access Controls
- Service-to-service auth with scoped tokens/keys. Topic-level ACL restrictions. Admin operations gated by RBAC in Strapi.

Data Minimization
- Vouchers avoid PII; payloads include only necessary fields. Logs and metrics do not contain raw tokens or personal data.

Transport Security
- TLS required for all external and internal connections; certificate pinning where feasible.

Compliance and Audits
- Document data flows; retention policies for logs/audits; incident response procedures.

Acceptance Criteria
- Secrets never logged; successful key rotation without downtime; RBAC validated in Strapi flows.

Dependencies
- Tasks 2-7

Files
- plans/workflow.md