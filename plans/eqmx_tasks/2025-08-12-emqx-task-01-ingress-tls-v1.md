# EMQX Ingress Endpoints and TLS

## Objective
Define and document EMQX ingress endpoints and TLS, including public WSS endpoint for clients and internal TLS endpoint for backend publish/webhooks. Include listener ports, SNI/Host configuration, certificates, ciphers, and node health/readiness checks. Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:7 Notes ref: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:9

## Implementation Plan
1. Establish public WSS listener and internal TLS listener definitions, including ports, SNI/hosts, and certificate chains.
  - Dependencies: None (per source). Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:8
  - Notes: Map domains to SNI and select cipher suites compatible with target clients.
  - Files: plans/workflow.md
  - Status: Not Started
2. Document certificate management and rotation process for both public and internal endpoints.
  - Dependencies: Task 1
  - Notes: Define issuance, storage, rotation cadence, and validation steps.
  - Files: plans/workflow.md
  - Status: Not Started
3. Specify health and readiness probes per node.
  - Dependencies: Task 1
  - Notes: Define probe URLs/ports, success criteria, and intervals; align with orchestrator.
  - Files: plans/workflow.md
  - Status: Not Started
4. Validate cipher compatibility and minimum TLS versions for all client platforms.
  - Dependencies: Task 1
  - Notes: Include fallback strategy for legacy clients if required.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Public WSS and internal TLS endpoints are reachable with valid certificates and enforced minimum TLS version.
- Health/readiness probes correctly reflect node status and integrate with orchestration.
- SNI/Host routing works as expected across all nodes.

## Potential Risks and Mitigations
1. Misconfigured SNI or certificates leading to connection failures.
  Mitigation: Pre-deployment validation and canary testing; automated cert expiry alerts.
2. Weak cipher suites or TLS versions allowed.
  Mitigation: Enforce strong cipher list and minimum TLS 1.2+; regular security reviews.

## Alternative Approaches
1. Single unified listener with routing rules instead of separate public/internal listeners.
2. mTLS for internal-only traffic to further strengthen backend-to-broker security.