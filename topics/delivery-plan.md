# The delivery plan

The active release is the 6.0.0 closeout, delivered through the existing PR
into `qa-prod`, then promoted on automated evidence for the exact QA commit.
The [specification sheet](../specs/close-everything/specification-sheet.md),
[statement of work](../specs/close-everything/statement-of-work.md) and
[task list](../specs/close-everything/task-list.md) govern scope and proof.
Settled owner decisions are in [CLAUDE.md](../../CLAUDE.md).

## Current sequence

Follow the shipped [change-management policy](../../rig/corpus/standards/change-management.md):
freeze a clean candidate, verify the signed oracle, run the full gate, obtain
fresh independent review, verify docs/versions/trackers, deliver through required
QA checks, prove the exact QA commit, publish and verify the release, then close
trackers. Any change invalidates affected evidence.

The deployment checker runs the full test gate and independently validates the
review receipt against the current technical design, catalogue, implementation
and complete frozen acceptance set. A receipt pathname or old passing run is
insufficient. The [owner runbook](../specs/close-everything/owner-runbook.md)
contains concrete release commands.

## Current constraints

The 6.0.0 release is published and its GitHub issues are closed. The signed
16-file oracle verifies. The [tracker reconciliation](../reasoning/2026-10-24-closed-ticket-tracker-reconciliation.md)
aligns the old board, tickets and transition table with those live closures.
The new AI-SDLC candidate still needs a final full gate, review and exact-head
QA evidence on its own bytes.
The [long-suite checkpoint](../reasoning/2026-10-24-qa-loop-long-suite-checkpoint.md)
records the current diagnostic test and tracker check in flight.
The [coherence checkpoint](../reasoning/2026-10-24-qa-loop-coherence-green-checkpoint.md)
confirms that the reconciled tracker now passes against live GitHub issues.
The [diagnostic suite checkpoint](../reasoning/2026-10-24-diagnostic-suite-red-checkpoint.md)
records the first red run and focused retest work.
The [sign-off checkpoint](../reasoning/2026-10-24-signoff-fail-closed-checkpoint.md)
records the platform-mode safeguard and stable focused results.

The local agent chooses relevant capabilities from one central corpus and
proposes approved grafts into existing repository setup. Optional third-party
skills are fetched selectively; obsolete whole-shelf installation instructions
are historical. See [onboarding](onboarding-flow.md) and
[distribution](distribution-and-release.md).

## History and rationale

The former MVP and its rollout describe v5 history, not the current work list.
Its decisions remain in the [August delivery archive](../archive/2026-08/release-install-and-distribution.md).
The [compacted closeout transcript](../archive/2026-10/close-everything-resume-transcript.md)
preserves owner messages and the execution history without repeated tool output.
Current release findings and cleanup are recorded in
[the readiness checkpoint](../reasoning/2026-10-17-qa-readiness-gate-and-compaction.md).
