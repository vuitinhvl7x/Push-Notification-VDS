# V1 Task 08 - Push Notification Handling

## Objective
Handle push notifications to deep-link to the voucher screen and avoid duplicate UI updates when combined with retained MQTT delivery.

## Implementation Plan
1. Define deep link routes and safe parameter parsing for voucher navigation.
  - Dependencies: Task 2
  - Notes: Validate inputs and sanitize logs.
  - Files: plans/workflow.md
  - Status: Not Started
2. Implement idempotent handling to suppress duplicate renders if MQTT already delivered the voucher.
  - Dependencies: Task 5
  - Notes: Share dedup cache/voucher_id registry.
  - Files: plans/workflow.md
  - Status: Not Started
3. Capture analytics for push receipt and user interaction attribution.
  - Dependencies: Task 9
  - Notes: Minimize PII; include timing metrics.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Push opens the correct screen reliably across platforms.
- No double-render when push and retained both arrive.
- Analytics show attribution breakdown and low failure rates.

## Potential Risks and Mitigations
1. Deep link injection risks
  Mitigation: Strict validation and allowlist routing.
2. Platform-specific push delivery quirks
  Mitigation: Platform testing matrix and fallbacks.

## Alternative Approaches
1. Use notification content extensions to preview vouchers before open.
2. Always route to a neutral inbox screen and fetch detail lazily.

Source: plans/2025-08-12-frontend-miniapp-emqx-and-push-integration-v1.md:1