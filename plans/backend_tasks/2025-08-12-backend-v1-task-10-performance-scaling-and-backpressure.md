# Performance, Scaling, and Backpressure

- Origin: Backend – Voucher Handler, EMQX, and Strapi Integration Plan (v1)
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v1.md:1
- Task Number: 10
- Status: Not Started

Objective
- Ensure reliable fan-out under load with bounded resource usage and graceful degradation.

Throughput Targets
- Define batch sizes and per-node concurrency. Establish SLOs for end-to-end delivery latency and acceptable error budgets.

Backpressure Strategies
- Token buckets for incoming campaigns; per-destination rate limits; queues for push calls; pause/resume controls on overload.

Resilience
- Circuit breakers and bulkheads around EMQX, Redis, and Push. Fallback to retained-only when Push degraded. Adaptive concurrency control.

Load Testing
- Synthetic campaigns with varying fan-out sizes; measure throughput, latency, and error rates. Identify bottlenecks and tune.

Acceptance Criteria
- Meets SLOs under target fan-out; backpressure prevents collapse under overload; graceful degradation paths verified.

Dependencies
- Tasks 5-7

Files
- plans/workflow.md