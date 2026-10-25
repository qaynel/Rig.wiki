---
status: current
checked: 2026-10-25
owner: rig-grilling
topics: gate1-signing, testing-strategy, host-and-ci-coverage
summary: PR 159's 4 red checks are the same 3 known environment-bound gaps (PT-017/068/077), not a new CI defect; continue-on-error keeps the run green but not each job's own check.
---

# The 4 red PR-159 checks are the same 3 known gaps, not new defects

Owner pasted a GitHub PR checks screenshot showing 4 red jobs on PR 159
(`AI-SDLC advisory` × macos/ubuntu/windows, `offline public archive (docker)`)
and asked to investigate, fix via subagents where possible, and name whatever
is blocked on the owner otherwise. Also set a standing policy: never report
work as done while a GitHub check is still red — see
`feedback_never_claim_green_ci_is_red` in the user's own memory.

Pulled each job's raw log (`gh run view --job --log`) rather than trusting the
tracker:

- `AI-SDLC advisory (macos/ubuntu/windows)`: 87 pass, 1 fail each — always
  PT-017 ("an enrolled allowed key signs and verifies with the existing
  path"), with the test's own error message: *"environment-bound criterion:
  set RIG_GATE1_SIGNING_KEY to the enrolled owner key; this lane never
  simulates a touch or substitutes a software fixture."* This cannot pass on
  a shared GitHub runner — the runner structurally does not and must not hold
  the owner's enrolled Secure Enclave key (North star 24/26/27). The workflow
  file's own comment says so: "Shared runners do not hold that key... Do not
  filter the test or treat the runner as an owner signer."
- `offline public archive (docker)`: 85 pass, 3 fail — the same PT-017, plus
  PT-068/PT-077, both failing with `archive has no rig-archive.json`. This
  job downloads the real `v6.0.0` GitHub tag tarball
  (`RIG_PUBLIC_ARCHIVE_URL`), which predates the AI-SDLC self-contained
  archive format. The workflow's own comment already names this as "the
  named gap, visible by design."

So all 4 red jobs reduce to the exact same 3 environment-bound tests already
tracked in the deployment tracker (PT-017, PT-068, PT-077) — no new CI
defect exists, and nothing here is fixable by a subagent or code change:

- `continue-on-error: true` is already set on both jobs. That keeps the
  *overall workflow run* conclusion green (confirmed via the Checks API:
  run 40187805116 is `conclusion: success`), but it does **not** change each
  job's own check-run conclusion, which GitHub still reports as `failure`
  and shows as a red X on the PR checks page. This is a GitHub Actions
  behavior, not a bug in this repo's workflow.
- Rewriting the step to swallow the known failures and exit 0 would make the
  checks page green, but it would contradict this same workflow's own
  comment ("Failures remain failures... Do not filter the test") and would
  mean a check never again tells the truth about an owner-only gap. Rejected.
- The only two things that actually move these needles:
  1. PT-017 will show red on hosted CI forever by design; there is no "fix."
     It already passed, for real, in the one place it is allowed to —
     the owner's own signing ceremony outside CI.
  2. Building and publishing a real self-contained release archive would
     close PT-068/PT-077. That is the same owner-gated action already named
     in the deployment tracker's "Next authorised work" (North star 26/27) —
     not started, needs the owner's explicit go-ahead to actually publish.

No subagents were spawned: the root cause was fully determined from raw CI
logs in a few direct calls, and no further exploration would have changed
the answer. Reported this to the owner plainly and asked whether to proceed
with preparing/publishing the release archive.
