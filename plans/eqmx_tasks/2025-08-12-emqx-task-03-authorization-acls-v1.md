# Authorization and ACLs

## Objective
Enforce per-user topic access so clients can subscribe only to users/{user_id}/vouchers and limit publish rights as needed; align ACLs with JWT claims or backend-assigned roles; include negative tests for cross-user access. Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:19 Notes ref: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:21

## Implementation Plan
1. Define ACL evaluation order and rules mapping JWT claim user_id to topic patterns.
  - Dependencies: Task 2. Source: plans/2025-08-12-emqx-connectivity-system-plan-v1.md:20
  - Notes: Deny-by-default policy; explicit allow for own per-user topics.
  - Files: plans/workflow.md
  - Status: Not Started
2. Configure publish/subscribe permissions and any role-based overrides for backend/admin roles.
  - Dependencies: Task 2
  - Notes: Avoid wildcard topic permissions for clients.
  - Files: plans/workflow.md
  - Status: Not Started
3. Create negative test cases for cross-user access attempts and wildcard misuse.
  - Dependencies: Task 2
  - Notes: Automate checks in CI where applicable.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Clients are unable to subscribe/publish to topics outside their own users/{user_id}/vouchers scope.
- Backend/admin roles retain only the minimum required privileges.
- All negative test cases reliably fail unauthorized actions.

## Potential Risks and Mitigations
1. Overly permissive wildcard rules.
  Mitigation: Remove wildcards and enforce explicit per-user patterns.
2. Drift between JWT claims and ACL expectations.
  Mitigation: Contract tests and schema validation for claim content.

## Alternative Approaches
1. Policy-as-code with external PDP and dynamic decisions.
2. Static per-user ACL generation materialized via config, if scale permits.