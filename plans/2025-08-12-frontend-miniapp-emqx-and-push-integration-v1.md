# Frontend (Mini App) – EMQX and Push Integration Plan

## Objective
Deliver vouchers to users reliably in real time by integrating the existing EMQX cluster with the Mini App via MQTT over WSS and push notifications, aligned with the approved hybrid workflow.

## Implementation Plan
1. **Environment and Endpoint Configuration**
  - Dependencies: None
  - Notes: Define WSS endpoint for EMQX, TLS settings (certificate pinning where applicable), keepalive interval, reconnect policy, and timeouts. Enumerate configuration per environment (Dev/Staging/Prod).
  - Files: plans/workflow.md
  - Status: Not Started

2. **Device Registration Flow**
  - Dependencies: Task 1
  - Notes: On app start, obtain a device token from the host environment and call the backend endpoint to register/upsert (user_id, device_token, platform). Ensure idempotency and error handling with retry and backoff.
  - Files: plans/workflow.md
  - Status: Not Started

3. **Short-Lived JWT Retrieval for MQTT**
  - Dependencies: Task 2
  - Notes: Call backend to obtain a short-lived JWT for MQTT authentication. Store only in memory, renew proactively before expiry, and clear on logout. Include device context for observability.
  - Files: plans/workflow.md
  - Status: Not Started

4. **MQTT Connect Procedure (WSS)**
  - Dependencies: Task 3
  - Notes: Connect to EMQX via WSS using username=user_id and password=JWT. Define clean session behavior, session expiry, keepalive, and heartbeat strategy. Configure reconnection with exponential backoff and jitter.
  - Files: plans/workflow.md
  - Status: Not Started

5. **Topic Subscription and Retained Handling**
  - Dependencies: Task 4
  - Notes: Subscribe to users/{user_id}/vouchers at QoS=1. On first subscription or reconnect, handle retained messages deterministically. Implement de-duplication via voucher/message IDs to avoid duplicates.
  - Files: plans/workflow.md
  - Status: Not Started

6. **Voucher Message Processing and UX**
  - Dependencies: Task 5
  - Notes: Parse voucher payload, persist minimal state locally for UX continuity, and render UI immediately. Define acknowledgment behavior to backend (HTTP or dedicated ACK topic) if required by retention-clearing policy.
  - Files: plans/workflow.md
  - Status: Not Started

7. **Reconnect and Offline-to-Online Scenarios**
  - Dependencies: Task 4, Task 5
  - Notes: Implement automatic reconnect with state restoration. Ensure retained messages are delivered on reconnect without additional polling. Provide user feedback for transient connectivity issues.
  - Files: plans/workflow.md
  - Status: Not Started

8. **Push Notification Handling**
  - Dependencies: Task 2
  - Notes: Handle incoming push notifications, route via deep link to the voucher screen, and avoid duplicate UI updates if a retained MQTT message has already been processed. Capture user interaction analytics.
  - Files: plans/workflow.md
  - Status: Not Started

9. **Telemetry, Logging, and Analytics**
  - Dependencies: Task 4, Task 5, Task 8
  - Notes: Emit client-side events for device registration result, MQTT connection lifecycle, voucher receipt (online/retained), push open, and UI render success/failure. Ensure PII minimization.
  - Files: plans/workflow.md
  - Status: Not Started

10. **Security and Privacy Controls**
  - Dependencies: Task 3, Task 4
  - Notes: In-memory JWT storage, TLS certificate pinning, strict topic scoping assumptions, sanitize logs, and protect deep links from injection.
  - Files: plans/workflow.md
  - Status: Not Started

11. **Testing Matrix and Scenarios**
  - Dependencies: Tasks 1-10
  - Notes: Define coverage for: first install, token refresh during active session, instant voucher delivery while online, retained voucher on reconnect, push-only path when offline, reconnection storms, and error cases.
  - Files: plans/workflow.md
  - Status: Not Started

12. **Release Readiness Checklist**
  - Dependencies: Tasks 1-11
  - Notes: Validate environment configs, feature flags, analytics dashboards, crash-free sessions baseline, and rollback plan.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Mini App establishes a secure MQTT WSS connection using short-lived JWT and subscribes to the per-user topic at QoS=1.
- Online users receive voucher messages in real time with correct UX, and offline users receive retained messages immediately after reconnecting without manual polling.
- Push notifications route correctly, without causing duplicate voucher displays when combined with retained MQTT delivery.
- Telemetry confirms successful receipt paths and low error rates across the connection lifecycle.

## Potential Risks and Mitigations
1. **Duplicate voucher display from retained + push**
  Mitigation: De-duplicate via stable voucher/message IDs and suppress duplicate UI updates.
2. **JWT expiry mid-session**
  Mitigation: Proactive renewal before expiry and seamless reconnect with the new token.
3. **TLS handshake or certificate pinning failures**
  Mitigation: Environment-specific certificate bundles and fallback strategies during rotations.

## Alternative Approaches
1. Poll the backend for vouchers on app open only; simpler but worse UX and higher latency.
2. Disable retained and rely solely on push to wake the app, then fetch from API; reduces broker state but adds API dependency and complexity.
