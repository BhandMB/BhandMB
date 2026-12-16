# Java Backend Project Release and Reproducibility Checklist

## Purpose
Provide a repeatable release review for Java and Spring Boot portfolio repositories.

## Build reproducibility
- Document the supported JDK and Maven or Gradle version.
- Pin plugin and dependency versions where appropriate.
- Provide a clean-checkout build command.
- Keep machine-specific paths and credentials out of project configuration.
- Explain required environment variables and safe local defaults.

## Application readiness
Document startup dependencies, database creation or migrations, API documentation, sample data, and shutdown behavior. Include health checks where implemented and clearly label any planned capability.

## Quality checks
Run compilation, unit tests, integration tests, formatting or static analysis checks that the repository actually supports. Record skipped checks and known failures honestly. Do not claim a green pipeline without evidence.

## Security review
Check for committed secrets, unsafe debug settings, overly broad CORS, missing authorization checks, and sensitive data in logs. Use synthetic demo accounts and data.

## Release evidence
Tag or identify the release commit, summarize user-visible changes, list known limitations, and provide exact verification steps for a reviewer. Keep README instructions synchronized with the tested version.