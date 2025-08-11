# Security and Secrets

- Origin: Backend – Voucher Handler, EMQX Connectivity, and Strapi Integration Plan v2
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v2.md:1
- Task Number: 10
- Status: Not Started

Objective
- Harden the system against credential leaks and unauthorized access while minimizing data exposure.

Practices
- Managed secrets, key rotation, RBAC, TLS everywhere, topic restriction, and PII minimization.

Validation
- Config linting and startup checks for required secrets; periodic rotation drills; penetration tests for topic isolation.

Acceptance Criteria
- Keys rotated without incident; topic isolation verified; no secrets in logs.

Dependencies
- Tasks 2-8

Files
- plans/workflow.md