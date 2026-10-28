---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
decisions:
status: current
supersedes:
tags: verification
summary: Both owner amendments are combined and dry-run clean; new live acceptance83/88 preserves five real failures; final full ordinary gate continues.
---

# Combined owner packet and refreshed acceptance

The complete all-amendments patch is .context/pr159-owner-all-amendments.patch, SHA-256 eede4ba648701633868636c1659dc94083c912619db7de9a361e160b60376ede. It concatenates the unchanged complete AI-SDLC component with the original-verifier amendment. Parent independently checked component hashes, current helper bytes, live original protected files and signature hash, then ran git apply --check successfully. No protected change was applied. The original proposal pins the resolver as entry17 and passes4/4 isolated regression/17-file95-case manifest coverage; the live original still verifies16/95. The mutable amendment request now has complete scope, both messages and exact owner-only apply/sign commands. Original and AI-SDLC confirmation digests remain separately specified under the same existing root.

A fresh unchanged live acceptance rerun explicitly removed owner-key and public-archive environment variables:83/88, five failures, zero skips, exit1. Three named environment gaps remain PT-017/PT-068/PT-077; PT-046/PT-072 remain actual frozen-policy regressions. Logs/results are .context/pr159-followup-live-acceptance.*. No disposable key or local archive is represented as owner/publication proof.

The final full npm run remains active after its source freeze, with no new failure reported in streamed output. Its definitive exit will be recorded separately. The signer/policy21/21 and sandbox/workflow28/28 parent results remain current. Existing source-only six-file hashes will be checked before delivery; uncommitted owner CLAUDE additions are included in that candidate. The reserved extra binding attempt remains unused. Next steps are full-gate completion, exact staged secret scan, source commit/push, current-head CI and final wiki/reviewer evidence publication.
