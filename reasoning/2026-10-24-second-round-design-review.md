---
date: 2026-10-24
source: agent
topics: ai-sdlc-harness, the-two-gates, onboarding-flow, corpus-migration
status: current
summary: Full planning and evidence audit for the owner's six second-round decisions; identifies exact code paths, required oracle amendments, and the four owner choices that gate implementation.
---

# Second-round design review — 2026-10-24

Planning and audit session triggered by owner decisions in
`.context/attachments/owner-decisions-20261024/`. Boundaries: no protected
edits, no commits, no signing. Outputs only.

## 1. Executive assessment

### What is correct in the proposals

- **RP-02 / no silent downgrade** — the `signed_by` shortcut in
  `release-evidence.js:193` is correctly guarded by
  `if (fs.existsSync(trustRootPath))`: it only fires when no trust root is
  deployed. The risk is real but scoped: name-only `publish()` succeeds in a
  fresh checkout. That is the source of PT-046's "manufactured proof."
- **RP-06 / path traversal accepted** — `containedPath` fix is correct and
  committed (`35633344`). Verification tests are needed (see §5).
- **RP-07 / real red-green evidence** — `learning.js:106–109` has a confirmed
  simulation path: when no `input` field is present on any case, it sets
  `caught = fails_before` directly. PT-060 exercises this path. This is
  synthetic evidence masquerading as a real replay result.
- **RP-13 / one corpus** — `check-rule-copies.js` already enforces this: 38
  generated files, no corpus twin. The host-specific directories (`.agents/`,
  `.claude/`, `.cursor/`, `.windsurf/`, etc.) are deterministic projection
  shims, not independent authored corpora. The corpus goal is already met at the
  source level.

### What needs qualification

- **RP-04 / separate-session same-model review** — `review-loop.js:108–109`
  rejects only `reviewer === ledger.author` (string equality). Different strings
  pass regardless of model/session identity. This provides the claimed guarantee
  (no author self-certification) at the labelled assurance level. The label must
  say "procedural separation" not "cryptographically independent identity."
  No amendment is needed for the claim if we correctly re-label; an amendment is
  needed if PT requires stronger proof.
- **RP-11 / PT-017 hardware** — PT-017 already skips rather than simulates when
  `RIG_GATE1_HARDWARE_KEY` is absent and labels this correctly
  (`environmentBound(...)` message). The amendment narrows to: relax the key
  algorithm from `sk-ssh-ed25519@openssh.com`-only to "any key whose signing
  ceremony requires a real human action (FIDO2, Secure Enclave/Touch ID,
  gated sudo)." The skip-when-no-hardware behaviour is already correct.

### What is incorrect in the proposals

- **RP-13/RP-14 calling host dirs "duplicate authored policy"** — they are not.
  `check-rule-copies.js` proves 38 deterministic projections with no authored
  twins. Deletion of generated files is safe only if the generator re-creates
  them on every install; the corpus already does this. The migration proof is
  verification, not remediation.

---

## 2. Current state vs target state

| Area | Current | Target | Gap |
|------|---------|--------|-----|
| Signing — no-key path | `signed_by` string accepted; `publish()` succeeds with name only | `publish()` in no-key state must refuse OR produce clearly labelled local-only artifact that never reaches a real release gate | PT-046, PT-072 amendments; code change in `release-evidence.js` |
| Signing — key path | Cryptographic verify enforced correctly | Same | None |
| Reviewer | String inequality check (`reviewer !== author`) | Procedural separation, correctly labelled; optional stronger proof | Re-label only; or amend if PT claims more |
| Learning / fails_before | Simulation path: `caught = fails_before` when no `input` | Simulation path removed from production; real executable before/check/input required | PT-060 amendment; learning.js `else if` branch removal or isolation |
| PT-017 hardware | FIDO2 ed25519 only; skips absent env | Accept any human-action-gated key; skip absent env | PT-017 amendment; allowedAlgorithms list |
| PT-068/077 offline | Skip when `RIG_PUBLIC_ARCHIVE` absent | Real archive download in isolated container | New CI lane; new/amended tests |
| Catalogue suite | 690+ subtests; timeout unverifiable locally | Sharded CI; merge receipts; any timeout is blocked | CI config; sharding plan |
| Corpus / host dirs | 38 projections confirmed identical; no twin | Same, with automated parity test | Parity test (new); no deletion |
| Path traversal | Fixed (`containedPath` in run-journal.js) | Verified by negative tests | 3 new tests (§5) |

