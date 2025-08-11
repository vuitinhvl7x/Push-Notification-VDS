# EMQX Integration Endpoints (Webhooks)

- Origin: Backend – Voucher Handler, EMQX, and Strapi Integration Plan (v1)
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v1.md:1
- Task Number: 3
- Status: Not Started

Objective
- Receive EMQX lifecycle events and maintain accurate, idempotent presence state for users.

Endpoints
- POST /webhooks/emqx/client.connected: Authenticated via shared secret or HMAC header; idempotent on (session_id, timestamp). Updates presence online.
- POST /webhooks/emqx/client.disconnected: Authenticated; idempotent; updates presence offline and last_seen.

Payload Expectations
- client_id, user_id, session_id, node, ts, reason (for disconnect), ip, ua (optional). Unknown/malformed fields ignored with warning.

Processing Semantics
- Exactly-once effect per unique event id; de-dup via Redis SET or short TTL key on event_id.
- Retries: 429/5xx cause retry by EMQX; backoff supported. Handlers must be idempotent.

Redis Presence
- presence:{user_id} = {status, timestamp, session_id, broker_node, last_seen}. TTL applied to auto-clear stale online entries.

Security
- Validate signature/HMAC; enforce IP allowlist if feasible. Reject unauthenticated requests with 401 and no side effects.

Observability
- Metrics: webhook_requests, webhook_errors_by_type, presence_transitions, idempotent_skips. Traces include event_id and session_id.

Failure Modes
- Redis unavailable: buffer in memory with short queue and drop policy; emit alerts. EMQX retry compensates transient issues.

Acceptance Criteria
- Presence reflects real client state during connect/disconnect churn; duplicate events cause no duplication of effects.

Dependencies
- Tasks 1, 2

Files
- plans/workflow.md