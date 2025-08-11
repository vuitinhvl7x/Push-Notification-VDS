# Contracts and Schemas (Source of Truth)

- Origin: Backend – Voucher Handler, EMQX Connectivity, and Strapi Integration Plan v2
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v2.md:1
- Task Number: 1
- Status: Not Started

Objective
- Formalize all request/response schemas, webhook payloads, voucher metadata, Redis keys, and MQTT conventions.

API Contracts
- POST /api/devices, POST /api/auth, POST /api/vouchers/distribute. Include field-level validation rules, required/optional annotations, and error envelopes.

Webhook Schemas
- client.connected/disconnected payloads with required identifiers and security headers. Define signature schema and validation steps.

Voucher Schema
- Fields: voucher_id, title, description, data payload, created_at, expiry (optional), priority (optional). Metadata carries message_id and request_id.

Redis and MQTT Conventions
- presence:{user_id} structure and TTL; users/{user_id}/vouchers topic; retained message policy documented.

Versioning
- Schema version field inside payloads; API versioning via path and header.

Acceptance Criteria
- Schemas reviewed and approved; validation implemented consistently across services; mock events pass validation.

Dependencies
- None

Files
- plans/workflow.md