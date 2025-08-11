# JWT Issuance for EMQX Authentication

- Origin: Backend – Voucher Handler, EMQX, and Strapi Integration Plan (v1)
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v1.md:1
- Task Number: 2
- Status: Not Started

Objective
- Provide short-lived EMQX-compatible JWTs bound to user identity, enabling ACL-enforced MQTT connectivity.

Token Design
- Claims: sub=user_id, iat, exp (short TTL), jti (idempotency/trace), aud=emqx, iss=backend.
- Optional custom claims: topics (allowlist pattern like users/{user_id}/vouchers), scope, tenant.
- Signing: Asymmetric (preferred) with key rotation plan; algorithm pinned and validated.

Service Behavior
- Input: authenticated backend principal (e.g., session or API key) maps to user_id.
- Output: token, expires_at, allowed_topics, token_type.
- Rate limit issuance per user to prevent abuse; cache recent tokens until expiry.

ACL Alignment
- Ensure EMQX ACL rules match claim semantics; deny publish/subscribe outside users/{user_id}/#.
- Validate on integration tests that a client cannot publish to another user’s topic.

Security
- Keys stored in secret manager; rotation with overlapping validity. Clock skew tolerance documented. Token replay detection with jti store (short-lived).

Error Handling
- Validation errors for unknown user_id; unauthorized for missing auth; transient errors on signer issues; correlation via request_id.

Observability
- Metrics: tokens_issued, tokens_denied, token_latency, rotation_events. Logs include jti and sub without PII.

Acceptance Criteria
- EMQX accepts tokens; clients connect and are ACL-restricted correctly. Expired tokens rejected; rotation does not interrupt service.

Dependencies
- Task 1

Files
- plans/workflow.md