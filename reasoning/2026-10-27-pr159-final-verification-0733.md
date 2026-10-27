---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
status: current
summary: Final code frozen at0731; proposed oracle87/88 with owner-key gap, live83/88, CI signing mechanism2/2, guarded handoff27/27 and both signatures intact.
---

The exact trust-root projection regression now passes: only a regular copy or tightly bound canonical symlink matching Git HEAD corpus-root bytes is allowed; unrelated ignored/untracked files and wrong root bytes refuse. Independent targeted review then identified and closed an expiry race introduced by async CI recheck. The complete signature/message is reverified after the await, catching expiry, artifact-assurance or evidence drift before any write. Focused final security/provenance/signoff24/24 passes and independent review has no remaining targeted findings. Final full npm restarted at0731 on frozen source; earlier interrupted runs are labelled superseded and never counted. The final proposed amendment now has one PT-044 test (no duplicate primary ID) and PT-035 checks history retention. Full isolated proposal:88 total,87 pass, one enrolled-owner-key environment gap, exit1 preserved. Disposable-key CI mechanism2/2 passes separately, not owner approval. Unchanged live lane:83/88; original unsigned-publication expectations remain two real protected-contract failures, plus three environment gaps. Both live signatures verify and all32 programme-protected bytes match the before inventory. Guarded handoff tests8/8, combined27/27; source/API certification precedes GitHub writes, final QA ref/signatures rechecked, old fallback/digest instructions corrected. No binding review/key action/GitHub release/push occurred. Next: full gate exit, exact source digest comparison, wiki publication and final reviewer/signing packet.
