---
date: 2026-10-25
source: agent
topics: distribution-and-release, testing-strategy
decisions:
status: current
supersedes:
tags: interdependency
summary: PR 159 repair commit 6636ac3f was pushed; required hosted checks run on that SHA, and exact-SHA macOS clean install passed while workflow dispatch lacked permission.
---

# PR 159 pushed CI and clean install

At 2026-10-25 08:15 UTC, the nine-file repair diff was committed as `6636ac3f655eb0ba98a9bd6fa1d9eb617a7e8114` and pushed to the existing PR 159 branch targeting `qa-prod`; GitHub confirmed that exact PR head. The published local wiki snapshot is GitHub Wiki commit `3ac2089`. The worktree is clean. The staged diff passed Rig commit-validation sanitation, exact-copy, and secrets controls; its semantic-drift control reported missing `.rig/context-index.json` because this source checkout has no installed-repository context index. The generated evidence was retained at `.context/pr159-commit-validation.json`; no index or fabricated semantic review was committed.

The PR triggered both push and pull-request workflow runs on the same SHA. Gate 1 pin and Linux/macOS/Windows descendant checks passed at the first poll; both main `test` runs and catalogue shards remained in progress. An exact-SHA public source download and clean-install E2E on macOS arm64 exited 0 for fresh and existing repositories, including install, MCP, a named service check, and uninstall preserving pre-existing bytes. Evidence is `.context/pr159-clean-install-e2e.json`; the locally built self-contained archive SHA256 is `972f10530aa84e3d848809526b3e6ce056eadeef256899a859a9a34d8eaf0e16`.

Attempting to dispatch the Linux/macOS clean-install workflow on the same SHA returned HTTP 403 `Resource not accessible by integration`; no workflow run was created. This is a permission boundary, not a passing Linux E2E result. Next: inspect the required tests and catalogue shard 5 on the pushed SHA; if they fail, use their exact logs for a focused repair. After CI, complete the release-readiness record and name owner-only blockers without merging or publishing.
