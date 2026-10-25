---
date: 2026-10-25
source: agent
topics: distribution-and-release, testing-strategy
decisions:
status: current
supersedes:
tags: interdependency
summary: The old coherence failure was a live tracker snapshot mismatch; catalogue shard 5 lacks the sandbox setup already present in the full test job.
---

# PR 159 required CI root causes

At 2026-10-25 07:32 UTC, the coherence worker compared the exact old job log with current GitHub state. The old run found 25 candidate-declaration/live-issue mismatches, with no executed-test evidence error. Current `node scripts/check-coherence.js` passes for 66 declarations and 66 live issues. The root agent independently reran the focused `repository check runs coherence and executed-test evidence gates` test: 1/1 passed in 65.9 seconds. Candidate/delivered comparison semantics are intact; changing them to accept either tracker endpoint would weaken the gate. The new PR head must still rerun CI against then-current live issue state.

The catalogue worker reproduced the exact lint-format failure in a Node 22 Linux container without usable user namespaces: `detectSandboxSync()` reports the sandbox unavailable, and `taskCommandSpec` returns `filesystem_isolation_unavailable` before the command starts. The old catalogue shard job installs Node and Python but not bubblewrap or the namespace preparation. The full test job already has those setup/preflight commands. On matching Node 22 + bubblewrap with namespace capability, full shard 5 passed 24/24; without it, only the lint-format case failed and the remaining 23 passed. The catalogue worker is applying the existing full-job setup to the shard job, with no isolation downgrade.

In flight: workflow edit and focused verification; separate Luna worker auditing public documentation, especially a disabled private vulnerability endpoint currently claimed as available. Next: integrate both workers' evidence, run narrow checks and the final full gate, review fresh candidate bytes, then push and observe exact-head checks. Owner signing and publication remain separate boundaries.
