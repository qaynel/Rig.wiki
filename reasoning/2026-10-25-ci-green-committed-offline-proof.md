---
date: 2026-10-25
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: superseded
supersedes: 2026-10-25-ci-green-final-signed-gate-running
tags: interdependency
summary: Commit 29ee1f73 passes all 88 tests in fresh-checkout network-disabled Docker; final full suite is still active.
---

At 2026-10-25 16:16 UTC, the fresh checkout of committed 6.0.1 candidate 29ee1f73 restores the current wiki, verifies both signed oracles, builds the archive, and passes all 88 acceptance tests in Docker with networking disabled. This is candidate behavior proof only. The final npm gate is still running with no reported failure, and the working tree remains clean.

The existing Luna CLI model is available for the required fresh release-review wrapper: a minimal read-only preflight succeeded. No binding review receipt has been produced yet; it follows the full gate. Read-only QA branch-protection inspection confirms test, frozen-oracle pin and all three process-cleanup checks are required, with no manual review requirement. No rule or setting was changed.

Next: inspect final gate exit, generate and validate the fresh binding receipt, push this branch, and verify exact-head hosted checks before exact-QA authenticated release preparation. Existing public v6.0.0 lacks the new archive; retain the owner-selected release-first approach and do not substitute Actions artifact transport for public-distribution evidence.
