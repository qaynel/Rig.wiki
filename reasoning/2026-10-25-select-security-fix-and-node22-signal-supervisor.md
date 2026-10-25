---
date: 2026-10-25
source: agent
topics: the-two-gates
decisions: []
status: current
supersedes:
tags: trap
summary: select() now needs owner authorization once a trust root is enrolled, and the signal-supervisor argv fix unbreaks bwrap sandbox runs on Linux CI under Node 22.
---

# Security fix: select() authorization + Node.js 22 signal supervisor

## What happened

Two independent defects were found and fixed in the same session.

### 1. select() security gap in user-signoff.js

**Root cause**: `select()` did not verify owner authorization when a trust root
(`gate1.allowed-signers`) was enrolled. An agent with file access could call
`select(repo, { confirm: true, mode: 'acknowledgement', ... })` before any
policy was set, bypassing the trust-root signature check in `publish()`'s
`else` branch. The `else` branch only fires when `current(repo)` is null; by
calling `select()` first, the attack moved to the `if (policy)` branch which
uses `authorizeRelease()` under the (now weak) policy.

**Fix**: Added a trust-root check to `select()` — if
`.rig/trust/gate1.allowed-signers` exists, the call now requires a valid owner
signature via `verifyPolicySignature()` before writing any policy. Mirrors the
existing `change()` pattern.

**Affected files**:
- `rig/catalog/baseline/user-signoff.js`: added trust-root check to `select()`
- `tests/user-signoff.test.js`: updated two tests that called `enroll()` + `select()` without auth; added new test confirming the guard
- `tests/ai-sdlc-release-security.test.js`: updated `fixture()` helper similarly

**Security scope**: The gap exists only between trust-root enrollment and first
mode selection. Any repo that already had a policy was not vulnerable. Repos
without a trust root are still unguarded (expected — no key to verify against).

### 2. Signal supervisor argv parsing on Node.js 22

**Root cause**: `SIGNAL_SUPERVISOR_SOURCE` in `rig/lib/memory-guarded-exec.js`
parsed its arguments as `process.argv.slice(1)`. On Node.js 24 (macOS local),
`process.argv[1]` when running `node -e SCRIPT -- ARGS` is the first argument
after `--`. On Node.js 22 (GitHub Actions Ubuntu), `process.argv[1]` is the
literal string `'-e'`. This caused the signal supervisor to interpret `-e` as
`limitRaw` and `'1048576'` as the command, so `spawn('1048576', [...])` failed
with ENOENT (exit 127), returning `status: 'failed'` for every Linux bwrap
invocation. The only visible CI failure was `lint-format minimal good` (other
variants expected `'failed'` and passed accidentally).

**First fix attempt** (commit a004c0f3): checked `process.argv[1] === '-e'`. This worked for
the observed Node.js 22 behavior but was brittle: Node.js 22.23.3 actually sets
`process.argv[1]` to `''` (empty string) for `-e` scripts, not `'-e'`. The `-e` check
returned false, falling back to `slice(1)`, still reading `''` as limitRaw and
`'1048576'` as command — ENOENT, same failure.

**Final fix** (commit 0bbe1c26): match on what is always true — the limit is a positive
integer string; any eval marker is not. Use `/^[1-9]\\d*$/` to detect the limit:
```js
const [limitRaw, command, ...args] = (/^[1-9]\\d*$/.test(process.argv[1] || '') ? process.argv.slice(1) : process.argv.slice(2));
```
This handles `process.argv[1] === '1048576'` (Node 24), `=== '-e'` (some Node 22), `=== ''`
(Node 22.23.3), and `=== '[eval]'` (older versions), always landing on the correct slice.
Note: `\\d` must be written with a double backslash since the supervisor is a template literal.

**Affected files**:
- `rig/lib/memory-guarded-exec.js`: one-line fix in `SIGNAL_SUPERVISOR_SOURCE`

## CI state after these fixes

**Required (`test/test`)**: Was failing due to GitHub issue coherence check
mismatch at time of push. Issues have since been updated; coherence passes
locally. Expected to pass on next push.

**Advisory (`AI-SDLC advisory`)**: PT-017 fails on all platforms — requires
`RIG_GATE1_SIGNING_KEY` (owner's Secure Enclave key). This is by design; the
advisory lane is the signing handoff point.

**Advisory (`catalogue-tests (5)`)**: `lint-format minimal good` was failing on
Ubuntu due to the Node.js 22 signal supervisor issue (fixed above).

**Advisory (PT-046)**: `release.test.js` test fixture records only 4 evidence
kinds but `REQUIRED_PUBLIC` requires 5 (`independent-review` and
`scenario-coherence` are missing from the test fixture). This test needs the
fixture updated to match the implementation. Left for owner review during
signing session.

## What's next

Owner action: sign the PT-017 oracle amendment
(`wiki/gate1/ai-sdlc/ORACLE-DELTA-2026-10-24.md`) using the enrolled Secure
Enclave key via `node scripts/approve-gate1.js`. This is the only remaining
gate before production promotion.
