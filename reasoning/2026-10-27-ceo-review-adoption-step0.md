---
date: 2026-10-27
source: review
topics: what-rig-is, onboarding-flow
decisions:
status: current
supersedes:
tags: review, adoption, risk
summary: CEO-mode adoption review of the forward-deployed distribution design, step 0; nine adoption risks, the selection-is-itself-a-prompt problem, and three sequencing options awaiting the owner.
---

# CEO review (adoption focus), step 0 — 2026-10-27

Reviewing `wiki/specs/office-hours/2026-10-27-design.md` (revision 2) at the
owner's request: "critically analyze it based on adoption". Approach B (rebuild
the whole distribution) is the owner's choice; this review does not reopen the
end state, only how it reaches users.

## System audit

- Open change in review: 166 files, +42.7k / -3.6k lines against `qa-prod`,
  not merged. 106 commits in 30 days, 39 of them review/fix/repair/harden.
- No TODOS.md. No prior CEO plans for this project.

## New evidence (web, 2026-10-27; community sources, numbers disputed)

- Claude Code caps the skill listing at roughly 1-2% of the context window;
  past the cap, descriptions are shortened or dropped, least-used first, and
  overlapping descriptions make skills indistinguishable. A 311-skill install
  overflows it. This is concrete support for forward-deployed selection.
- Vercel's skills.sh / `npx skills add` is the de-facto cross-agent installer
  (40+ agents, project scope, v1.7.0 on 2026-09-28).

## Adoption risks (inversion: why would this fail?)

1. Nothing outside the owner's machine for 3-4 months under B as written.
2. Curator trust: why trust this packager over the 300k-star originals?
3. Downstream-of-everything: always behind, broken by upstream changes,
   possible maintainer friction.
4. Users already have packs installed; any loss of their local edits on
   upgrade ends adoption.
5. The strongest moat (signed locked tests) is the heaviest first-run step;
   in the lighter sign-off modes the anti-cheat guarantee does not hold.
6. **The forward-deployed selection is itself a prompt** (the host agent
   follows instructions). The "just prompts" objection lands on the core
   feature. Defensible parts must be deterministic: capability metadata,
   per-capability evaluation scores, install manifest, and a check that
   validates the agent's pick (fits the listing budget, no colliding
   triggers, required capabilities present). Validation, not inference, so
   consistent with North star 2.
7. Install channel: a bash bootstrap is friction; developers already use
   `npx skills add` and plugin marketplaces.
8. Process as proxy: the project's own ceremony outweighs user-facing output.
9. Building B on top of an unmerged 42k-line change compounds risk.

## Options put to the owner

A full rebuild then benchmark (as chosen); B the same end state staged so
every stage ships publicly and must pass an adoption gate (recommended); C lead
with a free "harness check-up" (what's installed, what's invisible over the
listing budget, what collides) as the wedge, then rebuild.
