# Negotiation Log

## Pair
Core Business → Access Gate

## Issue 1: Access check response format
### Context
Access Gate needs to know whether a user is allowed to enter or exit.
### Problem
A plain boolean is not enough for troubleshooting.
### Decision
Core Business returns `allowed`, `decision`, `reason`, and `policyId`.
### Rationale
Access Gate can act quickly while still having a human-readable reason.
### Impact
Access Gate must parse a structured JSON response.

## Issue 2: Subject types
### Context
Different subjects may request access, such as students, staff, or visitors.
### Problem
A single schema cannot clearly describe different subject fields.
### Decision
Use `oneOf` with discriminator `subjectType`.
### Rationale
The contract remains extensible and clear.
### Impact
Both sides must send a valid `subjectType`.

## Issue 3: Nullable reason field
### Context
Some successful decisions may not need a detailed reason.
### Problem
OpenAPI 3.1 no longer uses `nullable: true` as the main style.
### Decision
Use union type `type: [string, "null"]`.
### Rationale
This satisfies OpenAPI 3.1 requirements.
### Impact
Consumer must handle `reason` as string or null.

## Issue 4: Error format
### Context
Both services need consistent error handling.
### Problem
Different error structures make integration difficult.
### Decision
Use Problem Details with `application/problem+json`.
### Rationale
It is a standard error response format.
### Impact
Access Gate can display and log errors consistently.

## Issue 5: Gate command execution
### Context
Core Business may need to request Access Gate to open, close, or lock a gate.
### Problem
Commands must be traceable.
### Decision
`POST /gate-commands` returns `commandId` and `status`.
### Rationale
This allows async device execution while keeping REST request synchronous.
### Impact
Access Gate must return command status immediately.

## Issue 6: Sign-off
### Context
Both sides need to confirm the API contract.
### Decision
Provider and Consumer agree to version `1.0.0`.
### Rationale
The contract is ready for mock and implementation.
### Impact
Future changes must follow `VERSIONING.md`.

## Sign-off
- Provider representative: Core Business team
- Consumer representative: Access Gate team
- Status: Approved
