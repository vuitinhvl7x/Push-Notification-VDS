# Push Gateway Integration

- Origin: Backend – Voucher Handler, EMQX Connectivity, and Strapi Integration Plan v2
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v2.md:1
- Task Number: 8
- Status: Not Started

Objective
- Notify offline users via Push Gateway with resilience and rate-limit awareness.

Behavior
- Retrieve active device tokens; construct minimal payloads; adhere to provider-specific constraints; implement retries with jitter; circuit breaker and DLQ.

Observability
- Metrics and logs for requests, successes, failures, stale token handling, and latency.

Acceptance Criteria
- Push only for offline users; robust handling of rate limits and transient failures.

Dependencies
- Tasks 4-5

Files
- plans/workflow.md