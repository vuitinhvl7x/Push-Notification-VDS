# Devices Registration Endpoint (PostgreSQL)

- Origin: Backend – Voucher Handler, EMQX Connectivity, and Strapi Integration Plan v2
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v2.md:1
- Task Number: 4
- Status: Not Started

Objective
- Provide an idempotent registry of user devices for push notifications.

Endpoint and Behavior
- POST /api/devices: Upsert on (user_id, device_token). Cleanup stale tokens based on provider feedback or inactivity windows.

Data and Constraints
- Enforce unique(user_id, device_token). Track created_at, updated_at, last_seen_at, platform, status. Soft-delete or mark stale rather than hard delete.

Audit and Security
- Record who/what/when for changes. Authenticate caller. Avoid storing unnecessary PII.

Observability
- Device registry metrics and logs; visibility into churn and stale cleanup.

Acceptance Criteria
- Idempotent upsert works; stale cleanup policy effective; audit and metrics in place.

Dependencies
- Task 1

Files
- plans/workflow.md