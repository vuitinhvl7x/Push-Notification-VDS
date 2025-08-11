# Retained Message Lifecycle Policy

- Origin: Backend – Voucher Handler, EMQX Connectivity, and Strapi Integration Plan v2
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v2.md:1
- Task Number: 7
- Status: Not Started

Objective
- Define and implement policies for creation, update, and deletion of retained MQTT voucher messages.

Options
- Client ACK flow: client confirms receipt via HTTP/MQTT; backend deletes/overwrites retained message.
- Time-bounded TTL: periodic overwrite or expiry policy documented; consider broker support for retained TTL.
- Latest-only per user: always keep the most recent retained voucher, overwriting previous.

Trade-offs
- ACK offers strongest correctness but more complexity; TTL simpler but risks stale content; latest-only reduces broker state but may drop older vouchers.

Operational Steps
- Define how clients ACK; how backend reconciles; monitoring for retained backlog; admin tooling to purge.

Acceptance Criteria
- Policy documented and implemented with observability; stale/duplicate risks mitigated to acceptable level.

Dependencies
- Tasks 5-6

Files
- plans/workflow.md