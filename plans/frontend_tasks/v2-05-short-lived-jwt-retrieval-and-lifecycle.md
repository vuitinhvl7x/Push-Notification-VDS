# V2 Task 05 - Short-Lived JWT Retrieval and Lifecycle

## Objective
Retrieve JWT for MQTT, store in memory only, refresh proactively, and recover from 401/invalid tokens.

## Implementation Plan
1. Implement POST /api/auth call with device context; parse TTL and schedule refresh at 70–80%.
  - Dependencies: Task 4
  - Notes: Include jitter; single-flight renewal.
  - Files: plans/workflow.md
  - Status: Not Started
2. Handle invalidation: detect 401/CONNACK auth errors and trigger re-auth + reconnect.
  - Dependencies: Task 6
  - Notes: Backoff on repeated failures.
  - Files: plans/workflow.md
  - Status: Not Started
3. Clear JWT on logout and ensure no persistence.
  - Dependencies: Task 12
  - Notes: Verify via inspection/telemetry.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- JWT refreshes occur before expiry with minimal disconnects.
- Auth errors recover via re-auth without user disruption.
- No token persisted at rest.

## Potential Risks and Mitigations
1. Token churn impacting UX
  Mitigation: Adequate TTL and background refresh.
2. Race between refresh and reconnect
  Mitigation: Serialize auth and connection state transitions.

## Alternative Approaches
1. MQTT 5 enhanced auth for in-session refresh if supported.
2. Slightly longer TTL with stricter scoping to reduce refresh frequency.

Source: plans/2025-08-12-frontend-miniapp-emqx-and-push-integration-v2.md:1