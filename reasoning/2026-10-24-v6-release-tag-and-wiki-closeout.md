---
date: 2026-10-24
source: agent
topics: delivery-plan, distribution-and-release
decisions: []
status: current
supersedes: 2026-10-24-qa-closeout-issue-attachment
tags:
summary: v6.0.0 is tagged and published; GitHub issues are closed; the wiki records the shipped release instead of remaining QA steps.
---

# v6.0.0 tag, GitHub release, and wiki closeout

The owner asked to attach the missing release tag and closeout record so the
GitHub release form and wiki match the already-promoted product. Package
version and README already said 6.0.0; only `v5.0.0` existed as a tag, so
`git clone --branch v6.0.0` and the public archive URL could not resolve.

## What was already true

- `prod` contains the QA closeout via PR #157 (`ebb37eca`).
- GitHub issues are at zero. Delivered work closed as completed. The five
  never-started items (#42, #43, #62, #63, #152) closed as not planned and
  remain on [redesign-backlog.md](../specs/redesign-backlog.md).
- CHANGELOG had a `[6.0.0]` section still titled Unreleased.

## What this closeout adds

- CHANGELOG dates `[6.0.0]` as 2026-10-24.
- Annotated git tag `v6.0.0` and the GitHub release of the same name, so the
  README install command and release form share one tag.
- Wiki board, primer, and overhaul hub updated from "waiting on PR #157 / tag"
  to shipped. This trace is the current checkpoint.

The redesign backlog is the handoff for new work. It is not open v6.0.0 work.
