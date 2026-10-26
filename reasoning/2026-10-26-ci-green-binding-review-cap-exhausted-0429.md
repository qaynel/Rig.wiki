---
date: 2026-10-26
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: current
supersedes: 2026-10-26-ci-green-finalgate-pass-0427.md
tags: review, correctness, release
summary: The second and final allowed binding review failed on a post-rename durability error and prerequisite symlink validation.
---

The final full gate passed on `2ae699d60761f2b820319eb97a245e6da3576d71`,
but the sole remaining binding review attempt completed with verdict `fail`
at 04:28 UTC. The major finding is that `atomicWrite` renames the updated
`.rig/run.json` before syncing its directory; if the sync throws, `enter()`
reports `allowed: false` although the phase transition is already visible.
The minor finding is that `present()` follows an outside symlink when checking
required phase artifacts, allowing an unvalidated prerequisite to satisfy
onboarding. Attempt cap is exhausted (2 failures, 0 infra); do not retry.

The local branch, upstream tracking ref, and `git ls-remote` all reported the
same exact SHA, `2ae699d60761f2b820319eb97a245e6da3576d71`. No push was issued
by this agent; provenance of that already-equal remote ref is unknown. No
release, QA merge, or tag was performed. The captured second report and wrapper output are
`.context/ci-green/release.review.failed-2.json` and
`.context/ci-green/release.review.run-2.log`; attempt history and counters are in
`.context/ci-green/release.review.json.history.json` and
`.context/ci-green/release.review.json.attempts.json`.
