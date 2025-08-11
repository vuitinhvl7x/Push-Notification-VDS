# Observability and Auditing

- Origin: Backend – Voucher Handler, EMQX, and Strapi Integration Plan (v1)
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v1.md:1
- Task Number: 8
- Status: Not Started

Objective
- Provide end-to-end visibility across webhooks, presence, distribution, publishing, and push with auditable records.

Logging
- Structured logs with correlation_id/request_id/voucher_id/user_id (hashed) across services. Log levels tuned; PII avoidance enforced.

Metrics
- Counters and histograms for presence transitions, distribution outcomes, publish success/failure, retained deliveries, push sends/failures. Per-campaign aggregations.

Tracing
- Spans for webhook handling, per-user fan-out, publish, and push calls. Propagate context via headers and message metadata.

Auditing
- Record admin-triggered operations from Strapi with who/what/when context and outcomes; immutable store with retention policy.

Dashboards and Alerts
- Dashboards for campaign success rates, latency percentiles, error ratios. Alerts for EMQX/Push degradation, Redis errors, token issuance failures.

Acceptance Criteria
- Dashboards populated; alerts simulate correctly; audit trails retrievable for targeted time windows.

Dependencies
- Tasks 3-7

Files
- plans/workflow.md