# V1 Task 10 - Security and Privacy Controls

## Objective
Apply least-privilege and privacy controls across JWT handling, TLS, topic scoping, logging, and deep-link protection.

## Implementation Plan
1. Enforce in-memory JWT storage, secure transport, and token clearing on logout.
  - Dependencies: Task 3, Task 4
  - Notes: Validate token audience/scope.
  - Files: plans/workflow.md
  - Status: Not Started
2. Implement TLS pinning strategy (optional) and sanitize client logs.
  - Dependencies: Task 1, Task 2
  - Notes: Plan for certificate rotation.
  - Files: plans/workflow.md
  - Status: Not Started
3. Validate topic scoping assumptions and deep-link input sanitation.
  - Dependencies: Task 4, Task 8
  - Notes: Add abuse protections.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- No JWT persisted at rest; tokens cleared reliably.
- TLS handshake/pinning metrics within acceptable failure thresholds.
- Logs contain no sensitive data; deep links safely parsed.

## Potential Risks and Mitigations
1. Pinning breakage during cert rotation
  Mitigation: Overlapping pins and staged rollout.
2. Log leakage
  Mitigation: Strict structured logging and redaction.

## Alternative Approaches
1. Rely on platform trust store without pinning to reduce break risk.
2. Harden via feature flags to disable MQTT quickly if anomalies detected.

Source: plans/2025-08-12-frontend-miniapp-emqx-and-push-integration-v1.md:1