---

## 3. Conflicts and amendments requiring owner authorisation

All five are in the existing oracle-amendment request
(`wiki/specs/ai-sdlc-harness/22-oracle-amendment-request.md`). This section
adds precision.

### PT-046 and PT-072 (signed_by shortcut passes publication)

**Conflict:** tests assert `published: true` when
`authorization: { signed_by: 'gate1-owner' }` and no trust root file exists.
Owner's decision: name-only approval is never labelled as cryptographic and
must never produce a published artifact that the release gate honours.

**Minimal amendment options (owner must choose — see §8):**
- Option A: `publish()` returns `published: false` with reason
  `"no trust root enrolled; run setup to enroll an owner key before publishing"`
  when no key is present. PT-046/072 positive fixture becomes a setup-key →
  publish round trip.
- Option B: `publish()` in no-key state produces an artifact labelled
  `"local-only"` that the public release gate unconditionally rejects. PT-046/072
  positive fixture asserts the artifact exists but is rejected by the public gate.

### PT-060 (fails_before simulation passes learning proof)

**Conflict:** learning.js `else if` branch at line 106 sets
`caught = fails_before` directly from stored booleans when no `input` field
exists. PT-060 supplies no executable candidate or inputs; it passes via this
path. Owner's decision: synthetic evidence cannot pass a product proof.

**Amendment:** Remove the `else if` simulation branch from production code.
PT-060 must supply `before`, `check`, and `input` on each case. Historical
boolean-only fixtures become a unit-test-only harness (if useful) that is
never called from the product path. The simulation branch, if kept at all,
moves to a test helper file with a lint or grep guard preventing it being
imported from non-test code.

### PT-017 (FIDO-only algorithm)

**Conflict:** PT-017 requires `sk-ssh-ed25519@openssh.com` specifically.
Owner's decision: any key requiring a real human action qualifies (Secure
Enclave, Touch ID, hardware FIDO). The property being tested is
"agent cannot sign without human presence," not "FIDO2 is the only mechanism."

**Amendment:** Replace the `HARDWARE_TYPE` constant check with a test that
the signing key's type is on an explicitly allowed list
(`sk-ssh-ed25519@openssh.com`, `sk-ecdsa-sha2-nistp256@openssh.com`,
`ecdsa-sha2-nistp256` when Touch ID / Secure Enclave backed, plus anything
the owner adds to a documented allow-list in the corpus). Keep the
`environmentBound` skip for absent hardware. Add the Touch ID / Secure Enclave
path as a named gap with setup guidance.

### PT-030 (worker ownership reclaim with self-asserted flags)

**Conflict:** PT-030 allows reclaim when the caller asserts
`owner_exited: true` and `no_pending_writes: true` while the reserving
process may still be alive. Owner's decision: require a genuinely exited
process and verified unchanged files.

**Amendment:** Replace the fixture with a real exited worker PID and a
`/proc/<pid>/status` (Linux) / `kill -0` (macOS) check that the process is
gone, plus a content hash of owned files before/after. Keep negative cases for
live owner, unknown PID, changed files, unresolved effects, self-asserted exit.

---

## 4. Onboarding interview and profile schema

The forward-deployed onboarding agent runs once per repository. It must ask
only questions whose answers affect what gets installed. All answers are stored
in `.rig/onboarding-receipt.json` (signed by the owner once assurance is
configured).

### Questions to ask (mandatory — no skipping)

