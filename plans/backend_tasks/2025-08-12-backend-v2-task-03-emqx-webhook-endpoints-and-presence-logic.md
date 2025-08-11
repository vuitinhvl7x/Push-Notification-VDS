# EMQX Webhook Endpoints and Presence Logic

- Origin: Backend – Voucher Handler, EMQX Connectivity, and Strapi Integration Plan v2
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v2.md:1
- Task Number: 3
- Status: Not Started

Objective
- Maintain accurate, signed presence updates with robust idempotency and TTL policies.

Endpoints and Security
- Authenticated webhooks with signature validation (HMAC). IP allowlist optional. Idempotency on event_id/session_id.

Presence Model
- presence:{user_id} tracks status, timestamp, session_id, broker_node. last_seen updated on disconnect; TTL avoids stale online states.

Error Handling
- Reject invalid signatures; ignore duplicates; retry on transient storage errors.

Observability
- Presence transition metrics; event processing latency; idempotent skip counters.

Acceptance Criteria
- Presence reflects ground truth under churn, duplicates have no side effects, and TTL prevents ghost online states.

Dependencies
- Tasks 1-2

Files
- plans/workflow.md