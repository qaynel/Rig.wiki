---
date: 2026-10-24
source: agent
topics: ai-sdlc-harness, the-two-gates, onboarding-flow, corpus-migration
status: current
summary: Complete roadmap and implementation planning package covering setup flow, corpus migration, acceptance criteria, test cases, and implementation-agent handoff. Produced from owner decisions in .context/attachments/owner-decisions-20261024.
---

# Roadmap and Implementation Planning Package — 2026-10-24

Produced from owner decisions in `.context/attachments/owner-decisions-20261024`.
Planning only. No code changes, no commits, no signing.

---

## 1. Brainstorming

**Core tension:** Rig has been built as if weaker assurance (name-only signing,
string-equality reviewer check, synthetic learning evidence) is a temporary
scaffold. The owner decisions confirm it is not acceptable product behaviour;
the scaffold must become a permanent refusal wall, not a silent fallback.

**Five design pressures identified:**

1. *Token-free determinism.* The "no setup" refusal must fire before any model
   invocation — a guard at the entry point of every protected function, not a
   policy injected by a prompt.
2. *Honest label propagation.* Every assurance claim (signed, reviewed,
   learned, published) carries a mode tag from enrollment time that cannot be
   silently upgraded. A procedural-separation review is labelled so on every
   downstream artifact.
3. *One trust root, no exceptions.* Gate 1 key is the only signing key. All
   release, review, and onboarding receipts verify against it. No separate
   policy-key, no trust-on-first-use.
4. *Generated adapters ≠ authored corpus.* The `.codex`, `.claude`, `.kiro`
   (collectively referenced as `codecs.claude.kilo` in the planning context)
   and all other host-specific directories are deterministic projections of the
   canonical corpus at `.rig/`. Nothing authored lives there; anything that does
   is a defect.
5. *Amendment before implementation.* Oracle-frozen tests (PT-017, PT-030,
   PT-046, PT-060, PT-072) conflict with the owner decisions. All five must be
   amended under the existing trust root before any production code is changed
   to match them.

**What this plan is not:**
- Not a feature addition — it removes false proofs and replaces them with
  real ones.
- Not a host migration — the host adapter directories are already projections;
  the migration is the parity test that proves they stay that way.
- Not an oracle expansion — the amendments narrow obligations
  (relax FIDO-only, remove simulation path), not add new ones.

---

## 2. Implementation Plan

Ordered by dependency. Responsible party noted on each item.

### Phase 0 — User pre-conditions (User, before anything else)

See §6 for the checklist. No implementation agent starts until every item
in §6 is checked.

### Phase A — Preparation (Implementation Agent, no oracle required)

| # | Action | Deliverable |
|---|--------|-------------|
| A1 | Add three path traversal tests to `tests/path-safety.test.js` | New test file |
| A2 | Add corpus parity test to `tests/corpus-parity.test.js` | New test file |
| A3 | Re-label reviewer assurance comment in `review-loop.js` to "procedural separation" | Code comment change |
| A4 | Scaffold `tests/fixtures/learning/` with documented format | Fixture files |
| A5 | Add `ALLOWED_SIGNING_ALGORITHMS` constant to hardware signing constants | Constant definition |

### Phase B — Oracle amendments (User signs; Implementation Agent prepares the delta)

| # | Test to amend | Nature of change |
|---|---------------|-----------------|
| B1 | PT-046 | Remove name-only positive fixture; replace with hard-refuse assertion |
| B2 | PT-072 | Same as B1 |
| B3 | PT-060 | Require executable before/check/input; assert simulation path is rejected |
| B4 | PT-017 | Relax `sk-ssh-ed25519@openssh.com` to `ALLOWED_SIGNING_ALGORITHMS` list |
| B5 | PT-030 | Replace self-asserted flags with real exited-PID + file-hash fixture |

**Owner signs** the prepared delta using the existing trust root before Phase C.

### Phase C — Production code changes (Implementation Agent, after B signs)

