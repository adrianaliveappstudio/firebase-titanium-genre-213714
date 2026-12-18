# Change Detection and Integrity Controls

**Project:** Titanium Genre 213714  
**Date:** 2026-12-18

## Controls

- Source changes are reviewed through pull requests.
- The `.github/CODEOWNERS` file routes review requests to the repository owner; it is advisory until branch protection/rulesets are separately enabled.
- The change-detection workflow calculates SHA-256 for changed, non-deleted files in a pull request and publishes a run artifact.
- A hash proves byte-level identity for the measured file at that point in time; it does not prove authorship, ownership, safety, or legal title.
- Workflow artifacts are evidence outputs, not backups. Keep independent backups and preserve commit history.
- Do not include secrets, credential files, private evidence, or generated build outputs in public artifacts.
- Do not force-push, rewrite history, or modify the default branch as part of this governance setup.

## Build and deployment separation

The existing repository workflows for linting, documentation, tests, and publishing remain in place. This governance change does not trigger a production deployment or change Firebase/Azure resources.
