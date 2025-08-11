# Devices Registration Endpoint

- Origin: Backend – Voucher Handler, EMQX, and Strapi Integration Plan (v1)
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v1.md:1
- Task Number: 4
- Status: Not Started

Objective
- Maintain a clean, deduplicated mapping of users to device tokens for push notifications.

Endpoint
- POST /api/devices: Accepts user_id, device_token, platform, app_version (optional), device_metadata (optional). Idempotent upsert on (user_id, device_token).

Data Model
- Table devices: id, user_id, device_token (unique with user), platform, created_at, updated_at, last_seen_at, status (active, stale), metadata.

Validation and Hygiene
- Validate token format per platform; normalize case/whitespace. Enforce unique(user_id, device_token). Mark stale tokens on push feedback.

Auditing
- Record admin or user context for changes; emit audit events for create/update.

Security
- Do not store PII beyond necessary identifiers. Restrict endpoint to authenticated callers.

Observability
- Metrics: devices_upserted, devices_conflicted, devices_invalid, tokens_stale. Logs include user_id hash and device_token hash, not raw tokens.

Acceptance Criteria
- Idempotent behavior verified; duplicates prevented; retrieval by user_id performs within target latency.

Dependencies
- Task 1

Files
- plans/workflow.md