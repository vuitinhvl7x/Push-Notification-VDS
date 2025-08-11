# Authentication Strategy (JWT)

## Objective
Define JWT-based client authentication for EMQX using backend-issued short-lived tokens, including issuer, audience, allowed algorithms, clock skew tolerance, and claim mapping (sub=user_id); specify token TTL and renewal expectations. Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:13 Notes ref: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:15

## Implementation Plan
1. Specify JWT validation parameters in EMQX: issuer, audience, algorithm allowlist, and time skew.
  - Dependencies: Task 1. Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:14
  - Notes: Include key rotation and JWKS/source management if applicable.
  - Files: plans/workflow.md
  - Status: Not Started
2. Define claim mapping rules aligning sub to user_id and any role claims.
  - Dependencies: Task 1
  - Notes: Ensure mapping is compatible with downstream ACL evaluation.
  - Files: plans/workflow.md
  - Status: Not Started
3. Establish token TTL, renewal strategy, and client-side refresh flow.
  - Dependencies: Task 1
  - Notes: Document error handling for expired/invalid tokens.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- EMQX accepts tokens only from the configured issuer/audience and allowed algorithms.
- Clients can obtain, use, and refresh short-lived tokens without disrupting sessions.
- Claim mapping provides user_id for authorization consistently.

## Potential Risks and Mitigations
1. Token replay or long-lived tokens weakening security.
  Mitigation: Short TTLs, audience scoping, and nonce/jti checks where supported.
2. Key rotation breaking validation.
  Mitigation: Overlapping key validity and automated JWKS refresh with backoff.

## Alternative Approaches
1. mTLS with client certs for authentication.
2. OAuth 2.0 device or PKCE flows to obtain JWTs, depending on client capabilities.