# V1 Task 03 - Short-Lived JWT Retrieval for MQTT

## Objective
Obtain a short-lived JWT for MQTT authentication, store only in memory, and manage proactive renewals and logout clearing.

## Implementation Plan
1. Define backend endpoint and request context to obtain JWT with appropriate TTL and scopes.
  - Dependencies: Task 2
  - Notes: Include device context for observability; handle 401/expiry flows.
  - Files: plans/workflow.md
  - Status: Not Started
2. Implement in-memory storage and a renewal scheduler at ~70–80% of TTL with jitter.
  - Dependencies: Task 1
  - Notes: Ensure no persistent storage; clear on logout.
  - Files: plans/workflow.md
  - Status: Not Started
3. Integrate error handling to trigger re-auth on invalid/expired tokens and coordinate with reconnect logic.
  - Dependencies: Task 2
  - Notes: Telemetry for failures and durations.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- JWT is retrieved and used for MQTT connects without persistence.
- Renewals occur before expiry; sessions remain connected across renewals.
- Telemetry indicates low 401/expiry-related disconnects.

## Potential Risks and Mitigations
1. Renewal race conditions
  Mitigation: Single-flight renewal and token versioning; short grace periods.
2. Excessive renewal churn
  Mitigation: Reasonable TTL and renewal window; backoff on repeated failures.

## Alternative Approaches
1. Use MQTT 5 enhanced auth flow if supported to refresh credentials without reconnect.
2. Extend TTL slightly to reduce renewal frequency while maintaining security posture.

Source: plans/2025-08-12-frontend-miniapp-emqx-and-push-integration-v1.md:1