| # | Action | File |
|---|--------|------|
| C1 | `publish()` hard-refuses when no trust root enrolled | `rig/catalog/baseline/release-evidence.js` |
| C2 | Remove `else if` simulation branch from `evaluate()` | `rig/catalog/baseline/learning.js` |
| C3 | Enforce `ALLOWED_SIGNING_ALGORITHMS` in hardware signing verify | `rig/catalog/baseline/hardware-signing.js` |
| C4 | Replace PT-030 fixture with real exited-worker + content hash | Test fixture (non-frozen) |

### Phase D — CI / infrastructure (Implementation Agent, parallel with C)

| # | Action |
|---|--------|
| D1 | Add `test-offline` Docker job to `.github/workflows/test.yml` |
| D2 | Add catalogue test sharding (5 × `ubuntu-latest`) |
| D3 | Add macOS `macos-latest` runner step for PT-017 Secure Enclave lane |

### Phase E — Parity and migration verification (Implementation Agent, after C and D)

| # | Action |
|---|--------|
| E1 | Run `node scripts/check-rule-copies.js` — must pass with 38 generated files |
| E2 | Run `tests/corpus-parity.test.js` on each supported host |
| E3 | Run full `npm test` gate green |
| E4 | Confirm `codecs.claude.kilo` (`.codex`, `.claude`, `.kiro`) directories contain no authored content |

---

## 3. Setup Decision Flow

This logic runs at the entry point of every protected operation
(`publish`, `sign`, `promote`). It is deterministic code — no model
inference, no token consumption.

```
SETUP DECISION FLOW

on: any call to publish() / sign() / promote()

1. Read .rig/trust/gate1.allowed-signers
   ├── EXISTS?
   │   ├── YES → ENROLLED MODE
   │   │         Verify signature against key
   │   │         ├── VALID → proceed
   │   │         └── INVALID → REFUSE: "owner authorization did not verify"
   │   │
   │   └── NO  → PENDING MODE
   │             ├── Does onboarding-receipt.json exist?
   │             │   ├── YES, signing_mode = "hardware-key" → REFUSE:
   │             │   │   "trust root expected but missing; re-run setup"
   │             │   ├── YES, signing_mode = "pending" → REFUSE:
   │             │   │   "no trust root enrolled; enroll an owner key before
   │             │   │    publishing (run: rig setup --signing)"
   │             │   └── NO receipt → REFUSE:
   │             │       "setup incomplete; run rig setup before publishing"
   │             └── (all paths refuse — no token consumed)

HARDWARE KEY PATH (during setup, not during publish):
  Prompt: "Do you have a hardware-backed key available now?"
  ├── YES → enroll; write .rig/trust/gate1.allowed-signers
  │         write onboarding-receipt: { signing_mode: "hardware-key" }
  │         COMPLETE
  └── NO  → write onboarding-receipt: { signing_mode: "pending" }
            INCOMPLETE — publish() will refuse until key is enrolled
            (user may run `rig setup --signing` later)

NORMAL SIGN PATH:
  Software key (passphrase-protected file) is NOT accepted for release gates.
  It is accepted only for local development operations where the human-presence
  requirement is explicitly not claimed.
  write onboarding-receipt: { signing_mode: "software-key" }
  Release gates refuse: "release requires a human-action-gated signing key"
```

**Determinism guarantee:** all branches above return before any model call.
The refusal message is a constant string, never generated.

---

## 4. Procedural Separation (Decision 4)

### What it is

Decision 4 governs how the catalogue test suite (690+ subtests) is parallelised
across CI shards. "Procedural separation" means each shard runs an independent,
isolated subset of the test catalogue with no shared state, no inter-shard
communication, and its own pass/fail verdict. A merge step collects all shard
outputs and issues a single final pass or fail.

### Why it matters

Without shard isolation, a timeout in one test can mask failures in the 680
tests that never ran. Procedural separation ensures every test runs to
completion or its shard explicitly reports the timeout as a failure — never
silently omitted.

### Structure

