# V2 Task 06 - MQTT Connect Procedure (WSS + JWT)

## Objective
Connect to EMQX over WSS using username=user_id and password=JWT with a structured clientId and robust lifecycle handling.

## Implementation Plan
1. Define clientId format <app>:<user_id>:<device_id>:<ts> and disable WILL unless required.
  - Dependencies: Task 5
  - Notes: Persist minimal diagnostics state only.
  - Files: plans/workflow.md
  - Status: Not Started
2. Implement connect, verify CONNACK codes, and surface actionable errors.
  - Dependencies: Task 5
  - Notes: Coordinate with reconnect and token refresh.
  - Files: plans/workflow.md
  - Status: Not Started
3. Ensure clean disconnect on logout and app lifecycle events.
  - Dependencies: Task 12
  - Notes: Flush pending messages safely.
  - Files: plans/workflow.md
  - Status: Not Started

## Verification Criteria
- Successful connects with correct authentication.
- Clear error reporting for failed CONNACKs.
- Proper disconnect behavior without leaks.

## Potential Risks and Mitigations
1. Error surfaces not actionable
  Mitigation: Map CONNACK/transport errors to clear categories.
2. ClientId collisions
  Mitigation: Include device_id and timestamp; consider random suffix.

## Alternative Approaches
1. Use WILL message to signal unexpected disconnects if operationally helpful.
2. Employ session expiry to preserve state across reconnects.

Source: plans/2025-08-12-frontend-miniapp-emqx-and-push-integration-v2.md:1