# Provider Analysis

## Provider
Core Business Service (A6)

## Role
Core Business is the central business service. It validates access policies, decides access permission, stores business events, and coordinates with other services.

## Provided Capabilities
- Check whether a subject can access a gate.
- Validate access policy.
- Create or inspect access sessions.
- Send gate command requests when needed.

## Key Constraints
- Decisions must be returned quickly for gate operation.
- Error responses must follow Problem Details.
- The API must be stable for Access Gate integration.

## Data Ownership
Core Business owns policy decision data, access decision logs, and business rules.
