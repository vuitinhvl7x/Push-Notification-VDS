# Push Gateway Integration

- Origin: Backend – Voucher Handler, EMQX, and Strapi Integration Plan (v1)
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v1.md:1
- Task Number: 7
- Status: Not Started

Objective
- Notify offline users via external Push Gateway when vouchers are retained for later MQTT delivery.

Data Access
- Fetch device_token(s) by user_id from devices table with active status. Support multiple devices per user.

Call Semantics
- Prepare platform-specific payloads (title/body/data) with minimal PII. Include correlation ids for tracing. Respect rate limits and retry policies with exponential backoff and jitter.

Resilience
- Circuit breaker for Push API; queue requests on transient failures with DLQ for persistent errors. Mark tokens stale on provider feedback.

Observability
- Metrics: push_requests, push_success, push_failures_by_code, tokens_marked_stale, retry_counts. Logs obfuscate tokens.

Acceptance Criteria
- Push is sent for offline users only; retries handled; stale tokens cleaned up.

Dependencies
- Tasks 4, 5

Files
- plans/workflow.md