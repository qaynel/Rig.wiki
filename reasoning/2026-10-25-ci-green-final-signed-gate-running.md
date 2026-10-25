---
date: 2026-10-25
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: superseded
supersedes:
tags: interdependency
summary: Signed release candidate 29ee1f73 is committed locally; final full gate and clean offline replay are running before push.
---

At 2026-10-25 16:12 UTC, both owner-signed programmes verify and the focused install criterion passes on 6.0.1. The reviewed 29-file candidate is committed locally as 29ee1f73; the working tree is clean. The final npm test is running on these exact bytes, with no failure reported so far. A separate fresh clone of this commit restores the published wiki and builds/runs the complete acceptance lane in a network-disabled Docker container. These are candidate checks, not public-release evidence.

The owner-amended wiki and technical design were published as 182d9cd. The PR remains open against QA, whose current head is the old v6.0.0 commit ea46b9d. No candidate push, QA promotion, tag or release has happened. The current authenticated GitHub account reports repository admin/push permissions; read-only checks confirm the PR is mergeable. Existing PR results still describe the previous head, so none is evidence for 29ee1f73.

In flight: final repository gate, fresh offline replay, and a minimal Luna CLI preflight for the required binding review wrapper. Next: inspect successful exits, obtain the fresh exact-byte review receipt, push this branch and inspect hosted jobs, then follow exact-QA eligibility and owner-authenticated publication. Preserve public-release downloads on PRs; no lifecycle split was applied.
