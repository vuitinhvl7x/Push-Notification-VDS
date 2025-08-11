# Voucher Distribution Orchestrator

- Origin: Backend – Voucher Handler, EMQX Connectivity, and Strapi Integration Plan v2
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v2.md:1
- Task Number: 5
- Status: Not Started

Objective
- Execute hybrid voucher fan-out with correctness, resilience, and clear reporting.

Input/Output
- Input: voucher_details, user_ids, request_id, options. Output: per-user results, summary stats, and correlation ids.

Algorithm
- Partition user_ids; for each user read presence; publish MQTT (retain based on offline); trigger Push for offline; handle errors per user and continue.

Idempotency
- Use request_id+voucher_id to suppress duplicates across retries. Map to message_id for traceability.

Concurrency and Backpressure
- Bounded concurrency, rate limits, circuit breakers; fallback to retained-only on push degradation.

Observability
- Per-user spans; metrics for attempts/success/failure; campaign-level aggregation and reporting.

Acceptance Criteria
- Deterministic outcomes on retries; partial failures reported; SLOs achieved.

Dependencies
- Tasks 1-4

Files
- plans/workflow.md