# Backend portfolio project risk and scope register

## Purpose
Provide a lightweight way to keep portfolio work focused and demonstrable. This is a planning template, not a claim that listed risks have occurred.

## Suggested register fields
| Field | Meaning |
|---|---|
| Risk | A concise description of what may go wrong |
| Impact | Effect on correctness, security, delivery, or demo quality |
| Likelihood | Low, medium, or high with a short rationale |
| Mitigation | Practical action to reduce the risk |
| Owner | Person responsible for follow-up |
| Status | Open, monitoring, mitigated, or accepted |

## Common review areas
- Setup instructions differ from the actual Java and Maven versions.
- Secrets or personal data appear in committed configuration.
- Demo credentials are unclear or unsafe.
- API examples do not match current response shapes.
- A README describes features that are not demonstrable.
- Tests depend on undocumented local services.

## Weekly review
Prioritize risks that block a clean clone-and-run experience, compromise authorization, or make project claims difficult to verify. Close an item only after checking the evidence.