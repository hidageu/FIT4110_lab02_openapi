# Consumer Analysis

## Consumer
Access Gate Service

## Role
Access Gate controls physical or simulated gate devices. It calls Core Business to check whether a subject may enter or exit.

## Needed Capabilities
- Submit access check request.
- Receive allow or deny decision.
- Receive policy validation result.
- Report gate command execution status.

## Key Concerns
- Response must be fast enough for real-time gate operation.
- Error format must be predictable.
- Access subject schema must support student, staff, and visitor.

## Expected Integration
Access Gate sends REST requests to Core Business and processes the decision synchronously.
