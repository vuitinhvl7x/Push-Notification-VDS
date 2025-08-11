# V1 Task 07 - Reconnect and Offline-to-Online Scenarios

## Objective
Ensure automatic reconnect with state restoration and proper retained delivery on network transitions.

## Implementation Plan
1. Implement reconnect with exponential backoff and jitter that cooperates with JWT renewal.
  - Dependencies: Task 4, Task 5
  - Notes: Detect auth vs network failures and act accordingly.
  - Files: plans/workflow.md
  - Status: Not Started
2. Restore subscription state and process retained messages after reconnect without polling.
  - Dependencies: Task 5
  - Notes: Maintain dedup cache across short disconnects.
  - Files: plans/workflow.md
  - Status: Not Started
3. Provide user feedback for prolonged connectivity issues without disrupting UX.
  - Dependencies: Task 5
  - Notes: Non-intrusive indicators and retry controls.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Reconnects eventually succeed under transient conditions without storms.
- Retained messages deliver on reconnect and render once.
- UX remains responsive during offline periods.

## Potential Risks and Mitigations
1. Reconnect loops during outages
  Mitigation: Backoff caps and circuit breaker.
2. Lost dedup state across restarts
  Mitigation: Minimal persisted markers with short TTLs if needed.

## Alternative Approaches
1. Suspend MQTT during poor connectivity via feature flag.
2. Fall back to push-only path temporarily.

Source: plans/2025-08-12-frontend-miniapp-emqx-and-push-integration-v1.md:1