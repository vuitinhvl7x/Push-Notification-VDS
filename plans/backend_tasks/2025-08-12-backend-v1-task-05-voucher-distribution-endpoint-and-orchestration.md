# Voucher Distribution Endpoint and Orchestration

- Origin: Backend – Voucher Handler, EMQX, and Strapi Integration Plan (v1)
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v1.md:1
- Task Number: 5
- Status: Not Started

Objective
- Fan-out voucher deliveries to users with hybrid delivery policy (real-time via MQTT, offline via retained + Push).

Endpoint
- POST /api/vouchers/distribute: Input voucher_details, user_ids, request_id, options (concurrency, dry_run). Output per-user results and summary counts.

Flow
- Validate voucher schema and user list size limits; shard/batch as needed.
- For each user: read presence from Redis.
  - If online: publish MQTT QoS=1 without retain.
  - If offline: publish MQTT QoS=1 with retain=true, then enqueue Push Gateway call.
- Collect per-user outcomes; continue on errors; return partial failures with reasons.

Idempotency and Ordering
- Idempotency key = request_id + voucher_id. Store message_id mapping to avoid duplicate publishes and push triggers. Maintain per-user ordering where required with lightweight queue.

Bounded Concurrency and Backpressure
- Limit concurrent publishes and push calls; implement circuit breakers for EMQX and Push APIs. Fallback modes: pause push on 429s; degrade to retained-only when push unhealthy.

Security
- Authenticate caller (e.g., Strapi service account); authorize action scope. Avoid embedding sensitive PII in voucher payloads.

Observability
- Metrics: publish_attempts/success/failure, retained_set, push_attempts/success/failure, latency percentiles, per-campaign outcomes. Traces: one span per user fan-out.

Acceptance Criteria
- Online users receive immediate MQTT; offline users get retained + push; retries do not produce duplicates; detailed per-user status returned.

Dependencies
- Tasks 1-4

Files
- plans/workflow.md