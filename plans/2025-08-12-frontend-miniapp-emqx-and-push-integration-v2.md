# Frontend (Mini App) – EMQX Connectivity and Push Integration Plan v2

## Objective
Provide a highly detailed, role-specific plan for the Mini App to connect to the existing EMQX cluster over WSS with JWT auth, subscribe and process voucher messages at QoS=1 (including retained delivery), and interoperate with push notifications without duplication.

## Implementation Plan
1. **Environment and Endpoint Configuration (WSS)**
  - Dependencies: None
  - Notes: Define per-environment variables for EMQX WSS endpoint (e.g., wss://mqtt.<env>.domain:8084/mqtt), SNI/Host, idle timeouts, connect timeout, WS subprotocol if required, and proxy behavior in the Mini App runtime. Document fallback endpoints and DNS strategies for regional failover.
  - Files: plans/workflow.md
  - Status: Not Started

2. **TLS and Certificate Strategy**
  - Dependencies: Task 1
  - Notes: Trust chain management, optional certificate pinning (SPKI), ALPN configuration if needed, and plan for certificate rotation with overlapping validity windows. Define failure telemetry for handshake issues.
  - Files: plans/workflow.md
  - Status: Not Started

3. **MQTT Client Library Selection and Settings**
  - Dependencies: Task 1
  - Notes: Select a MQTT-over-WebSocket client compatible with the Mini App platform. Configure MQTT 3.1.1 or 5.0 as supported; set clean_start (or cleanSession), session expiry interval, keepalive, inflight window, and message queue limits. Define reconnect backoff with jitter and a max cap.
  - Files: plans/workflow.md
  - Status: Not Started

4. **Device Registration Flow**
  - Dependencies: Task 3
  - Notes: On app start, obtain device_token from host environment. Call Backend POST /api/devices with (user_id, device_token, platform) for idempotent upsert and handle retries/backoff.
  - Files: plans/workflow.md
  - Status: Not Started

5. **Short-Lived JWT Retrieval and Lifecycle**
  - Dependencies: Task 4
  - Notes: Call Backend POST /api/auth to obtain a short-lived JWT for MQTT connect. Store only in memory; schedule proactive refresh at 70–80% of TTL; handle 401/invalid token by re-auth flow; clear token on logout.
  - Files: plans/workflow.md
  - Status: Not Started

6. **MQTT Connect Procedure (WSS + JWT)**
  - Dependencies: Task 5
  - Notes: Connect using username=user_id and password=JWT; clientId format: <app>:<user_id>:<device_id>:<ts>. Send WILL message disabled unless required. Verify CONNACK and surface errors. Persist minimal connection state for diagnostics.
  - Files: plans/workflow.md
  - Status: Not Started

7. **Subscription, Retained Handling, and QoS**
  - Dependencies: Task 6
  - Notes: Subscribe to users/{user_id}/vouchers at QoS=1. On SUBACK, process retained messages deterministically: treat retained flag as a signal for offline delivery catch-up. Implement de-duplication via voucher_id/message_id and a short-lived local cache.
  - Files: plans/workflow.md
  - Status: Not Started

8. **Voucher Message Processing and Acknowledgment Policy**
  - Dependencies: Task 7
  - Notes: Parse payload and render immediately. If backend requires explicit acknowledgment to clear/overwrite retained messages, send ACK via HTTP or a dedicated topic (e.g., users/{user_id}/vouchers/ack) with voucher_id. Suppress duplicate UI if the same voucher_id is seen again.
  - Files: plans/workflow.md
  - Status: Not Started

9. **Push Notification Interop**
  - Dependencies: Task 4, Task 7
  - Notes: Handle push notifications to wake the app and deep-link to the voucher screen. Ensure idempotent UI updates when both push and retained MQTT deliver the same voucher. Track attribution (push-open vs MQTT-real-time).
  - Files: plans/workflow.md
  - Status: Not Started

10. **Reconnect and Offline-to-Online Flows**
  - Dependencies: Task 6, Task 7
  - Notes: Implement automatic reconnect with preserved session (when supported). On reconnect, expect retained delivery without extra API calls. Provide UX for transient errors and backoff. Log last-seen voucher_id to avoid regressions.
  - Files: plans/workflow.md
  - Status: Not Started

11. **Telemetry and Diagnostics**
  - Dependencies: Task 6-10
  - Notes: Emit events for device registration, JWT retrieval, connect/disconnect, subscribe success, voucher receipt (online/retained), push receipt/open, ACK sent, and UI render outcome. Include anonymized error codes and timings.
  - Files: plans/workflow.md
  - Status: Not Started

12. **Security and Privacy Controls**
  - Dependencies: Task 5-8
  - Notes: Keep JWT in memory only, scrub logs, validate deep-link inputs, and enforce least-privilege assumptions (per-user topic only). Implement feature flags to disable MQTT if needed.
  - Files: plans/workflow.md
  - Status: Not Started

13. **Testing Matrix**
  - Dependencies: Tasks 1-12
  - Notes: Cover first install, token expiry during session, online instant voucher, offline retained delivery on reconnect, push+retained duplication handling, reconnect storms, network switches (Wi-Fi/cellular), TLS failures, and payload parsing errors.
  - Files: plans/workflow.md
  - Status: Not Started

14. **Release Readiness**
  - Dependencies: Tasks 1-13
  - Notes: Validate env configs, feature flags, dashboards, crash-free rate, and a rollback switch. Document known limitations and support playbooks.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- The Mini App connects via WSS using JWT, subscribes to users/{user_id}/vouchers at QoS=1, and receives retained messages upon reconnect without additional polling.
- Voucher UI renders exactly once per voucher_id even if both push and retained MQTT deliver the event.
- Telemetry shows stable connect/reconnect patterns with low error rates and on-time JWT renewals.

## Potential Risks and Mitigations
1. **Duplicate voucher UI due to push + retained**
  Mitigation: Deduplicate by voucher_id and suppress repeat renders; optional ACK to backend to clear retained state.
2. **Token expiry or invalidation mid-session**
  Mitigation: Proactive renewal, error-driven re-auth, and seamless reconnect.
3. **Handshake or proxy compatibility issues**
  Mitigation: Test across environments; provide fallback endpoints and robust error reporting.

## Alternative Approaches
1. Poll-only on app open; lower complexity but worse UX and higher load.
2. Push-only wake + API fetch; avoids retained but adds backend dependencies and latency.
