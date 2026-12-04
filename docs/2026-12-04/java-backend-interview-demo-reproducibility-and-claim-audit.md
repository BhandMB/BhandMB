# Java backend interview demo reproducibility and claim audit

## Purpose
Prepare a portfolio demonstration that is repeatable and accurately represents implemented functionality.

## Repository audit
For each resume skill or project claim, identify the exact implementation or evidence. Separate implemented features from planned improvements and learning-level familiarity. Remove stale README statements and commands that no longer match the build.

## Reproduction checklist
Record supported JDK and build-tool versions, database prerequisites, environment variables, migration or seed behavior, startup command, test command, and expected local URL. Use placeholders for secrets and never commit local database files.

## Demo script
Demonstrate one end-to-end API workflow, one validation failure, one authorization denial, and one persistence check. Explain the relevant controller, service, repository, entity, and DTO responsibilities without overstating architecture.

## Acceptance checks
- A clean clone can be built using documented steps.
- Demo data is synthetic and repeatable.
- API examples match current behavior.
- Tests run independently of local machine state.
- Every interview claim is backed by visible repository evidence.
