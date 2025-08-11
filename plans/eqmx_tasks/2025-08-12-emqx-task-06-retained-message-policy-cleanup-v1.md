# Retained Message Policy and Cleanup

## Objective
Enable retained messages on users/{user_id}/vouchers and define cleanup via client ACK or time-based TTL; ensure latest-only retained message per user if required; document procedures for stuck retained messages. Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:37 Notes ref: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:39

## Implementation Plan
1. Define retained message usage policy for per-user voucher topics.
  - Dependencies: Tasks 3-5. Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:38
  - Notes: Decide latest-only vs multi-message retention.
  - Files: plans/workflow.md
  - Status: Not Started
2. Specify cleanup strategies using client ACKs or TTL-based expiry.
  - Dependencies: Task 1
  - Notes: Describe how backend detects delivery and triggers deletes if needed.
  - Files: plans/workflow.md
  - Status: Not Started
3. Document operational runbooks for diagnosing and clearing stuck retained messages.
  - Dependencies: Task 1
  - Notes: Include metrics and alert thresholds.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Retained messages are delivered on reconnect and reflect the latest intended state.
- Cleanup mechanisms remove stale retained messages within policy windows.
- Monitoring shows bounded retained message counts per user/topic.

## Potential Risks and Mitigations
1. Retained message accumulation increasing broker memory/disk usage.
  Mitigation: Latest-only policy and proactive TTL cleanup; monitoring.
2. Premature deletion causing missed deliveries.
  Mitigation: ACK-based deletion with fallback TTL.

## Alternative Approaches
1. Avoid retained messages; send last-known state on connect from Backend.
2. Use per-user state store and on-demand retrieval over HTTP.