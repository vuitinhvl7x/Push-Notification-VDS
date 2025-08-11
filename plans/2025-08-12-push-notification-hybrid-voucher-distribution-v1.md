# Project Task Manager Plan: Push Notification Hybrid Voucher Distribution

## Objective
Transform the agreed hybrid push-notification and voucher distribution workflow into an actionable, implementation-ready task plan that coordinates Strapi CMS, Backend (Voucher Handler Service), EMQX, Redis, PostgreSQL, and Push Gateway, ensuring reliable delivery for both online and offline users.

## Implementation Plan
1. **Define Cross-Service Contracts and Interfaces**
  - Dependencies: None
  - Notes: Derive all APIs, webhooks, topics, and state keys from the approved workflow; no implementation, only interface definitions and acceptance criteria.
  - Files: plans/workflow.md
  - Status: Not Started

2. **Data Models and Topic Conventions**
  - Dependencies: Task 1
  - Notes: Specify Devices table (user_id, device_token, platform, updated_at), voucher payload schema (IDs, metadata), MQTT topic naming (users/{user_id}/vouchers), Redis presence keys presence:{user_id} with TTL, and idempotency keys for deduplication.
  - Files: plans/workflow.md
  - Status: Not Started

3. **EMQX Authentication, ACL, and Webhooks Configuration**
  - Dependencies: Task 1, Task 2
  - Notes: Configure JWT authentication for client connections, enforce per-user ACL on topic users/{user_id}/vouchers, and set webhooks for client.connected and client.disconnected events toward Voucher Handler service. Ensure QoS=1 is allowed and retained messages are enabled on the topic.
  - Files: plans/workflow.md
  - Status: Not Started

4. **Voucher Handler Service: Distribution Endpoint and Flow**
  - Dependencies: Task 1, Task 2, Task 3
  - Notes: Define POST /api/vouchers/distribute contract, iterate user_ids, read Redis presence, publish MQTT with QoS=1; for offline users, publish with retain=true and trigger Push Gateway. Include idempotency, logging, and per-user error isolation.
  - Files: plans/workflow.md
  - Status: Not Started

5. **Push Gateway Integration**
  - Dependencies: Task 1, Task 2
  - Notes: Define interface to fetch device_token(s) by user_id from PostgreSQL and call the external Push API; specify retry, backoff, and rate-limit handling strategies.
  - Files: plans/workflow.md
  - Status: Not Started

6. **Strapi Controller/Plugin for Campaign Trigger**
  - Dependencies: Task 1, Task 4
  - Notes: Define admin flow to select voucher/campaign and user list, then invoke Backend endpoint; include access control, payload validation, and audit logging.
  - Files: plans/workflow.md
  - Status: Not Started

7. **Client App Integration Points**
  - Dependencies: Task 1, Task 3
  - Notes: Define device registration call, short-lived JWT retrieval, MQTT connect procedure, voucher message handling, and UX for receiving retained messages after reconnect; align push notification deep-link/open behavior.
  - Files: plans/workflow.md
  - Status: Not Started

8. **Observability, Auditing, and Metrics**
  - Dependencies: Task 4, Task 5, Task 6
  - Notes: Define structured logs, trace spans for distribution fan-out, metrics (publish success, retained deliveries, push sends, failures), and audit events for compliance.
  - Files: plans/workflow.md
  - Status: Not Started

9. **Security and Compliance Controls**
  - Dependencies: Task 1, Task 2, Task 3
  - Notes: JWT claim validation, topic scoping, PII minimization in payloads, encryption at rest/transit, and administrative access controls.
  - Files: plans/workflow.md
  - Status: Not Started

10. **Performance, Scaling, and Backpressure Strategy**
  - Dependencies: Task 4, Task 5
  - Notes: Define batch sizing, concurrency limits, EMQX publish throughput expectations, backpressure handling, and fallbacks if Redis/EMQX/Push API degrades.
  - Files: plans/workflow.md
  - Status: Not Started

11. **Testing Strategy and Non-Functional Validation**
  - Dependencies: Task 1-10
  - Notes: Define unit, integration (EMQX mocked/real), end-to-end scenarios for online/offline users, chaos tests for broker disconnects, and load tests with representative batch sizes.
  - Files: plans/workflow.md
  - Status: Not Started

12. **Rollout, Monitoring, and Verification Checklist**
  - Dependencies: Task 1-11
  - Notes: Staged rollout plan, canary distributions, alert thresholds, rollback criteria, and post-deployment verification steps.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Strapi can trigger a distribution that reaches online users in real time via MQTT with QoS=1, verified by delivery metrics and client receipt telemetry.
- Offline users receive a push notification and, upon reopening, automatically receive the retained voucher message from EMQX without client polling.
- Redis presence reflects accurate online/offline transitions; distribution logic respects presence and applies the hybrid branching reliably.
- Endpoint contracts, webhook integrations, and topic ACLs pass security validation and functional integration tests.
- Observability dashboards display publish success rates, retained delivery counts, push sends, and error budgets within acceptable bounds.

## Potential Risks and Mitigations
1. **Stale retained messages or duplicate voucher deliveries**
  Mitigation: Use message/voucher IDs and idempotency keys; clear or overwrite retained messages after client acknowledgment where appropriate.
2. **Push API rate limiting or transient failures**
  Mitigation: Implement exponential backoff, jitter, and circuit breaking; queue and retry with deduplication.
3. **Presence "flapping" around connect/disconnect**
  Mitigation: Apply a short grace window or last-seen timestamps; reconcile with EMQX session state before deciding branch.
4. **EMQX ACL misconfiguration leading to overexposure**
  Mitigation: Enforce strict per-user topic ACLs validated by automated tests and configuration linting.
5. **Large fan-out impacting throughput**
  Mitigation: Batch processing with bounded concurrency, backpressure, and dynamic throttling.

## Alternative Approaches
1. Poll-on-open only (no retained MQTT): Client fetches vouchers from Backend when app opens; simpler broker config but worse UX and higher API load.
2. Full queue persistence in Backend: Store vouchers server-side and deliver via MQTT only upon connect; eliminates retained flags but adds storage/complexity.
3. Use a streaming backbone (e.g., Kafka) behind Voucher Handler: Durable fan-out with consumer groups; increases infra complexity but improves observability and reliability at scale.
