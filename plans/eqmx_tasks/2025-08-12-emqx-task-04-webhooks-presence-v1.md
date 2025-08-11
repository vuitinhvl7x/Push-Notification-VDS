# Webhooks for Presence

## Objective
Configure client.connected and client.disconnected webhooks to Backend with retry policy, timeouts, signing/secret verification, and payload schema mapping to Redis presence keys. Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:25 Notes ref: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:27

## Implementation Plan
1. Define webhook endpoints for connect/disconnect events with TLS and authentication.
  - Dependencies: Tasks 1-2. Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:26
  - Notes: Include headers, signature scheme, and expected response codes.
  - Files: plans/workflow.md
  - Status: Not Started
2. Establish retry, timeout, and dead-letter policies for failed deliveries.
  - Dependencies: Task 1
  - Notes: Backoff strategy and max retry limits.
  - Files: plans/workflow.md
  - Status: Not Started
3. Define payload schema and Redis key mapping for presence states.
  - Dependencies: Task 1
  - Notes: Include user_id, connection_id, timestamps, and signature.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Webhook requests are signed, validated, and processed reliably by Backend.
- Presence states in Redis accurately reflect client connections and disconnections.
- Retry and dead-letter metrics are observable and within thresholds.

## Potential Risks and Mitigations
1. Webhook delivery failures or Backend downtime.
  Mitigation: Retries with exponential backoff, DLQ logging, and alerting.
2. Signature verification bugs.
  Mitigation: Test vectors and strict canonicalization of signed content.

## Alternative Approaches
1. Use native MQTT Last Will and Testament signals for presence where suitable.
2. Stream EMQX events to a message bus (e.g., Kafka) instead of direct webhooks.