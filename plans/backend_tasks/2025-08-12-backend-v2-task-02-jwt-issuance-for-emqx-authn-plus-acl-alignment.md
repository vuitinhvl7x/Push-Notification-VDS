# JWT Issuance for EMQX (AuthN + ACL Alignment)

- Origin: Backend – Voucher Handler, EMQX Connectivity, and Strapi Integration Plan v2
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v2.md:1
- Task Number: 2
- Status: Not Started

Objective
- Provide robust EMQX JWTs aligned to ACL model, with documented validation knobs and rotation.

Claims and Validation
- sub, iat, exp, jti, aud=emqx, iss=backend, optional acl claims. Document clock skew allowance and mandatory headers.

EMQX Config Alignment
- Document issuer, audience, algorithm, and claim mappings required in EMQX. Provide config validation checklist.

Rotation Plan
- Staged key rotation with dual verification window and monitoring for rejected tokens during rollout.

Observability and Limits
- Metrics for issuance and denials; rate limits per user. Logs redact sensitive keys.

Acceptance Criteria
- Tokens accepted by EMQX; ACLs restrict clients to their topics; rotation succeeds without client disruption.

Dependencies
- Task 1

Files
- plans/workflow.md