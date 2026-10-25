---
date: 2026-10-25
source: intent owner
topics: host-and-ci-coverage, distribution-and-release
decisions: D7
status: current
supersedes:
tags: interdependency
summary: Owner keeps public-release download on PRs and requests a new authenticated release first; candidate/public lifecycle split is rejected.
---

The Docker check downloads the old published release, so fixing this branch cannot make that archive pass. I recommend testing this commit’s downloaded archive on every push/PR, then testing the actual public archive automatically when a release is published. Both checks would run all 88 tests with networking disabled; candidate results would be clearly labeled and would not count as published-release proof. Which approach do you want?
Keep public-release download on PRs; prepare a new authenticated release first
