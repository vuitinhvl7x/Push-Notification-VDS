# Publish Mechanisms for Backend

## Objective
Choose between Backend as MQTT client or EMQX HTTP Publish API; for MQTT, define connection pool, QoS, retain behavior, and backoff; for HTTP API, define auth, TLS, and rate limits; standardize message envelope (voucher_id/message_id). Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:31 Notes ref: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:33

## Implementation Plan
1. Evaluate and select the primary backend-to-EMQX publish mechanism (MQTT client vs HTTP API).
  - Dependencies: Tasks 1-3. Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:32
  - Notes: Consider latency, reliability, connection management, and operational overhead.
  - Files: plans/workflow.md
  - Status: Not Started
2. Specify operational parameters for the chosen mechanism.
  - Dependencies: Task 1
  - Notes: For MQTT: pool sizing, QoS=1, retain flag, reconnect/backoff. For HTTP: auth, TLS pinning, rate limits.
  - Files: plans/workflow.md
  - Status: Not Started
3. Define a standard message envelope with voucher_id and message_id.
  - Dependencies: Task 1
  - Notes: Include idempotency and tracing fields.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Backend can publish reliably with QoS=1 and optional retain flag to user topics.
- Message envelope is validated and traceable end-to-end.
- Throughput and latency meet SLOs under load.

## Potential Risks and Mitigations
1. Connection storms or pool exhaustion.
  Mitigation: Backpressure, pooling, and rate limiting.
2. Publishing API auth failures.
  Mitigation: Token refresh and retries with jitter.

## Alternative Approaches
1. Use a message bus intermediary with EMQX bridge integration.
2. Use retained messages exclusively for last-known state and push deltas via webhooks.