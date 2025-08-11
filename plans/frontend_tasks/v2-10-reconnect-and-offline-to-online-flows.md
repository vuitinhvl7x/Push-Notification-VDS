# V2 Task 10 - Reconnect and Offline-to-Online Flows

## Objective
Implement automatic reconnect with preserved session (when supported) and ensure retained delivery without API polling.

## Implementation Plan
1. Implement reconnect with backoff and session preservation where supported.
  - Dependencies: Task 6, Task 7
  - Notes: Detect auth vs network errors and act accordingly.
  - Files: plans/workflow.md
  - Status: Not Started
2. On reconnect, process retained delivery deterministically and maintain dedup state across short disconnects.
  - Dependencies: Task 7
  - Notes: Optionally persist last-seen marker.
  - Files: plans/workflow.md
  - Status: Not Started
3. Provide UX signals for transient errors; avoid disrupting primary flows.
  - Dependencies: Task 8
  - Notes: Accessible indicators and retry options.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Reconnects succeed with no storming behavior.
- Retained messages appear promptly after reconnect without duplication.
- UX remains smooth during network transitions.

## Potential Risks and Mitigations
1. Storming reconnect under DNS/outage
  Mitigation: Circuit breaker and backoff caps.
2. Lost dedup on app restart
  Mitigation: Minimal persisted cache with TTL if needed.

## Alternative Approaches
1. Temporarily disable MQTT when network quality is poor.
2. Rely on push-only path during extended outages.

Source: plans/2025-08-12-frontend-miniapp-emqx-and-push-integration-v2.md:1