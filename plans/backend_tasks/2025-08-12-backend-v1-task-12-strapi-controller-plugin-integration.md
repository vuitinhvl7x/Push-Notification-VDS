# Strapi Controller/Plugin Integration

- Origin: Backend – Voucher Handler, EMQX, and Strapi Integration Plan (v1)
- Source Reference: plans/2025-08-12-backend-voucher-handler-emqx-and-strapi-integration-v1.md:1
- Task Number: 12
- Status: Not Started

Objective
- Enable Strapi admin to trigger voucher distributions with proper validation, authorization, and auditability.

Integration Design
- Strapi action invokes POST /api/vouchers/distribute with validated payloads. Large user lists chunked; async job tracking and progress reporting exposed in Strapi UI.

Security
- Strapi uses a scoped service account or signed request with limited permissions. Audit every invocation with admin identity and payload digest.

Validation
- Enforce voucher schema, user list constraints, duplicate suppression, and dry-run mode for previews.

Observability
- Surface per-campaign metrics and logs back to Strapi; provide links to dashboards.

Acceptance Criteria
- Admins can safely run campaigns; errors are reported clearly; audit records are complete.

Dependencies
- Tasks 1, 5

Files
- plans/workflow.md