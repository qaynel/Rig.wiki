---
date: 2026-10-24
source: agent
topics: distribution-and-release
decisions:
status: current
supersedes:
tags: qa, review, checkpoint
summary: QA automation loop began; baseline full suite runs while release authorization defects and stale Wiki restoration are being repaired.
---

The owner authorised the agent to execute the test, repair, review and QA PR loop, leaving owner-only signing to the owner. The candidate starts on `vaibhav-kodiyan/ai-sdlc-harness`, five commits ahead of `origin/qa-prod`, with uncommitted code and tests. The 6.0.0 oracle verifies. The current `npm test` run began before concurrent fixes and is diagnostic; a final full run must be repeated after candidate freeze.

An independent preliminary reviewer reproduced a publication bypass: acknowledgement and platform sign-off could publish despite missing security, independent-review and scenario-coherence evidence. A focused worker made public readiness unconditional and proved the regression red then green. Another focused worker bound `key_protection` into the signed sign-off change action and passed its focused test. Neither worker edited protected acceptance files, committed or pushed.

The reviewer also found that platform mode currently mints a JSON receipt without a platform authentication action. The owner was asked whether to fail that mode closed until a verified mechanism exists or use a freshly invoked, honestly lower-assurance sudo prompt. No decision has been assumed.

The local signed AI-SDLC contract is ignored by git. Fresh CI restores Wiki pages from the GitHub Wiki tab, whose published AI-SDLC manifest and signature are older than the local signed bytes. The main test workflow restores that stale copy; the advisory AI-SDLC workflow currently does not restore Wiki. The local Wiki must be published and a clean-checkout verification completed before exact-head QA evidence counts. The six 6.0.0 Gate 1 files remain tracked in git because the QA pin reads them from the candidate commit.

Next: finish the diagnostic full run; resolve platform handling; update and publish the local Wiki; freeze final bytes; run `npm test`, fresh release review, deployment gate, then a QA PR and exact-commit hosted checks where authorised.
