---
date: 2026-10-25
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: superseded
supersedes:
tags: interdependency
summary: Signed candidate remains unchanged; final local gate is CPU-active and advancing without a reported failure, with commit/push awaiting its exit.
---

At 2026-10-25 15:29 UTC, final npm test remains active after about seven minutes. Its catalogue process is CPU-active and the log has advanced through process cleanup and metadata checks without a failure. Candidate hashes were recorded in .context/ci-green/candidate-hashes.json. Six files remain staged and no other publishable worktree change exists. The owner signature still verifies; the fresh-checkout hosted-mode replay passed all 88 tests.

The full suite must finish before push. Existing GitHub v6.0.0 still has no assets and points at ea46b9d, so public-download Docker checks cannot pass merely by rerunning the repaired setup. Next: inspect final npm exit, commit/push if green, verify hosted OS jobs, and present the concrete release-sequencing boundary.
