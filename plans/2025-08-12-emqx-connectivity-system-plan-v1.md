# EMQX Connectivity Integration – System Plan

## Objective
Detail how the existing EMQX cluster connects securely to both the Backend services and the Mini App, including authentication, authorization, webhooks, topics, and transport choices (WSS/TLS), aligned with the hybrid voucher workflow.

## Implementation Plan
1. **EMQX Ingress Endpoints and TLS**
  - Dependencies: None
  - Notes: Document public WSS endpoint for clients and internal TLS endpoint for backend publish/webhooks. Include listener ports, SNI/Host configuration, certificates, and ciphers. Specify health check endpoints and readiness probes per node.
  - Files: plans/workflow.md
  - Status: Not Started

2. **Authentication Strategy (JWT)**
  - Dependencies: Task 1
  - Notes: Use backend-issued short-lived JWT for client CONNECT. Define EMQX authN plugin/config: issuer, audience, allowed algs, clock skew, and claim mapping (sub=user_id). Specify token length/TTL and renewal expectations.
  - Files: plans/workflow.md
  - Status: Not Started

3. **Authorization and ACLs**
  - Dependencies: Task 2
  - Notes: Enforce per-user topic access: subscribe to users/{user_id}/vouchers only; publish rights limited as needed. Align ACLs with JWT claims or backend-assigned roles. Include tests for negative cases (cross-user access).
  - Files: plans/workflow.md
  - Status: Not Started

4. **Webhooks for Presence**
  - Dependencies: Task 1-2
  - Notes: Configure client.connected and client.disconnected webhooks pointing to Backend. Set retry policy, timeouts, and signing/secret for verification. Define payload schema mapping to Redis presence keys.
  - Files: plans/workflow.md
  - Status: Not Started

5. **Publish Mechanisms for Backend**
  - Dependencies: Task 1-3
  - Notes: Choose between Backend as MQTT client or EMQX HTTP Publish API. For MQTT client, define connection pool, QoS, retain behavior, and backoff. For HTTP API, define auth method, TLS, and rate limits. Standardize message envelope (voucher_id/message_id).
  - Files: plans/workflow.md
  - Status: Not Started

6. **Retained Message Policy and Cleanup**
  - Dependencies: Task 3-5
  - Notes: Enable retained messages on users/{user_id}/vouchers. Define cleanup via client ACK or time-based TTL. Ensure only latest voucher is retained per user if policy dictates. Document operational procedures for stuck retained messages.
  - Files: plans/workflow.md
  - Status: Not Started

7. **Observability and Capacity Planning**
  - Dependencies: Task 1-6
  - Notes: Expose metrics for connect/disconnect, publish success/failure per QoS, retained message counts, webhook success rates, and node resource usage. Define alert thresholds and scaling triggers.
  - Files: plans/workflow.md
  - Status: Not Started

8. **Security Posture**
  - Dependencies: Task 1-6
  - Notes: Enforce TLS everywhere, rotate keys/certs, restrict admin APIs, and validate webhook signatures. Ensure no wildcard topics for clients and sanitize logs.
  - Files: plans/workflow.md
  - Status: Not Started

9. **Resilience and Failover**
  - Dependencies: Task 1-7
  - Notes: Configure session persistence where supported, shared subscription avoidance for per-user topics, and reconnection strategies. Validate behavior on node failover and network partitions.
  - Files: plans/workflow.md
  - Status: Not Started

10. **Testing and Validation**
  - Dependencies: Tasks 1-9
  - Notes: Connection/auth/ACL tests, webhook delivery reliability, retained message delivery on reconnect, and load tests for campaign fan-out scenarios.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Clients authenticate to EMQX using backend-issued JWTs; access is limited to their own per-user topics.
- Backend can publish messages with QoS=1 and retain flags reliably using the chosen mechanism (MQTT client or HTTP Publish API).
- Webhooks update presence in Backend/Redis with high reliability and verifiable signatures.
- Retained messages are delivered upon reconnect and cleaned according to policy.

## Potential Risks and Mitigations
1. **ACL misconfiguration exposing topics**
  Mitigation: Automated tests against cross-user access; strict claim-to-topic mapping.
2. **Retained message accumulation**
  Mitigation: Latest-only policy with overwrite, or explicit delete after client ACK; monitoring of retained counts.
3. **Webhook delivery failures**
  Mitigation: Retries with backoff, dead-letter logging, and alerting on error rates.

## Alternative Approaches
1. Client cert (mTLS) instead of JWT; stronger auth but heavier client provisioning.
2. Backend-only queue with delivery on connect (no retain); reduces broker state but adds backend complexity.
