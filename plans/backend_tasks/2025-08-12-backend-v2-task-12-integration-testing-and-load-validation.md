# Integration Testing and Load Validation

- Origin: Backend – Voucher Handler, EMQX Connectivity, and Strapi Integration Plan v2
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v2.md:1
- Task Number: 12
- Status: Not Started

Objective
- Validate correctness and performance across all flows with chaos and load tests.

Scenarios
- Online/offline flows, webhook retries, JWT expiry/rotation, retained delivery after reconnect, EMQX node failover.

Load and Chaos
- Fan-out sizes performance tests; inject failures in EMQX/Redis/Push; verify recovery and SLO adherence.

Acceptance Criteria
- All scenarios pass with documented metrics; regressions tracked.

Dependencies
- Tasks 1-11

Files
- plans/workflow.md