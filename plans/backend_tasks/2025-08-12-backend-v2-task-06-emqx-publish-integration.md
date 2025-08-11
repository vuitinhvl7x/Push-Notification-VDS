# EMQX Publish Integration

- Origin: Backend – Voucher Handler, EMQX Connectivity, and Strapi Integration Plan v2
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v2.md:1
- Task Number: 6
- Status: Not Started

Objective
- Provide reliable, secure message publishing to EMQX.

Mechanisms
- Option A: Native MQTT client (preferred). Option B: EMQX HTTP Publish API if enabled. Ensure TLS, authentication, retries.

Topics and QoS
- users/{user_id}/vouchers, QoS=1, retain used for offline path only. Validate retained overwrite.

Connection and Error Handling
- Connection pooling, auto-reconnect, backoff. Distinguish retriable vs non-retriable errors (e.g., ACL).

Observability
- Publish latency and failure metrics, retained overwrite counters, traces with voucher_id/message_id.

Acceptance Criteria
- Consistent delivery under load; correct ACL enforcement; retained behavior validated.

Dependencies
- Task 5

Files
- plans/workflow.md