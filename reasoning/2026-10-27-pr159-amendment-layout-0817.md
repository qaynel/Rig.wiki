---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
status: current
summary: Corrected unapplied helper root to installed repository layout; complete proposal now checked in a real Git clone; unrelated concurrent CLAUDE owner-note preserved outside this commit.
---

Parent inspection caught a preparation defect: the proposed acceptance helper had a root path adjusted for its temporary evaluation location, which would resolve outside the repository after live application. Corrected the proposal to the original repository-relative root and replaced the temporary overlay with a real shared-object Git clone under.context/pr159-amendment-root. The live oracle remains untouched. Added only the narrow PT060 missing-tool/unsupported-platform failing diagnostic and corresponding fixture description to the same unsigned batch; no duplicate primary test or arbitrary-gap relabeling. Full patch and all signing digests regenerated and previous digests explicitly superseded in the mutable request. An unrelated concurrent owner audience decision appeared in CLAUDE while the new ordinary gate ran; preserved it, excluded it from this remediation commit, and recorded the exact candidate source in the clean clone. No runtime implementation changed during the new gate. Next: validate all proposal hashes and graph, rerun actual-layout isolated acceptance, finish ordinary gate and push only the two owned Linux workflow/regression files.
