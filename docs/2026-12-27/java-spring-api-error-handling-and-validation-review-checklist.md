# Java and Spring API Error Handling and Validation Review

## Purpose
Provide a practical review checklist for backend API quality. This is guidance and does not claim that any specific implementation is present.

## Validation review
Check request DTO constraints, nested validation, enum handling, boundary values, and consistent normalization. Confirm validation is enforced at the API boundary and important business invariants are also checked in the service layer.

## Error handling
Use a centralized and predictable error response. Map expected validation, authentication, authorization, missing-resource, and conflict cases deliberately. Do not return stack traces, SQL messages, secrets, or internal implementation details.

## Verification
Review negative tests for malformed payloads, unauthorized access, invalid state transitions, and unexpected exceptions. Ensure logs include a correlation identifier while minimizing personal or sensitive data.

## Documentation
Keep OpenAPI examples and README error examples aligned with actual behavior. Clearly distinguish implemented behavior from future improvements.