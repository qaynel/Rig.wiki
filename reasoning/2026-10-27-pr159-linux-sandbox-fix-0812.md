---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
status: current
summary: Confirmed advisory Linux sandbox setup omission fixed with regression; new full npm gate running on digest32da6ea6; Windows fail-closed diagnostic proposed only in owner amendment.
---

Read-only Luna diagnosis found the Linux advisory omitted the existing ordinary-CI bubblewrap/AppArmor/user-namespace setup. Reused that exact Linux-only step and added an unprotected ordering/prerequisite regression; demonstrated red before then3/3 green. This is a necessary nonprotected correction, so the earlier pushed candidate is no longer the final current-byte proof. New full npm gate started on implementation digest32da6ea615af7fa53e30127172d487b54f864b4ecad68c8057c9b05a0b44ae6b,2294files. No runtime sandbox boundary weakened. Windows native replay remains unsupported and refuses execution; WSL2/Linux with a successfully probed sandbox is the available execution route. Prepared owner-only PT060 diagnostic correction must label only explicit missing-tool/unsupported-platform evidence, retain all execution assertions and nonzero result, and preserve exactly one primary PT060. Probe failures and arbitrary replay defects must remain regressions. No live protected bytes changed. Next: finish new full gate, regenerate/reverify one complete unsigned amendment and evidence, push verified correction, collect final exact-head required and Linux advisory results, publish final wiki.
