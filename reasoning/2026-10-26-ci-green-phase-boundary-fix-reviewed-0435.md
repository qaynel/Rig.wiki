---
date: 2026-10-26
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: current
supersedes: 2026-10-26-ci-green-phase-boundary-fix-0432.md
tags: correctness, verification, release
summary: Independent review of the phase-boundary fix is green; a fresh full gate remains required.
---

The final diff remains limited to `rig/catalog/baseline/preflight.js`,
`tests/ai-sdlc-phase-safety.test.js`, and the 6.0.1 changelog entry. The
post-rename regression now injects failure only for a directory fd in
`fs.fsyncSync`, after the real rename, and asserts exact persisted bytes,
`durability: 'uncertain'`, and a warning. The before-rename regression keeps
the original phase; exact repeats return ordinary success. Archive independently
reviewed the diff with no issue. Focused phase-safety and signed preflight tests
pass 15/15; Gate 1 verifies 16 files and 95 acceptance cases. The editable
technical spec describes the uncertainty boundary. Commit these final bytes,
then run a fresh caffeinated full `npm test`; the binding-review cap is still
exhausted and any third binding attempt requires owner approval.