1. **Signing mode** — "Do you have a hardware-backed signing key (FIDO2 token,
   Secure Enclave Mac, or similar) you can use right now, or would you prefer
   to configure signing later?"
   - "I have hardware" → enroll; record `signing_mode: "hardware-key"`.
   - "Configure later" → record `signing_mode: "pending"`;
     `publish()` refuses; receipt states this explicitly.
   - Never infer from a missing trust root that the user consented to name-only
     signing.

2. **Review mode** — "For code review, should Rig use a fresh isolated session
   of the same model (procedural separation), or do you have a separately
   enrolled reviewer principal?"
   - "Same model, fresh session" → record `review_mode: "procedural"`.
   - "Separate principal" → record reviewer identity; require independent
     enrollment step.
   - Never claim same-model session separation proves independent identity.

3. **Offline capability** (only if the repo will use memory/kit features) —
   "Do you want offline meaning-based memory search? This requires a ~40MB
   local model download."
   - Yes/no. Not asked if the repo already has an equivalent.

4. **Archive URL** (only if PT-068/077 offline tests enabled) — provide
   `RIG_PUBLIC_ARCHIVE` or confirm network access is acceptable for CI.

### Consent record schema (`.rig/onboarding-receipt.json`)

```json
{
  "rig_version": "...",
  "enrolled_at": "ISO-8601",
  "signing_mode": "hardware-key | pending | software-key",
  "signing_key_fingerprint": "SHA256:... | null",
  "review_mode": "procedural | independent-principal",
  "reviewer_identity": "string | null",
  "offline_memory": true | false,
  "archive_url": "https://... | null",
  "owner_acknowledged": true
}
```

Choices are **persistent and reversible only through an authorised migration**:
the owner re-runs the onboarding agent or calls `rig migrate-signing-mode`.
A missing or unsigned receipt means the mode is `pending`; no release gate is
passed.

---

## 5. Executable proving-test strategy

### RP-06 path traversal verification (no amendment needed — implementation only)

Three new tests in a non-frozen file (e.g. `tests/path-safety.test.js`):

1. `containedPath(repo, '../../../etc/passwd')` — must throw.
2. `containedPath(repo, '/absolute/path')` — must throw.
3. `containedPath(repo, 'a/b/../../c')` — must resolve to `<repo>/c` without
   throwing (legitimate nested path).

All three run without privileged access or network.

### RP-07/RP-08 real learning proof

After PT-060 amendment: each learning test case must supply:
- `before`: path to a source file that represents the pre-fix state.
- `check`: path to the proposed fix.
- `input`: array of case objects with deterministic inputs.

The test runner executes `before(input)` and `check(input)` in a sandboxed
`spawnSync` and records actual boolean outcomes. Fixture files live in
`tests/fixtures/learning/` and are checked in. The test asserts
`before` returns a failing result and `check` returns a passing one for each
positive case.

### RP-11 PT-017 hardware lane

