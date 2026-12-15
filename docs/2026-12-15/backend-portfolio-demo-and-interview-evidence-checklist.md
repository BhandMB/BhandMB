# Backend Portfolio Demo and Interview Evidence Checklist

## Purpose
Make each Java/Spring backend project easy for a reviewer to run, inspect, and discuss without overstating implementation maturity.

## Repository readiness
- README states the problem, stack, prerequisites, and exact setup commands.
- Configuration uses environment variables or documented local defaults; no secrets are committed.
- Database schema and migration/setup steps are reproducible.
- API endpoints, request examples, response examples, and error behavior are documented.
- Role and authorization behavior is demonstrated with representative accounts that contain no real personal data.

## Evidence quality
For every resume claim, identify the source file, endpoint, test, or screenshot that demonstrates it. Label planned features as planned; do not describe documentation or mock behavior as a production implementation.

## Demo sequence
1. Start dependencies and application from a clean checkout.
2. Authenticate with a documented demo account.
3. Demonstrate one successful workflow and one validation failure.
4. Show role-based access behavior.
5. Run the test suite and explain any known limitations.

## Interview preparation
Be ready to explain request flow, service boundaries, persistence, transaction handling, validation, exception mapping, security decisions, and trade-offs. Record unresolved issues honestly in the README.