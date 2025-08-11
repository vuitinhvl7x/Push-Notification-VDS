# Resilience and Failover

## Objective
Configure session persistence where supported, avoid shared subscriptions for per-user topics, define reconnection strategies, and validate behavior on node failover and network partitions. Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:55 Notes ref: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:57

## Implementation Plan
1. Define session persistence and clean session policies per client type.
  - Dependencies: Tasks 1-7. Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:56
  - Notes: Align with retained message strategy and delivery guarantees.
  - Files: plans/workflow.md
  - Status: Not Started
2. Document reconnection and backoff strategies for clients.
  - Dependencies: Task 1
  - Notes: Jittered backoff, max attempts, and state resync on reconnect.
  - Files: plans/workflow.md
  - Status: Not Started
3. Validate behaviors under node failover and partition scenarios.
  - Dependencies: Task 1
  - Notes: Test cases for graceful degradation and recovery.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Clients recover sessions without message loss within defined SLAs.
- Failover tests show continued operation with acceptable degradation.
- No shared subscription misuse for per-user topics.

## Potential Risks and Mitigations
1. Session loss leading to missed messages.
  Mitigation: Proper session persistence and retained messages.
2. Thundering herds on reconnect.
  Mitigation: Backoff with jitter and connection staggering.

## Alternative Approaches
1. Use message queuing fallback during outages.
2. Employ sticky routing or session affinity where appropriate.