- **5 shards** on `ubuntu-latest` runners.
- Each shard receives a deterministic index range
  (e.g. `--shard 1/5`, `--shard 2/5`, …).
- Shard timeout: 10 minutes. Any shard that does not complete is a build
  failure, not a skip.
- Merge step: collect TAP output from all five shards. Build fails if any
  shard is missing, timed out, or contains a failing test.

### Separation invariant

Shards share only the read-only source tree. Each shard creates and destroys
its own temp directories. No shard writes to a path another shard reads.

---

## 5. Migration Plan

### What "migration" means here

The host-specific directories (`codecs.claude.kilo` — i.e. `.codex`, `.claude`,
`.kiro`, and the full list: `.agents`, `.cursor`, `.devin`, `.opencode`,
`.windsurf`) are **already deterministic projections** of the canonical corpus
at `rig/corpus/`. `check-rule-copies.js` confirms this: 38 generated files,
no corpus twin.

Migration does not mean deleting and recreating files. It means:
1. Proving the projections are correct (parity test).
2. Ensuring nothing authored ever appears in those directories again (lint guard).
3. Removing any discovered authored twin into the corpus if one is found.

### Items to migrate (if found during parity check)

| Source | Discovered authored twin | Migration target |
|--------|--------------------------|-----------------|
| `codecs.claude.kilo` directories | Any rule, skill, or workflow not generated from `rig/corpus/` | Merge into `rig/corpus/` and regenerate |
| `.kiro/steering/` | Potentially authored steering docs | Inspect; merge into corpus or document as intentional stub |
| Any `.rig/` subdirectory in a committed state | Stale committed install artifact | Delete; only generator output, never committed |

### Migration steps

1. **Inventory** — Run `node scripts/check-rule-copies.js`. Review any
   file it reports as not a known projection.
2. **Audit authored twins** — For any such file: is it policy/skill content
   that belongs in the corpus? If yes, move it; if no, document why it exists.
3. **Add parity test** (`tests/corpus-parity.test.js`) — For each supported
   host, load the generated shim and the corpus source; assert structural
   equivalence (same sections, same activation conditions, no added content).
4. **Add lint guard** — `check-rule-copies.js` already runs in CI; add a
   pre-commit hook that prevents authored content in generated directories.
5. **Verify** — `node scripts/check-rule-copies.js` reports 38 (or updated
   count) generated files; parity test passes on all hosts.

### What is explicitly NOT migrated

- `.github/` — CI workflow files; serve a nonduplicate purpose; do not touch.
- `.vscode/` — editor config; not a Rig projection; do not touch.
- `.git/`, `.gitignore` — repository metadata; do not touch.

---

## 6. User Pre-Implementation Checklist

The implementation agent cannot start Phase B or later until every item below
is checked by the user.

- [ ] **Decide: no-key publish behaviour (Decision 1).** Choose Option A
  (hard refuse when no key enrolled) or Option B (local-only artifact). This
  gates B1, B2, C1. *(Recommendation: Option A.)*

- [ ] **Decide: simulation path in learning.js (Decision 3).** Choose Option A
  (delete `else if` branch) or Option B (move to test helper). This gates B3,
  C2. *(Recommendation: Option A.)*

- [ ] **Decide: catalogue shard count (Decision 4).** Choose 5 shards or 3
  shards. This gates D2. *(Recommendation: 5.)*

- [ ] **Decide: reviewer assurance label (Decision 2).** Confirm Option A
  (re-label as "procedural separation") or Option B (require session UUID).
  This gates A3 and any PT review amendment. *(Recommendation: Option A.)*

- [ ] **Review the prepared oracle delta** (produced by the agent in Phase B
  preparation). Confirm it matches your intent before signing.

- [ ] **Sign the oracle delta** using the existing trust root
  (`rig-implementation-handoff/NEXT-AGENT-INSTRUCTIONS.md` has the exact
  command). No implementation agent edits frozen tests; signing is a human
  action only.

