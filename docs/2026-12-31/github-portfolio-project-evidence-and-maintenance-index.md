# GitHub Portfolio Project Evidence and Maintenance Index

> Proposed design and review guidance. This document does not claim that the capability is implemented.

## Purpose

Capture a practical review baseline for GitHub portfolio maintenance.

## Recommended rules

- Maintain a concise index of active projects, purpose, stack, and verified run instructions.
- Link feature claims to source paths, API examples, screenshots, or automated test evidence.
- Track known limitations and next maintenance actions without presenting them as completed features.
- Review repository descriptions, README links, dependency status, and release notes periodically.

## Review workflow

1. Inspect the current implementation and identify the responsible UI, service, persistence, or configuration boundary.
2. Define expected success, empty, invalid-input, unauthorized, and transient-failure behavior.
3. Check that repeated actions and retries cannot create duplicate or inconsistent state.
4. Add focused tests for important boundary cases and regressions.
5. Update project documentation only after confirming behavior against the repository.

## Acceptance checklist

- [ ] Behavior is deterministic and documented.
- [ ] Validation and authorization are enforced at the appropriate boundary.
- [ ] User-facing states and errors are understandable and accessible where applicable.
- [ ] Sensitive information is not exposed in logs, URLs, receipts, or examples.
- [ ] Automated checks cover important edge cases.
- [ ] Documentation and portfolio claims match verified implementation evidence.

## Verification evidence

When implemented, record relevant test names, representative scenarios, and concise manual verification steps. Until then, this document is a proposal and review checklist, not evidence of shipped functionality.
