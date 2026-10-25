---
date: 2026-10-25
source: intent owner
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: current
supersedes: 2026-10-25-ci-green-guarded-amendment-ready
tags: interdependency
summary: Owner completed the version-authority amendment; both signatures and focused install test verify, enabling the final6.0.1 gate.
---

Owner replied verbatim: done

At2026-10-25 16:08 UTC, direct verification confirms the exact reviewed three-file amendment is applied and signed: original oracle16files/95cases verifies under gate1-owner, AI-SDLC programme also verifies, and focused AT-DIST-1 passes for6.0.1. The test, acceptance phrase and three business snapshots match the prepared batch; no extra frozen changes are present. Testing manifest and gate1.sig are the expected owner-generated changes.

Next: stage and commit the29-file release candidate locally, run final npm test on clean stable bytes, obtain the fresh binding Luna review receipt, then push and inspect hosted checks. Keep public-release download on PRs; actual publication remains separately owner-authenticated after exact-QA eligibility. No new release has been published.
