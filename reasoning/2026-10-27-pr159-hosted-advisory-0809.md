---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
status: current
summary: Downloaded hosted advisory preserves Linux/Windows85/88 and macOS86/88; PT060 sandbox gap under diagnosis;42 supplemental criteria and final local handoff30/30 recorded.
---

Downloaded the PR advisory result artifacts for merge-candidatee5edfbcd attached to heade33c4929. macOS86/88 fails only the two unchanged protected acknowledgement-publication expectationsPT046/PT072. Linux and Windows85/88 additionally failPT060: runtime returned evidence_kind gap instead of executed. These are preserved as failing advisory results, not waived or silently relabelled. Luna is diagnosing the exact sandbox prerequisites, with no source/protected changes authorised by this follow-up. Public archive checks there used provisional CI transport and disposable signing fixtures, never actual publication or enrolled-owner approval. Supplementary checklist now has42 concrete rows covering new lifecycle/provenance/convergence work and earlier reported boundaries. Local final handoff combined30/30 rerun passed. Required main CI remains in flight. Next: verify hosted replay cause, incorporate exact limitation and setup, collect requiredCI and publish final wiki/reviewer packet. The earlier trace's0806 time label was approximate; actual clock before this trace was0808UTC.