- [ ] **Confirm your signing key is available** for the PT-017 Secure Enclave /
  Touch ID CI lane. If you are using a FIDO2 token, confirm it is enrolled.

- [ ] **Provide `RIG_PUBLIC_ARCHIVE`** URL (or confirm network access) for the
  offline archive CI lane (PT-068, PT-077). The implementation agent cannot
  create the archive; you must supply the URL or a local file path.

---

## 7. Acceptance Criteria

A successful implementation satisfies all of the following. These are
verifiable by automated test, not by inspection.

1. **No-key refusal (C1).** `publish()` called with any `authorization` and
   no `.rig/trust/gate1.allowed-signers` present returns
   `{ published: false }` with a reason that contains "enroll" or "pending".
   No exception thrown. No token consumed.

2. **Key-path verification (existing, must stay green).** `publish()` with a
   valid real signature and an enrolled trust root succeeds and produces a
   published artifact.

3. **Simulation path removed (C2).** Calling `evaluate()` with cases that have
   no `input` field returns `{ gap: "executable before/after checks and case
   inputs are required for replay" }`. The `outcome` field is never `"helped"`
   via the simulation branch.

4. **Real learning proof (C2 + fixtures).** `evaluate()` with correct
   `before`/`check`/`input` fixtures executes both scripts, compares actual
   outputs, and returns `outcome: "helped"` only when `before(input)` returns
   false and `check(input)` returns true for all positive cases.

5. **Hardware key algorithm broadened (C3).** A Secure Enclave / Touch ID key
   type in `ALLOWED_SIGNING_ALGORITHMS` is accepted by hardware signing verify.
   A plaintext passphrase-only key is rejected.

6. **PT-030 real worker (C4).** Worker ownership reclaim fixture uses a real
   exited PID; a live PID is rejected; a changed file hash is rejected.

7. **Path traversal blocked (A1 + existing fix).** `containedPath(repo,
   '../../../etc/passwd')` throws. `containedPath(repo, '/absolute')` throws.
   `containedPath(repo, 'a/b/../../c')` resolves to `<repo>/c`.

8. **Parity preserved (E1–E4).** `check-rule-copies.js` reports ≥38 generated
   files and zero authored twins after all changes.

9. **Full test gate green.** `npm test` passes. No frozen test is red.

10. **No silent downgrade.** Any code path that attempts to use a weaker
    assurance mode without explicit enrollment receipt produces a refusal, not
    a partial result.

---

## 8. Test Cases

### TC-01 — Publish hard-refuses with no trust root (covers AC-1)

```
Setup:   Fresh temp dir with no .rig/trust/gate1.allowed-signers.
         onboarding-receipt.json: { signing_mode: "pending" }
Action:  Call publish(repo, { commit: validDigest, authorization: { signed_by: 'owner' } })
Expect:  { published: false, reason: /enroll|pending/i }
         No file written to .rig/release/published/
         Function returns synchronously (no model call)
```

### TC-02 — Simulation path rejected when no input field present (covers AC-3)

```
Setup:   Learning history with cases: [{ id: "c1", fails_before: true }]
         (no "input" field on any case)
         before = null, check = null
Action:  Call evaluate(repo, candidateId, {})
Expect:  result.gap exists and matches /executable.*required/i
         result.outcome is undefined or "confounded"
         No case in result.replay has caught: true via simulation
```

### TC-03 — Path traversal via ../ rejected (covers AC-7)

```
Setup:   repo = /tmp/test-repo
Action:  containedPath('/tmp/test-repo', '../../../etc/passwd')
Expect:  Throws with message containing "outside" or "path traversal"
```

### TC-04 — Real learning proof executes and records actual outcomes (covers AC-4)

