---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
status: current
summary: Real Git-checkout amendment87/88 with only owner-key gap; original/live signatures and32 protected files intact; earlier-head required CI green, latest Linux-corrected gate running.
---

The regenerated unsigned proposal was applied only in a real separate Git checkout and evaluated against the local candidate archive:87/88 pass, zero regressions, one enrolled-owner-key environment gap, original exit1 retained. Root-path defect is corrected before any owner action. All patch, manifest, per-file and signing hashes plus84 unique primary IDs and32 unchanged live protected files pass independent checks; both live signatures verify. Source archive digest staysb2c4e96b670a4916610cef52699cfaa36376cc8913e714d1381e34c37bf17997 because the Linux workflow/regression changes are outside the packaged kit. Earlier heade33c4929 required hosted checks all passed. New full npm gate remains active for the final Linux setup correction. Clarification of the previous trace: digest recomputation confirms the unrelated CLAUDE audience note was already included in the initial32da6ea6 working-tree snapshot, not a mid-gate mutation. That snapshot is stable. The correction-only clean candidate, excluding that unrelated owner note, hase52993a802aa228089407cb9306e134c36fe028f7cd68e60c75636e494117da6. Both are recorded rather than conflated. Next: complete the current ordinary gate, push only owned files, collect new exact-head CI, update current wiki and reviewer postscript.
