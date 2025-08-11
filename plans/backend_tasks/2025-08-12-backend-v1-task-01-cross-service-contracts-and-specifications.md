# Cross-Service Contracts and Specifications

- Origin: Backend – Voucher Handler, EMQX, and Strapi Integration Plan (v1)
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v1.md:1
- Task Number: 1
- Status: Not Started

Objective
- Establish a single source of truth for all interfaces, payloads, conventions, and error models across backend, EMQX, Redis, PostgreSQL, Strapi, and Push Gateway.

Scope
- API contracts: POST /api/devices, POST /api/auth, POST /api/vouchers/distribute.
- EMQX webhooks: client.connected, client.disconnected.
- Redis keys: presence tracking and optional last-seen.
- MQTT topics and message metadata.
- Error taxonomy and idempotency semantics.

Interfaces and Contracts
- POST /api/devices: Registers or updates (user_id, device_token, platform, updated_at). Idempotent on (user_id, device_token). Validation for platform enum and token format. Response returns upsert result and audit id.
- POST /api/auth: Exchanges a backend identity for a short-lived EMQX JWT bound to user_id. Claims include sub, iat, exp, jti, aud. Response contains token, expiry, and allowed topics.
- POST /api/vouchers/distribute: Accepts voucher_details, user_ids, request_id. Validates voucher payload schema; supports partial success reporting with per-user outcomes and correlation ids.

Webhook Contracts
- client.connected: Includes user_id, session_id, client_id, broker_node, timestamp, optional ip/ua; authenticated by EMQX secret or signature header. On receipt, set presence state online with TTL and last-seen.
- client.disconnected: Same identifiers plus reason code; set presence offline with last-seen timestamp.

Redis Conventions
- Key: presence:{user_id}. Value: status (online/offline), timestamp, session_id, broker_node, last_seen. TTL configurable to auto-expire stale presence.

MQTT Topics and Message Metadata
- Topic: users/{user_id}/vouchers. QoS=1 for at-least-once delivery. Offline path uses retain=true. Message metadata: voucher_id, message_id, created_at, source, request_id.

Error Model and Idempotency
- Standard error envelope: code, message, details, correlation_id. Distinguish validation_error, unauthorized, forbidden, conflict, rate_limited, transient_error.
- Idempotency keys: request_id + voucher_id for distribution; jti for JWT issuance flows.

Versioning and Compatibility
- Prefix APIs with /api/v1. Add x-version headers for clients. Backward-compatible schema evolution documented with deprecation timelines.

Security and Compliance
- TLS everywhere, minimal PII in vouchers, JWT audience and issuer pinned, EMQX webhook HMAC validation, audit fields for admin-initiated operations.

Observability
- Correlation via request_id/message_id across HTTP, webhook, MQTT, and push. Metrics for presence updates, publish outcomes, retained deliveries, and push sends.

Acceptance Criteria
- Contracts documented and reviewed with stakeholders. Mock payloads validated against schema definitions. Test stubs in place for all interfaces.

Dependencies
- None

Files
- plans/workflow.md