Keep the existing `environmentBound` skip when `RIG_GATE1_HARDWARE_KEY` is
absent. Add a CI step in `.github/workflows/test.yml` for a macOS
`macos-latest` runner that sets `RIG_GATE1_HARDWARE_KEY` to a Secure Enclave
key generated for the CI principal (not the owner's personal key). This is
"real human action" in the CI context because the runner must present an
enrolled identity. Document FIDO2 USB as an alternative with a named setup
guide but never require it by default.

### RP-09/RP-12 Linux container + offline archive (PT-068, PT-077)

New CI job `test-offline` in `.github/workflows/test.yml`:

```yaml
test-offline:
  runs-on: ubuntu-latest
  container:
    image: node:20-alpine
    options: --network none   # no outbound network after setup
  steps:
    - uses: actions/checkout@v4
    - name: Pre-stage archive
      run: |
        # Download archive while network is available, verify SHA256
        curl -fL "$RIG_PUBLIC_ARCHIVE" -o /tmp/rig-archive.tar.gz
        echo "$EXPECTED_DIGEST  /tmp/rig-archive.tar.gz" | sha256sum -c
    - name: Run offline tests
      env:
        RIG_PUBLIC_ARCHIVE: file:///tmp/rig-archive.tar.gz
        RIG_OFFLINE: "1"
      run: node --test tests/ai-sdlc/public-release.test.js
```

Tests assert: download uses the local file URI; no outbound connection is made;
install succeeds; capability check passes.

### RP-15 catalogue suite sharding

Split `tests/catalogue-all-services.test.js` into N parallel CI jobs using
Node's built-in `--shard N/M` flag (Node 22+) or a manual index partition.
Each shard runs on `ubuntu-latest`. A merge step collects TAP output and
fails the build if any shard does not produce `# pass` or times out.

---

## 6. Canonical corpus inventory and migration

`check-rule-copies.js` output: **38 generated files, no corpus twin, 8 rule invariants present.**

### Host directory inventory

| Directory | Content | Status |
|-----------|---------|--------|
| `.agents/skills/` | 10 skill SKILL.md files | Generated shims — identical to `.claude/skills/`; confirmed by diff |
| `.agents/rules/rig.md` | 103-line Rig rule | Generated — identical to `.windsurf/rules/rig.md` |
| `.agents/workflows/` | 6 workflow files | Generated — corpus source unknown; verify |
| `.claude/skills/` | 10 skill SKILL.md files | Generated — canonical |
| `.cursor/rules/rig.mdc` | MDC format Rig rule | Generated adapter (MDC format required by Cursor); keep |
| `.windsurf/rules/rig.md` | 103-line Rig rule | Generated — identical to `.agents/rules/rig.md` |
| `.codex/config.toml` | Codex config | Generated adapter; keep |
| `.devin/config.json` | Devin config | Generated adapter; keep |
| `.kiro/settings/` | Kiro settings | Generated adapter; keep |
| `.kiro/steering/` | Kiro steering docs | Generated — inspect for duplicate authored content |
| `.opencode/command/` | OpenCode commands | Generated adapter; keep |
| `.opencode/plugins/` | Plugin config | Generated adapter; keep |
| `.github/` | CI workflows | **Not a Rig projection** — serves CI; do not touch |
| `.vscode/` | Editor config | **Not a Rig projection** — do not touch |

### Migration proof (no deletion needed)

Since `check-rule-copies.js` already confirms no authored twin exists, the
"migration" is a verification step, not a remediation:

1. Run `node scripts/check-rule-copies.js` — must pass.
2. Run fresh install of each supported host in isolation; diff effective rules
   against corpus.
3. Add a parity test that imports the corpus canonical rules, imports each
   generated shim, and asserts structural equivalence (same sections, same
   activation globs, no added content).

No file deletion is required or safe to do blindly. If a host shim is found
to contain authored content not in the corpus, that content is reviewed and
either merged into the corpus or removed from the shim — never silently deleted.

---

## 7. Dependency-ordered implementation plan

Gate: all preparation tasks (A) may proceed without owner signing. Gate 1
amendments (B) require owner re-sign. Implementation (C) is unblocked after
sign. CI/infra (D) is parallel.

### A — Preparation (no oracle required)

| # | Task | Files | Verifier |
|---|------|-------|---------|
| A1 | Add 3 path traversal negative tests | `tests/path-safety.test.js` (new) | `node --test tests/path-safety.test.js` |
| A2 | Add corpus parity test | `tests/corpus-parity.test.js` (new) | `npm test` |
| A3 | Re-label reviewer assurance in `review-loop.js` docstring/comments | `rig/catalog/baseline/review-loop.js` | `npm test` |
| A4 | Design learning fixture format; add `tests/fixtures/learning/` scaffold | fixtures only, no code change | manual review |
| A5 | Draft PT-017 allowed-algorithms list in corpus constants | `rig/corpus/constants.js` or inline | grep check |

### B — Oracle amendments (owner must sign)

| # | What to amend | Status in 22-oracle-amendment-request.md |
|---|--------------|------------------------------------------|
| B1 | PT-046: replace name-only positive with real-key round trip | Proposed — pending owner choice (Option A or B, §3) |
| B2 | PT-072: same as B1 | Proposed |
| B3 | PT-060: require executable before/check/input; remove simulation path | Proposed |
| B4 | PT-017: relax algorithm to human-action-gated allow-list | Proposed |
| B5 | PT-030: require real exited PID and file hash | Proposed |

### C — Implementation (after B signs)

| # | Task | Files | Verifier |
|---|------|-------|---------|
| C1 | Implement no-key-path refusal (or local-only label) in `release-evidence.js` | `rig/catalog/baseline/release-evidence.js` | PT-046, PT-072 |
| C2 | Remove `else if` simulation branch from `learning.js`; add real fixture runner | `learning.js`, `tests/fixtures/learning/` | PT-060 |
| C3 | Expand `hardware-signing.js` allowed-algorithms | `rig/catalog/baseline/hardware-signing.js` | PT-017 |
| C4 | Fix PT-030 fixture: real exited worker, content hash | test fixture only | PT-030 |

### D — CI / infra (parallel, no oracle needed)

| # | Task |
|---|------|
| D1 | Add `test-offline` job to `.github/workflows/test.yml` (§5 RP-09/12) |
| D2 | Add catalogue sharding (§5 RP-15) |
| D3 | Add macOS runner for PT-017 Secure Enclave lane (§5 RP-11) |

---

## 8. Owner decisions required

These are the only genuine choices that gate implementation. Everything else
is derivable.

### Decision 1 — No-key publish behaviour (gates B1, B2, C1)

When no trust root is enrolled:

- **Option A:** `publish()` hard-refuses with
  `"no trust root enrolled; enroll an owner key before publishing."` This is
  the highest-assurance default. Downside: existing repos with no key cannot
  use the publish path at all until they enroll.
- **Option B:** `publish()` produces a clearly labelled `"local-only"` artifact
  that the public release gate unconditionally rejects. Allows local use of the
  publish workflow before a key is enrolled. Downside: more code surface, risk
  of confusion if the label is lost.

**Recommendation: Option A.** Simpler, less surface, honest. The onboarding
receipt records `signing_mode: "pending"` and the user knows they need to enroll.

### Decision 2 — Assurance label for same-model separate-session review (gates A3, PT review)

- **Option A:** Label it "procedural separation" — no changes to review-loop.js
  logic, only the comment/doc label. The existing string-inequality check is
  correct for this guarantee.
- **Option B:** Require a short session ID (UUID or hash) as the reviewer string
  rather than a free-form name; still the same model but the receipt proves
  context isolation by session ID. Small code change; slightly stronger
  traceability.

**Recommendation: Option A** for now — add a structured session ID in the
next review round when there is evidence this matters operationally.

### Decision 3 — Simulation path in learning.js (gates B3, C2)

- **Option A:** Remove the `else if` simulation branch entirely. Historical
  fixtures with no `input` field become invalid and must be upgraded.
- **Option B:** Move the simulation branch to a clearly named test-helper
  module (`tests/helpers/learning-simulation.js`) with a comment and lint rule
  preventing import from production paths.

**Recommendation: Option A.** The simulation branch exists only because PT-060
needed it; once PT-060 is amended it has no use. Keeping it risks re-activating
the manufactured-proof path.

### Decision 4 — Catalogue sharding budget (gates D2)

How many CI shards and what runner count? 690+ subtests. Options:
- 5 shards × `ubuntu-latest` — ~3 min each, no extra cost on GitHub Actions.
- 3 shards × `ubuntu-latest` — ~5 min each.

**Recommendation: 5 shards.** Keeps individual shard under 5 minutes, uses
free tier runners.

---

## Next step

File a brief response to the owner with Decision 1–4 (§8) as the only GO/NO-GO
items. Preparation tasks A1–A5 and infrastructure tasks D1–D3 can begin
immediately without owner input.
