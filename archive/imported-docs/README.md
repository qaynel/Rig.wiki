# Imported documentation

These pages used to live in the git repository and showed up as markdown in code pull requests. They now live only in the local wiki. Publish this tree to the GitHub Wiki tab with `node scripts/publish-wiki.js`.

## What moved

- `superpowers/` — agent plans that were `docs/superpowers/`. The retirement map is `superpowers/README.md`.
- `pr-review-harness-tasklist.md` — the old review-harness task list.
- `advanced/` — internal CI notes (`ci-floor.md`, `dev-ci-red-status.md`, `mece-review.md`).
- `open-source/` — the open-source quality standard, guide coverage, ingestion protocol, and controls. These are agent instructions, not the product catalogue.

## What stayed in git

Root community pages (`README.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md`, `CHANGELOG.md`) and the user guides under `docs/` (`install.md`, `troubleshooting.md`, `architecture.md`, `vision.md`, `agent-portability.md`, `platform-native.md`, `advanced/operator.md`). The Gate 1 oracle under `wiki/gate1/` stays in git so the production pin can read it. Host instruction copies are generated from `rig/corpus/` and stay in git so a fresh checkout knows how to restore this wiki.
