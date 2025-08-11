# EMQX Publish Integration and ACL Alignment

- Origin: Backend – Voucher Handler, EMQX, and Strapi Integration Plan (v1)
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v1.md:1
- Task Number: 6
- Status: Not Started

Objective
- Publish voucher messages to EMQX securely with correct topic scoping and delivery semantics.

Publish Mechanism
- Preferred: Native MQTT client within service for low-latency and connection reuse. Alternative: EMQX HTTP Publish API if enabled and meets latency/throughput needs.

Topic and ACL Strategy
- Topic users/{user_id}/vouchers. Enforce at publisher side and via EMQX ACLs bound to JWT claims. Prohibit wildcard or cross-user topics.

QoS and Retain
- QoS=1 for at-least-once delivery. Retain flag set only for offline path. Validate retained message visibility and overwrite behavior.

Connection Management
- Maintain connection pool to EMQX with TLS and heartbeat; auto-reconnect with backoff. Separate publisher identity from end-user identities where necessary.

Error Handling
- Retry transient failures with backoff and jitter. Detect non-retriable errors (ACL violations) and surface immediately.

Observability
- Metrics: publishes_inflight, publish_latency, publish_failures_by_reason, retained_overwrites. Traces annotate voucher_id and message_id.

Acceptance Criteria
- Successful publishes under expected load; ACL violations blocked; retained behavior verified end-to-end.

Dependencies
- Tasks 2, 5

Files
- plans/workflow.md