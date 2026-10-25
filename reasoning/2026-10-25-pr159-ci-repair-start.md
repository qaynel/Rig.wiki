---
date: 2026-10-25
source: agent
topics: distribution-and-release, testing-strategy
decisions:
status: current
supersedes:
tags: interdependency
summary: PR 159 repair began at clean head 0bbe1c26; required test and catalogue shard 5 are red, while advisory failures include protected and public-download gaps.
---

# PR 159 repair start

At 2026-10-25 07:26 UTC the checked-out branch `vaibhav-kodiyan/ai-sdlc-harness` and PR 159 head were both `0bbe1c26d23e34eb20f89f79a4c9ffe6e46bc4c3`; the working tree was clean. The 6.0.0 Gate 1 oracle and AI-SDLC programme both verified under `gate1-owner`. The exact PR checks were red in the main `test` job and catalogue shard 5. Two bounded Luna workers own those diagnoses, with no shared file edits or push authority.

The advisory matrix also reports PT-017 as environment-bound because shared runners lack the enrolled owner key, and PT-046 fails because its positive fixture records `review` and `security` while the current public release policy additionally requires `independent-review` and `scenario-coherence`. The protected test cannot be changed by an agent, and weakening release readiness to satisfy it would contradict the current security rule. The offline public-download job points to the v6.0.0 GitHub source tarball, which has no `rig-archive.json`; PT-068/PT-077 therefore fail. That published release cannot be replaced as part of this repair.

In flight: reproduce and repair the two required CI failures, inspect the advisory contradiction and public docs, then run focused and final gates on candidate bytes. Next: integrate worker evidence, prepare any precise protected amendment for owner action, perform independent review and release checks, push only after local `npm test` is green, and verify the new exact head.
