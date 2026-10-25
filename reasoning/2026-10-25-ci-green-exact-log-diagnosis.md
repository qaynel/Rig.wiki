---
date: 2026-10-25
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: superseded
supersedes:
tags: interdependency
summary: All three current OS jobs fail on absent ignored contract wiki; Docker also downloads an obsolete source archive. Luna repair and owner release handoff are in progress.
---

At 2026-10-25 15:12 UTC, exact-head f675117669d4a79fdfbfac942438f29144bdb619 PR 159 was inspected. PR run 40204774377 and push run 40204771816 share that head (PR job github.sha uses its merge commit). The first failure on Ubuntu, macOS and Windows is PT-017 ENOENT reading wiki/specs/ai-sdlc-harness. The new hosted throwaway-key mechanism is wired; the ignored contract wiki input is missing before it can sign. Docker job 121203283101 additionally fails PT-068 and PT-077 with archive has no rig-archive.json, because its public v6.0.0 source archive predates the new self-contained format.

Hypotheses ranked from the initial timing: shared missing setup/input; missing owner key; platform portability; archive input/format. Raw logs confirm missing wiki across OSes, rule out a platform-specific defect and identify obsolete archive inputs in Docker. Old notes that hosted PT-017 can never pass no longer describe the signed current test mechanism branch. No frozen test or signature was edited.

Luna acceptance worker owns workflow wiki-input repair and non-frozen runner regression coverage. Luna archive worker verified helper suites 7/7 and built-byte PT-068/PT-077 2/2, and is preparing a concrete owner-authenticated new-release handoff. Existing release tag points to ea46b9d; do not attach current candidate bytes to that old release. Next: reproduce from a clean checkout with restored wiki, integrate minimal changes, review, full local gate before push, and inspect exact-head hosted jobs. Release authentication remains owner-only.
