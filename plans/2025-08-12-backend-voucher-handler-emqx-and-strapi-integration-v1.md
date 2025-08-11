# Backend – Voucher Handler, EMQX, and Strapi Integration Plan

## Objective
Implement the backend services and integrations required to connect the existing EMQX cluster and Strapi CMS to reliably deliver vouchers to users following the hybrid approach.

## Implementation Plan
1. **Cross-Service Contracts and Specifications**
  - Dependencies: None
  - Notes: Define API contracts (POST /api/devices, POST /api/auth, POST /api/vouchers/distribute), EMQX webhook contracts (client.connected, client.disconnected), Redis key conventions, MQTT topics, and error models.
  - Files: plans/workflow.md
  - Status: Not Started

2. **JWT Issuance for EMQX Authentication**
  - Dependencies: Task 1
  - Notes: Create a short-lived token service to issue JWTs bound to user_id, with claims suitable for EMQX ACL enforcement. Include expiry, jti for idempotency, and audience/scope restrictions.
  - Files: plans/workflow.md
  - Status: Not Started

3. **EMQX Integration Endpoints (Webhooks)**
  - Dependencies: Task 1, Task 2
  - Notes: Expose endpoints to receive client.connected and client.disconnected events and update Redis presence keys with timestamps and optional TTL. Ensure retries and idempotent processing.
  - Files: plans/workflow.md
  - Status: Not Started

4. **Devices Registration Endpoint**
  - Dependencies: Task 1
  - Notes: Implement idempotent upsert of (user_id, device_token, platform) into PostgreSQL. Enforce uniqueness and maintain updated_at for recency.
  - Files: plans/workflow.md
  - Status: Not Started

5. **Voucher Distribution Endpoint and Orchestration**
  - Dependencies: Tasks 1-4
  - Notes: Accept (voucher_details, user_ids). For each user_id, read Redis presence and branch: online -> MQTT publish QoS=1; offline -> MQTT publish QoS=1 with retain=true and trigger Push Gateway. Include idempotency, error isolation per user, and bounded concurrency.
  - Files: plans/workflow.md
  - Status: Not Started

6. **EMQX Publish Integration and ACL Alignment**
  - Dependencies: Task 2, Task 5
  - Notes: Configure publishing credentials, enforce per-user topic naming (users/{user_id}/vouchers), and ensure retained messages are enabled and observable. Validate ACLs align with JWT claims.
  - Files: plans/workflow.md
  - Status: Not Started

7. **Push Gateway Integration**
  - Dependencies: Task 4, Task 5
  - Notes: Retrieve device_token(s) from PostgreSQL by user_id and call the external Push API. Implement retries with exponential backoff, jitter, and rate-limit handling.
  - Files: plans/workflow.md
  - Status: Not Started

8. **Observability and Auditing**
  - Dependencies: Tasks 3-7
  - Notes: Structured logs, trace spans for fan-out, metrics for publish success, retained deliveries, push sends/failures, presence transitions, and audit logs for administrative operations.
  - Files: plans/workflow.md
  - Status: Not Started

9. **Security, Secrets, and Compliance**
  - Dependencies: Tasks 2-7
  - Notes: Secrets management for JWT keys and Push API credentials, PII minimization in payloads, encryption in transit, access controls for Strapi-triggered operations.
  - Files: plans/workflow.md
  - Status: Not Started

10. **Performance, Scaling, and Backpressure**
  - Dependencies: Tasks 5-7
  - Notes: Define batch sizes, concurrency limits, queueing for push, and backpressure strategies in case of Redis/EMQX/Push degradation. Include circuit breakers and bulkhead isolation.
  - Files: plans/workflow.md
  - Status: Not Started

11. **Integration Testing and Non-Functional Validation**
  - Dependencies: Tasks 1-10
  - Notes: End-to-end scenarios for online/offline users, chaos tests simulating EMQX disconnects, retry behavior, and load tests for campaign fan-out.
  - Files: plans/workflow.md
  - Status: Not Started

12. **Strapi Controller/Plugin Integration**
  - Dependencies: Tasks 1, 5
  - Notes: Define and integrate an admin-triggered action to call the distribution endpoint with proper validation, authorization, and audit logging.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- EMQX webhooks update Redis presence accurately and idempotently.
- Distribution endpoint delivers vouchers to online users in real time and to offline users via retained MQTT and push, with observable metrics.
- JWT auth works end-to-end: client connects to EMQX using backend-issued tokens; ACL permits only per-user topics.
- Strapi trigger initiates distributions with validation and auditable trace.

## Potential Risks and Mitigations
1. **Retained voucher staleness or duplication**
  Mitigation: Use stable voucher/message IDs with idempotent processing and a policy to clear or overwrite retained messages after acknowledgment.
2. **Push API rate limits during large fan-outs**
  Mitigation: Throttle with concurrency controls, queueing, and retry policies; implement alerting when nearing quotas.
3. **JWT/ACL misconfiguration**
  Mitigation: Automated configuration validation tests and staged rollout with canaries.

## Alternative Approaches
1. Store vouchers server-side and deliver on connect without retained messages; reduces broker state but increases backend complexity.
2. Always publish retained and skip push; simpler, but slower wake-up and worse engagement for offline users.
