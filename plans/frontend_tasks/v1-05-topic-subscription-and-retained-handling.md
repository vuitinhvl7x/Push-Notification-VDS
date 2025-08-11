# V1 Task 05 - Topic Subscription and Retained Handling

## Objective
Subscribe to the per-user vouchers topic at QoS=1 and handle retained messages deterministically with de-duplication.

## Implementation Plan
1. Subscribe to users/{user_id}/vouchers with QoS=1 and confirm SUBACK handling.
  - Dependencies: Task 4
  - Notes: Define first-subscription vs reconnect behavior.
  - Files: plans/workflow.md
  - Status: Not Started
2. Implement retained message detection and ordered processing on initial subscribe/reconnect.
  - Dependencies: Task 4
  - Notes: Use message/voucher IDs for deduplication via short-lived cache.
  - Files: plans/workflow.md
  - Status: Not Started
3. Document retention-clearing/ACK policy if required by backend.
  - Dependencies: Task 6
  - Notes: Choose HTTP or ACK topic approach.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- SUBACK received; retained messages processed exactly-once per voucher_id.
- No duplicate UI updates when retained and live messages overlap.
- Logs show correct retained flag handling.

## Potential Risks and Mitigations
1. Duplicate processing on reconnect
  Mitigation: Stable IDs and dedup cache; session expiry alignment.
2. Out-of-order retained/live sequencing
  Mitigation: Apply deterministic ordering rules and idempotent UI rendering.

## Alternative Approaches
1. Disable retained and fetch on reconnect (higher latency, simpler state).
2. Use per-voucher topics if message fan-out becomes heavy.

Source: plans/2025-08-12-frontend-miniapp-emqx-and-push-integration-v1.md:1