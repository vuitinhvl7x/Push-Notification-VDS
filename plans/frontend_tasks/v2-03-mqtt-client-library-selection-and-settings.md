# V2 Task 03 - MQTT Client Library Selection and Settings

## Objective
Select a compatible MQTT-over-WebSocket client and configure protocol version, session, keepalive, inflight limits, and reconnect policy.

## Implementation Plan
1. Evaluate libraries for platform compatibility and MQTT 3.1.1/5.0 support.
  - Dependencies: Task 1
  - Notes: Consider footprint, reliability, and licensing.
  - Files: plans/workflow.md
  - Status: Not Started
2. Configure session parameters (clean_start/cleanSession, expiry), keepalive, inflight window, message queue limits.
  - Dependencies: Task 1
  - Notes: Align with retained handling strategy.
  - Files: plans/workflow.md
  - Status: Not Started
3. Define reconnect backoff with jitter and max cap; validate under faults.
  - Dependencies: Task 1
  - Notes: Telemetry for retries and successes.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Library choice documented and approved.
- Stable connections with configured limits across conditions.
- Reconnect behavior meets SLOs without storms.

## Potential Risks and Mitigations
1. Library incompatibility or bugs
  Mitigation: POC in staging and vendor/community support plan.
2. Memory/CPU overhead on low-end devices
  Mitigation: Tune inflight and queue limits; measure performance.

## Alternative Approaches
1. Wrap a lower-level WS client to tailor MQTT needs if no suitable library exists.
2. Use MQTT 5 features if platform parity is strong; otherwise default to 3.1.1.

Source: plans/2025-08-12-frontend-miniapp-emqx-and-push-integration-v2.md:1