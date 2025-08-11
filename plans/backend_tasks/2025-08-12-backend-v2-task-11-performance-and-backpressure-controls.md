# Performance and Backpressure Controls

- Origin: Backend – Voucher Handler, EMQX Connectivity, and Strapi Integration Plan v2
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v2.md:1
- Task Number: 11
- Status: Not Started

Objective
- Maintain throughput and stability during campaigns with explicit backpressure and fallbacks.

Controls
- Batch sizes, per-node concurrency, queueing for push, resource guards, and adaptive throttling. Fallback modes on 429s and upstream timeouts.

Load Validation
- Campaign simulations measuring latency, success rates, and saturation points; tune controls accordingly.

Acceptance Criteria
- Meets SLOs under expected load; graceful degradation without cascading failures.

Dependencies
- Tasks 5-8

Files
- plans/workflow.md