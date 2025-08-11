# Backend – Voucher Handler, EMQX Connectivity, and Strapi Integration Plan v2

## Objective
Provide a highly detailed, role-specific plan for backend services to connect to the existing EMQX cluster, expose required APIs and webhooks, orchestrate hybrid voucher delivery, and integrate with Strapi and Push Gateway.

## Implementation Plan
1. **Contracts and Schemas (Source of Truth)**
  - Dependencies: None
  - Notes: Define request/response for POST /api/devices, POST /api/auth, POST /api/vouchers/distribute; webhook payloads for client.connected/disconnected; voucher payload schema; Redis key naming; MQTT topic conventions and message metadata (voucher_id, message_id, created_at).
  - Files: plans/workflow.md
  - Status: Not Started

2. **JWT Issuance for EMQX (AuthN + ACL Alignment)**
  - Dependencies: Task 1
  - Notes: Issue short-lived JWTs with claims: sub=user_id, iat/exp, jti, audience=emqx, and optional ACL claims if supported. Document EMQX JWT validation settings (issuer, audience, signature algo, clock skew). Plan key rotation.
  - Files: plans/workflow.md
  - Status: Not Started

3. **EMQX Webhook Endpoints and Presence Logic**
  - Dependencies: Task 1-2
  - Notes: Expose authenticated endpoints for client.connected and client.disconnected. Verify signatures or shared secret from EMQX. Update Redis keys presence:{user_id} with {status, timestamp, session_id, broker_node}; apply TTL and last-seen. Handle retries idempotently.
  - Files: plans/workflow.md
  - Status: Not Started

4. **Devices Registration Endpoint (PostgreSQL)**
  - Dependencies: Task 1
  - Notes: Idempotent upsert for (user_id, device_token, platform, updated_at). Enforce unique(user_id, device_token) and cleanup of stale tokens. Emit audit logs.
  - Files: plans/workflow.md
  - Status: Not Started

5. **Voucher Distribution Orchestrator**
  - Dependencies: Tasks 1-4
  - Notes: POST /api/vouchers/distribute accepts (voucher_details, user_ids, request_id). For each user: read presence; online -> publish MQTT QoS=1; offline -> publish MQTT QoS=1 with retain=true and trigger Push Gateway. Include idempotency (request_id + voucher_id), per-user error isolation, bounded concurrency, and partial failure reporting.
  - Files: plans/workflow.md
  - Status: Not Started

6. **EMQX Publish Integration**
  - Dependencies: Task 5
  - Notes: Choose publish mechanism: (A) Native MQTT publisher client within service, or (B) EMQX HTTP Publish API if enabled. Ensure TLS, authentication, and retries with exponential backoff. Tag messages with voucher_id/message_id and retain flag as required.
  - Files: plans/workflow.md
  - Status: Not Started

7. **Retained Message Lifecycle Policy**
  - Dependencies: Task 5-6
  - Notes: Define retention-clearing strategy: (Option 1) Client ACK via HTTP/MQTT triggers delete/overwrite of retained message; (Option 2) Time-bounded TTL with periodic overwrite; (Option 3) Keep latest-only per user. Document trade-offs and operational steps.
  - Files: plans/workflow.md
  - Status: Not Started

8. **Push Gateway Integration**
  - Dependencies: Task 4-5
  - Notes: Fetch device_token(s) by user_id from PostgreSQL. Call external Push API with retries, circuit breaker, and rate-limit awareness. Support platform-specific payloads. Record outcomes and expose metrics.
  - Files: plans/workflow.md
  - Status: Not Started

9. **Observability, Metrics, and Auditing**
  - Dependencies: Tasks 3-8
  - Notes: Define logs, traces, and metrics for webhook processing, presence updates, publish success/failure, retained deliveries, push sends/failures, and per-campaign outcomes. Provide dashboards and alerts.
  - Files: plans/workflow.md
  - Status: Not Started

10. **Security and Secrets**
  - Dependencies: Tasks 2-8
  - Notes: Manage JWT signing keys, EMQX webhook secrets, and Push API credentials. Enforce TLS for all connections, restrict topic naming to users/{user_id}/vouchers, and minimize PII in vouchers. Conduct config validation.
  - Files: plans/workflow.md
  - Status: Not Started

11. **Performance and Backpressure Controls**
  - Dependencies: Tasks 5-8
  - Notes: Define batch size, per-node concurrency, queueing for push, and fallback modes (e.g., pause push on 429). Include circuit breakers and bulkheads around EMQX and Push.
  - Files: plans/workflow.md
  - Status: Not Started

12. **Integration Testing and Load Validation**
  - Dependencies: Tasks 1-11
  - Notes: End-to-end tests for online/offline paths, webhook retries, JWT expiry handling, retained delivery after reconnect, and load tests for campaign fan-out sizes. Include chaos tests for broker node failover.
  - Files: plans/workflow.md
  - Status: Not Started

13. **Strapi Plugin/Controller Integration**
  - Dependencies: Tasks 1, 5
  - Notes: Admin-triggered action to invoke distribution API with validation, authz, and audit logging. Support large user lists via chunking and asynchronous job tracking.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Back-end issues JWTs accepted by EMQX, and ACLs restrict clients to their own topics.
- Webhooks reliably update Redis presence and withstand retries without duplicate side effects.
- Distribution endpoint delivers vouchers to online users in real time and to offline users via retained MQTT plus push, with metrics confirming both paths.
- Strapi trigger executes campaigns with observable outcomes and error reporting.

## Potential Risks and Mitigations
1. **Retained staleness/duplication**
  Mitigation: Adopt client ACK flow with overwrite/delete of retained state or enforce latest-only policy.
2. **Push rate limiting under fan-out**
  Mitigation: Throttle, queue, and retry with circuit breaker; monitor quotas.
3. **JWT/ACL misconfiguration**
  Mitigation: Automated config validation tests and staged rollouts with canary users.

## Alternative Approaches
1. Store vouchers server-side and deliver only when connected (no retain); reduces broker state but adds storage complexity.
2. Skip push for offline users; simpler but reduces engagement and timeliness.
