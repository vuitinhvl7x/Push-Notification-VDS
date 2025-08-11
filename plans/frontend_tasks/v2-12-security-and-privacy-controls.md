# V2 Task 12 - Security and Privacy Controls

## Objective
Enforce in-memory JWT, log scrubbing, validated deep links, per-user topic scope, and feature flags to disable MQTT if needed.

## Implementation Plan
1. Ensure JWT never persisted; clear on logout and memory pressure paths.
  - Dependencies: Task 5-8
  - Notes: Validate token properties.
  - Files: plans/workflow.md
  - Status: Not Started
2. Sanitize logs and validate deep-link inputs thoroughly.
  - Dependencies: Task 9
  - Notes: Abuse prevention.
  - Files: plans/workflow.md
  - Status: Not Started
3. Implement feature flag to disable MQTT path while keeping push-only fallback.
  - Dependencies: Task 6-9
  - Notes: Operational safety switch.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Tokens never written to disk; validation tests pass.
- Logs contain no sensitive values; deep links safe.
- Feature flag toggling works without regressions.

## Potential Risks and Mitigations
1. Missed log redaction cases
  Mitigation: Centralized logger with redaction rules.
2. Feature flag misconfiguration
  Mitigation: Safe defaults and rollback instructions.

## Alternative Approaches
1. Use platform-level secure memory features where available.
2. Hard-disable MQTT using build-time flag for emergency builds.

Source: plans/2025-08-12-frontend-miniapp-emqx-and-push-integration-v2.md:1