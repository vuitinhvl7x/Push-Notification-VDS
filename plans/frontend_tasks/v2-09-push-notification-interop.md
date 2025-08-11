# V2 Task 09 - Push Notification Interop

## Objective
Ensure push notifications wake the app, deep-link to voucher UI, and remain idempotent with retained MQTT delivery.

## Implementation Plan
1. Implement deep-link routing with strict validation and safe parameter parsing.
  - Dependencies: Task 4, Task 7
  - Notes: Avoid duplicate renders via shared dedup cache.
  - Files: plans/workflow.md
  - Status: Not Started
2. Attribute events to push-open vs MQTT-real-time for analytics.
  - Dependencies: Task 11
  - Notes: Include timing deltas.
  - Files: plans/workflow.md
  - Status: Not Started
3. Handle background/foreground delivery nuances per platform.
  - Dependencies: Task 1
  - Notes: Test across OS versions.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Deep links reliably open voucher UI.
- No duplicate renders when both paths deliver.
- Attribution metrics captured accurately.

## Potential Risks and Mitigations
1. Platform inconsistencies in notification handling
  Mitigation: Platform-specific adapters and tests.
2. Security concerns from deep links
  Mitigation: Allowlist and input sanitation.

## Alternative Approaches
1. Route push to an inbox list and fetch details lazily.
2. Suppress push content when MQTT session is active to reduce duplication.

Source: plans/2025-08-12-frontend-miniapp-emqx-and-push-integration-v2.md:1