```
Setup:   before.js: module.exports = (x) => x > 0  // wrong: passes negatives
         check.js:  module.exports = (x) => x > 0 && x < 100  // still wrong for negatives
         cases: [{ id: "c1", input: -1, fails_before: false }]
         (fails_before: false = negative case; before must also return false)
Action:  evaluate(repo, id, { before: 'before.js', check: 'check.js' })
Expect:  replay.c1.before === true (before(-1) = false → means before did NOT catch the negative case as failing, 
         so before = false means before passed the case = before(-1) > 0 → false, meaning before FAILS to catch it)
         Actually: before(-1) = false; caught = check(-1) = false
         outcome: "no observed effect" (no positive cases)
Note:    The key assertion is that before and caught are the ACTUAL results of 
         executing the scripts, not hardcoded booleans.
```

### TC-05 — Worker reclaim refused for live PID (covers AC-6, B5)

```
Setup:   Owner worker PID = current process (definitely alive)
         File hash recorded at reservation time
Action:  Attempt reclaim with { owner_pid: process.pid }
Expect:  Refused with reason "owner process is still running"
         No ownership transferred
```

### TC-06 — Parity: generated shim equals corpus source (covers AC-8)

```
Setup:   Read .agents/skills/rig-router/SKILL.md
         Read .claude/skills/rig-router/SKILL.md
         Read rig/corpus/skills/rig-router/SKILL.md (corpus source)
Action:  Diff all three
Expect:  All three are byte-identical
         No file in .agents/ or .claude/ contains content not in corpus
```

### TC-07 — Deterministic refusal before any model call (covers AC-1 + AC-10)

```
Setup:   Stub the model-call path to throw if invoked
         No trust root enrolled
Action:  Call publish() with any authorization
Expect:  Returns { published: false } synchronously
         Stub was never called (no model invocation)
```

---

## 9. Implementation Agent Hand-off

The implementation agent needs the following to start without interrupting the user.

### Artifacts the user must provide

| Artifact | Where to find it | Required for |
|----------|-----------------|-------------|
| Signed oracle delta | Owner runs signer after Phase B preparation | Phase C |
| `RIG_PUBLIC_ARCHIVE` URL or file path | Owner provides | Phase D (offline CI lane) |
| Confirmed decision on Decision 1 | User checklist §6 item 1 | C1, B1, B2 |
| Confirmed decision on Decision 3 | User checklist §6 item 3 | C2, B3 |
| Confirmed decision on Decision 4 (shard count) | User checklist §6 item 3 | D2 |
| Confirmed decision on Decision 2 (review label) | User checklist §6 item 4 | A3 |

### Context the agent must read before starting

1. `wiki/agent-primer.md` — project first source of truth.
2. `wiki/reasoning/2026-10-24-second-round-design-review.md` — full evidence
   audit, current state vs target, and exact code locations.
3. `wiki/reasoning/2026-10-24-implementation-handoff-plan.md` — this document.
4. `wiki/specs/ai-sdlc-harness/22-oracle-amendment-request.md` — exact oracle
   delta text.
5. `rig/corpus/routing.md` — task router.

### What the agent must NOT do

- Edit any frozen acceptance test before the owner signs the oracle delta.
- Interpret a missing trust root as consent to name-only signing.
- Remove `.github/`, `.vscode/`, or any file not confirmed as a generated
  Rig projection.
- Merge the `else if` simulation branch into a test helper without explicit
  confirmation of Decision 3 Option B.
- Generate or commit any key material, secret, or identity claim.

### Phase start conditions

| Phase | Can start when |
|-------|---------------|
| A | Immediately — no user action required |
| B (prep) | Immediately — agent prepares delta for owner review |
| B (sign) | Owner has reviewed and approved the delta |
| C | Owner has signed the oracle delta |
| D | CI credentials for `ubuntu-latest` and `macos-latest` are available; `RIG_PUBLIC_ARCHIVE` provided |
| E | C and D complete and green |

### Verification command sequence

```sh
# After A:
node --test tests/path-safety.test.js
node --test tests/corpus-parity.test.js

# After C:
node --test tests/ai-sdlc/release.test.js
node --test tests/ai-sdlc/learning.test.js
node --test tests/ai-sdlc/hardware-signing.test.js
node --test tests/ai-sdlc/workers.test.js

# After E (full gate — required before push):
npm test
```
