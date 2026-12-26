# GitHub Repository Release and Maintenance Checklist

## Purpose
A lightweight release-readiness process; this does not state that a release has been created.

## Before release
Confirm default branch and working tree; review changes and commit messages; verify README setup in a clean environment; review dependencies; exclude secrets and local configuration; run documented build and tests; record known limitations.

## Release notes
Summarize user-visible changes, compatibility, setup changes, and known issues. Link relevant commits or pull requests. Never describe documentation-only changes as application functionality.

## After release
Verify the tag points to the intended commit, links resolve, and the project builds from the release reference. Track follow-up work in repository issues.