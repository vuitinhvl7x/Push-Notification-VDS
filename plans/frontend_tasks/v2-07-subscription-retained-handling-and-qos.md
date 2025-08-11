# V2 Task 07 - Subscription, Retained Handling, and QoS

## Objective
Subscribe to users/{user_id}/vouchers at QoS=1, process retained messages deterministically, and deduplicate via voucher_id/message_id.

## Implementation Plan
1. Perform subscription and confirm SUBACK; set QoS=1 for delivery guarantees.
  - Dependencies: Task 6
  - Notes: Define first-subscribe vs reconnect semantics.
  - Files: plans/workflow.md
  - Status: Not Started
2. Implement retained flag handling and local dedup cache with expiration.
  - Dependencies: Task 6
  - Notes: Ensure idempotent UI path.
  - Files: plans/workflow.md
  - Status: Not Started
3. Coordinate with ACK policy (if any) for retention clearing.
  - Dependencies: Task 8
  - Notes: Choose HTTP or topic-based ACK channel.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Retained and live messages render once per voucher_id.
- SUBACK and message flow stable across reconnects.
- Dedup cache size and TTL are controlled.

## Potential Risks and Mitigations
1. Cache misses after app restarts
  Mitigation: Optional minimal persisted last-seen IDs.
2. QoS mismatch increasing duplicates
  Mitigation: Enforce QoS=1 and idempotent processing.

## Alternative Approaches
1. Backend maintains last-seen markers to reduce client dedup burden.
2. Use per-voucher topics for strict isolation.

Source: plans/2025-08-12-frontend-miniapp-emqx-and-push-integration-v2.md:1