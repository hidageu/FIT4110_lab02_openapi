# VERSIONING

## Version 1.0.0

### Release date
2026-05-28

### Summary
Initial OpenAPI contract for Pair 03: Core Business → Access Gate.

### Changes
- Added OpenAPI 3.1.0 contract.
- Added access check API.
- Added gate command API.
- Added policy validation API.
- Added access session API.
- Added Problem Details error response.
- Added `oneOf` and discriminator for access subject.
- Added nullable union type field.

### Compatibility
This is the first contract version, so there are no breaking changes.

## Versioning Rules
- PATCH: fix descriptions, examples, or documentation only.
- MINOR: add backward-compatible fields or endpoints.
- MAJOR: remove or rename fields/endpoints, or change response structures.
