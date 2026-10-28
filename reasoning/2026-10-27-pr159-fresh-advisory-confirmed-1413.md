---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
decisions:
status: current
supersedes:
tags: verification
summary: Fresh c01e84dc advisory has no new failures: Linux/macOS86/88, Windows85/88; cleanup/pin green, push five catalogue shards green; full hosted jobs active.
---

# Fresh advisory and hosted progress

PR advisory run40517394644 completed for source c01e84dc6474ff67e8778d1cd9e7dc4a87bfc471. It evaluated synthetic merge fd62d5cba465968db8a483470dd4236e5502946a; the GitHub commit API parent inventory is retained in .context/pr159-followup-advisory-merge.json. Raw artifacts are under .context/pr159-followup-hosted-advisory/. Linux and macOS pass86/88 with only PT-046/PT-072 failed. Windows passes85/88 with those plus PT-060 unsupported replay. Zero skips on all platforms. There is no new signer-mechanism or other regression. Platform jobs fail; workflow success is advisory continue-on-error, not an acceptance pass. Actual published-byte verification is correctly skipped before publication.

The exact-source push advisory40517384772 also completed, and its artifacts are being collected separately to avoid treating the synthetic merge SHA as source HEAD. All cleanup platforms and the independent pin have passed for the new head; all five push catalogue shards pass. Both full hosted test jobs remain active. No all-required-green or production-ready claim is made yet.

The final wiki budget/index checks pass29/29 exit0 after current docs updates. A supplemental broad coherence command was stopped because it redundantly reran historical proving tests; it is not claimed as passing evidence. The complete authoritative local npm gate already passed on the pushed source; current hosted full jobs supply the remaining gate. No source files changed, no counter/owner signature was consumed, and the worktree remains clean. Next: exact-head full CI completion, final reviewer packet and current wiki publication.
