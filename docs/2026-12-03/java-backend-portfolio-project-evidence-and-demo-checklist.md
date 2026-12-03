# Java backend portfolio project evidence and demo checklist

## Purpose
Help a reviewer verify backend engineering claims quickly and reproduce the project locally.

## Evidence map
For each resume claim, link to a concrete artifact: REST endpoint, service rule, database mapping, security configuration, validation path, test, API specification, or deployment file. Avoid listing tools that are not actually present in the repository.

## Demo sequence
1. Explain the problem and high-level architecture.
2. Show the domain model and database relationship choices.
3. Demonstrate one successful API workflow.
4. Demonstrate validation and a meaningful error response.
5. Show role-based access with one allowed and one denied request.
6. Run the automated test suite and explain its scope.
7. Explain local configuration and safe handling of secrets.

## Reproducibility
Document supported Java and build-tool versions, database setup, environment variables, migration or initialization behavior, and exact run/test commands. Use placeholder values in examples; never publish real credentials.

## Review checklist
- README commands match the current build configuration.
- Screenshots do not reveal personal data or secrets.
- API examples match the implemented contract.
- Tests are repeatable and do not depend on local developer state.
- Known limitations are stated honestly.

## Interview preparation
Prepare concise explanations for one design trade-off, one bug fixed, one security boundary, one test strategy, and one improvement planned. The strongest portfolio evidence is a working, reproducible feature—not a list of buzzwords.
