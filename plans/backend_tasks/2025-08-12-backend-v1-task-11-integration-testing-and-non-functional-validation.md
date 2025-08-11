# Integration Testing and Non-Functional Validation

- Origin: Backend – Voucher Handler, EMQX, and Strapi Integration Plan (v1)
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v1.md:1
- Task Number: 11
- Status: Not Started

Objective
- Validate end-to-end behavior across online/offline flows, resilience, and performance.

Test Matrix
- Online user path: immediate MQTT receipt.
- Offline user path: retained + push, later MQTT on reconnect.
- Webhook retries/idempotency under duplicates.
- JWT expiry handling and rotation.
- EMQX node failover and reconnect behavior.

Non-Functional
- Load tests for fan-out sizes; chaos tests for Redis/EMQX/Push degradation; latency and error SLO verification.

Tooling
- Use reproducible datasets and fixtures; collect traces/metrics during tests; generate reports with pass/fail and percentiles.

Acceptance Criteria
- All paths validated with documented results; regressions tracked with baseline comparisons.

Dependencies
- Tasks 1-10

Files
- plans/workflow.md