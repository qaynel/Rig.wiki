---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
status: current
summary: Guarded release handoff has a deterministic red trust-root projection reproduction; narrow shared API repair authorised and in progress.
---

The local release-handoff worker reproduced the exact clean-checkout failure with a real Git fixture. Ignoring the projected .rig trust path in status is insufficient: source inventory still refuses it as uncommitted. Parent authorised only a deterministic exception for the installed root when it exactly matches the canonical root at the candidate Git HEAD, retaining source-digest binding and rejecting arbitrary untracked files. This uses the same existing root, not a fallback signer. The provenance worker is actively implementing this narrow correction; the handoff keeps the regression red until the shared fix is proven. Its other adaptations put async strong publication checks before external writes and prepare integration and release signing requests in one guarded owner session. Independent targeted review is checking the earlier origin/fresh-CI fixes. Proposed amendment primary PT-044 was merged into one test (instead of duplicate IDs), and PT-035 now explicitly proves later passing review preserves prior rounds/attempts. Next: restart final gate after narrow source freeze, then final exact amendment verification and reviewer packet.
