# Java backend project release readiness and demo checklist

## Reproducibility
Verify a clean clone can be built using documented Java and build-tool versions. Record exact setup, database initialization, run, and test commands.

## Security review
Check for committed secrets, unsafe sample credentials, permissive CORS, exposed diagnostics, missing authorization checks, and sensitive logging. Use sanitized sample data.

## API quality
Verify validation, error response consistency, pagination limits, authorization boundaries, and API documentation against actual endpoints.

## Evidence
Capture the commit used for the demonstration, successful build/test output, representative API requests, and known limitations. Do not claim deployment, performance, or coverage that has not been verified.

## Demo flow
Explain one request from controller through service and persistence, demonstrate a successful case and a rejected case, and describe the design trade-offs and next improvements.