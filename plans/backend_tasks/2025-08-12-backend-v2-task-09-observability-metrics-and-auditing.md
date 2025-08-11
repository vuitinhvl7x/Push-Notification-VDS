# Observability, Metrics, and Auditing

- Origin: Backend – Voucher Handler, EMQX Connectivity, and Strapi Integration Plan v2
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v2.md:1
- Task Number: 9
- Status: Not Started

Objective
- Full-stack visibility, dashboards, and alerts for the distribution system.

Metrics
- Webhook throughput and errors; presence updates; publish success/failure; retained deliveries; push outcomes; per-campaign results.

Tracing and Logging
- Distributed traces across webhook -> orchestrator -> publish/push; structured logs with correlation ids.

Dashboards and Alerts
- Prebuilt dashboards for SLOs; alerts on sustained error rates, latency spikes, and resource saturation.

Auditing
- Immutable records for admin actions and sensitive operations.

Acceptance Criteria
- Dashboards reflect real activity; alerts fire appropriately; audit queries return expected results.

Dependencies
- Tasks 3-8

Files
- plans/workflow.md