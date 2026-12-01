# Java Backend Repository Clean Clone, Build, and Demo Checklist

## Purpose

Make portfolio demonstrations reproducible from a fresh checkout and help distinguish verified behavior from assumptions.

## Repository preflight

- Confirm the default branch and latest commit.
- Check that generated output, local databases, secrets, and personal files are excluded.
- Verify README instructions match the actual build files.
- Confirm required JDK, Maven/Gradle, and database versions.

## Clean setup

1. Clone the repository into a new directory.
2. Copy the example environment file and replace placeholders locally.
3. Start required services using documented commands.
4. Run database migrations or initialization steps.
5. Build from source without relying on stale generated artifacts.
6. Run the documented automated tests.

## Demo rehearsal

Choose one complete workflow and prepare safe demo data. Verify authentication, authorization, validation errors, persistence, and expected failure handling. Keep a short explanation of architecture and important trade-offs.

## Evidence and honesty

Record the exact commit, commands, environment versions, test results, and known limitations. Do not describe a build or test as passing unless it was run successfully on that commit. Never publish credentials or real personal data.

## Acceptance criteria

A reviewer can reproduce setup and the selected demo from a clean clone. Repository documentation and feature claims match the current implementation.
