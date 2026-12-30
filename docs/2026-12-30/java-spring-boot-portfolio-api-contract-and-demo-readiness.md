# Java Spring Boot Portfolio API Contract and Demo Readiness

> Review guidance and proposed acceptance criteria. This document does not claim that the capability is implemented.

## Purpose

This guide captures practical design and verification considerations for Java backend portfolio.

## Recommended rules

- List each demonstrated endpoint with method, authorization, request shape, and response behavior.
- Include representative validation and authorization failures alongside successful examples.
- Verify README setup commands against the actual project configuration before publishing.
- Keep claims about tests, deployment, and integrations limited to evidence present in the repository.

## Review workflow

1. Inspect the current implementation and identify the relevant UI, service, persistence, or configuration boundary.
2. Describe expected behavior for success, empty results, invalid input, authorization failure, and transient errors.
3. Check that retries and repeated user actions do not create duplicate or inconsistent state.
4. Update tests and documentation with the smallest coherent implementation change.
5. Verify the result using reproducible steps and record any remaining limitations.

## Acceptance checklist

- [ ] Behavior is deterministic and documented.
- [ ] Validation and authorization are enforced at the appropriate boundary.
- [ ] Loading, success, empty, and failure states are distinguishable where applicable.
- [ ] Sensitive values are not exposed in logs, URLs, or user-facing errors.
- [ ] Automated checks cover important boundary and regression cases.
- [ ] Public documentation matches verified repository behavior.

## Verification evidence

For an implemented change, attach relevant test names, sample scenarios, and a concise manual verification note. Until then, use this document as a proposal and review checklist, not as evidence of shipped functionality.
