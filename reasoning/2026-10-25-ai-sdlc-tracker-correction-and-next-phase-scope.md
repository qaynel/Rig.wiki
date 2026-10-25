---
status: current
checked: 2026-10-25
owner: rig-grilling
topics: gate1-signing, delivery-plan, host-and-ci-coverage
summary: Corrected a stale deployment tracker after the owner's AI-SDLC signature; next phase is publishing the release archive, not re-implementation.
---

# Tracker correction and next-phase scope after the owner's AI-SDLC signature

Owner confirmed the Gate 1 signature for the AI-SDLC programme
(`approve-gate1.js lock --programme ai-sdlc --confirm-digest-delta
bb4594d795048419f620a06bc5b4588eb6a2b3cad8ac37dc99fb7b2abce0573c`), covering
the PT-046 fixture fix at `57c9fd4f`, and said "go ahead, start the next
phase."

Before acting, audited the real state via a subagent (read-only) rather than
trusting `wiki/status.md`'s conflicting same-day entries:

- Commit `a004c0f3` (WP01-WP11 implementation) is an ancestor of the current
  branch tip, not diverged — no merge needed. The full implementation is
  already committed on `vaibhav-kodiyan/ai-sdlc-harness`.
- `wiki/specs/ai-sdlc-harness/23-deployment-tracker.md`'s "Evidence on
  2026-10-25" row was stale: it reported 84/88 with PT-046 still failing,
  but that was written before `57c9fd4f` landed. Real count on current HEAD:
  **88 total, 85 pass, 3 fail**, all three environment-bound by design
  (PT-017 needs the owner's key; PT-068/PT-077 need a real downloaded
  release archive).
- The tracker's "uncommitted" notes for the catalogue-shard-5 sandbox fix and
  the Windows four-file CRLF/path fix were also stale — both are committed
  (`6636ac3f`, `bb107789`, `6a3921ef` respectively) and confirmed green on
  the latest hosted `gh pr checks 159` run.

Corrected the tracker's top table and the owner/boundary sections to match.

## What "next phase" actually is

Not re-implementation — that's done. What's left to reach deployment-ready:

1. ~~The Linux/macOS hosted clean-install dispatch is blocked by an HTTP 403~~
   — stale: retried the same dispatch later the same day and it passed
   cleanly on both OSes with no 403 (`clean-install-e2e` run 40193272621).
   The evidence gap this item described is closed; see the deployment
   tracker's "Exact-SHA clean install" row.
2. Captured exact-SHA clean-install evidence on Linux and macOS (done, see
   above). Windows is covered by the AI-SDLC advisory lane instead of this
   workflow, per the tracker.
3. Publishing an actual release archive (closes PT-068/PT-077) is a
   separate, owner-authorised step per North star 26/27 — not implied by
   today's signature, not started.

No merge, no publish, no further protected-file edits are in scope without
further owner action.
