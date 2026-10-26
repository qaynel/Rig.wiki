---
date: 2026-10-26
source: agent
topics: the-overhaul
decisions:
status: historical
tags: review, remediation
summary: Focused integration passed 55/55; independent review found and reproduced a replay copy/digest race before the final full gate.
---

Focused integration passed 55/55. Both independent reviewers examined code they did not author. One unnecessary shell-installer self-manifest addition was removed: it proved only self-consistency, not independent authenticity, and was outside the review's actual baseline installer seam. The remaining baseline installer compares every file against the independent trusted checkout.

The replay/evidence reviewer reproduced a concurrent copy-versus-digest race: an untracked scratch copy could contain transient fixture bytes while the repository was restored before rehash. A deterministic read interception proved the effect. The final repair must retain per-file hashes from the initial candidate snapshot and compare the actual copied buffers against those exact hashes. The learning worker owns that correction and its regression.

The first full npm run is being stopped and retained as partial evidence; it cannot certify final bytes after the race correction. The final full gate will restart once focused evidence and independent rereview cover that correction. The owner-only questionnaire and amendment request are being prepared without changing any protected file. Release/evidence provenance and acknowledgement publication remain protected-contract issues, not successful closures.
