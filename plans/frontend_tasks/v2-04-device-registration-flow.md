# V2 Task 04 - Device Registration Flow

## Objective
Implement idempotent device registration using device_token to enable push and correlate MQTT events.

## Implementation Plan
1. Define POST /api/devices contract for upsert (user_id, device_token, platform) and error handling.
  - Dependencies: Task 3
  - Notes: Retries and backoff policy defined.
  - Files: plans/workflow.md
  - Status: Not Started
2. Integrate token retrieval and trigger registration on app start and token refresh.
  - Dependencies: Task 1
  - Notes: Handle logout and token invalidation.
  - Files: plans/workflow.md
  - Status: Not Started
3. Telemetry for registration outcomes and timings.
  - Dependencies: Task 11
  - Notes: Pseudonymous identifiers only.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Registration succeeds idempotently and updates on token change.
- Retries converge on transient failures.
- Events logged with low error rate.

## Potential Risks and Mitigations
1. Backend contention/rate limits
  Mitigation: Backoff with jitter and caching last success.
2. Token lifecycle mismatches
  Mitigation: Immediate re-register on token changes.

## Alternative Approaches
1. Lazy registration on first voucher interaction.
2. Batch-device endpoints if platform supports.

Source: plans/2025-08-12-frontend-miniapp-emqx-and-push-integration-v2.md:1