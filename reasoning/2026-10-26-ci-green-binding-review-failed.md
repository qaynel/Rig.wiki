---
date: 2026-10-26
source: review
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: superseded
supersedes: 2026-10-26-ci-gate-active-0358.md
tags: review, interdependency
summary: Final full gate passed on 29ee1f73, but the required binding Luna review rejected a major path-safety finding in phase-state writes.
---

The required non-interim binding review was run after the final full gate passed
with exit code 0 on unchanged candidate `29ee1f73617a4e6fa84aa8284178e98bb45c016e`.
The wrapper returned `verdict: fail` with one major correctness finding at
`rig/catalog/baseline/preflight.js:124-148`: early phase transitions write
`.rig/run.json` without `containedPath`; an escaping `.rig` symlink can redirect
the write, and the predictable non-exclusive temporary file can be a symlink.
The phase-safety tests do not cover either attack. No source edits or review
retry were performed. The release sequence pauses for a scoped fix and a new
full gate and binding receipt on resulting bytes.
