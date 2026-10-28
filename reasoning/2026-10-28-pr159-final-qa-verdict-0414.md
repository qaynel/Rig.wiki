---
date: 2026-10-28
source: agent
topics: gate1-signing, review-receipts
decisions:
status: current
supersedes: 2026-10-27-pr159-qa-prod-verdict.md
tags: verification
summary: Final c01e84dc exact-head QA eligible: all nine required checks and both six-job full workflows green; advisory failures/protected signer amendment and production evidence remain explicit.
---

# Final PR159 QA verdict

Refreshed after session resume on2026-10-28: local HEAD equals PR source c01e84dc6474ff67e8778d1cd9e7dc4a87bfc471; PR159 is open against qa-prod; the worktree is clean. All nine required entries are SUCCESS. Both full hosted workflows completed success, including all five catalogue shards each: push40517385141 and PR40517394725. Gate1 pin40517387839 and all cleanup platforms on push40517385027/PR40517394549 pass. GitHub mergeStateStatus is UNSTABLE, not BLOCKED.

Local full npm exit0: core1484/1486, two Linux-specific skips, secrets19/19, Pi15/15, MCP6/6. The three real Gitleaks cases executed and passed locally. Hosted exact-source core1477/1486 has nine explicit skips: six absent-Bun cases covered by current dedicated cleanup runs, plus three optional real-scanner cases covered by the current local complete suite. The hosted Linux parent-death assertion passed asok1301. No skip is represented as executed in that job.

Actual-source advisory40517384772 records c01e84dc on every platform: Linux/macOS86/88, Windows85/88. PT-046/PT-072 still fail everywhere; Windows additionally fails PT-060 due its unsupported native sandbox. The raw frozen lane classifies these as regressions, with zero environment gaps and zero skips. The workflow's success is only continue-on-error; each platform job failed. PR advisory40517394644 records synthetic mergefd62d5cba465968db8a483470dd4236e5502946a, with parents exact sourcec01e84dc and baseea46b9dcb9a679bf8fcbbadcd46bd751eaa21d4f, and the same counts/failures. Public-byte verification correctly skips before publication. There is no new advisory regression.

The original20 review findings reconcile as15 fixed, three owner-only M-07/M-11/N-18, N-15 partially fixed with its protected original-checker companion still pending, and B-05 as-designed. The source signer/policy PATH fix and installed helper are tested; the original checker is manifested and unchanged live. The full combined owner patch is complete, unapplied and unsigned, including the original helper-pinning/verifier/test-fixture supplement. Isolated proposed original regression4/4, proposed original manifest17/95; live original16/95 and all32 AI-SDLC protected files unchanged. The AI-SDLC proposal87/88 leaves only the real owner-key environment proof. No live signature, owner key or additional binding attempt was used.

The67-line CLAUDE owner record is now committed. The previous verdict's digest-variable-before-merge statement is superseded by settled North star28: feature-to-QA never requires a release, owner signature or public digest. Digest API access was rechecked and remains403; its configured value is unverified and actual public-download proof remains a production/publication boundary. Private reporting was reverified enabled=true on2026-10-28.

QA eligibility is therefore met on the exact current head under ordinary unprivileged CI. This is not all-tests-cleared or production approval. To make protected assertions consistent, the owner must review/apply/sign both messages in the complete amendment batch, then renew exact-byte tests/CI. Production additionally requires exact-QA certification/binding review, enrolled-owner authentication, actual publication/trusted digest and real public-byte/offline verification. Native Windows replay remains unsupported; no unverified cross-OS wrapper or skipped assertion was added. The existing single extra binding authorization remains unused. Final wiki and reviewer publication follow this verdict.
