---
date: 2026-10-24
source: agent
topics: host-and-ci-coverage, graft-mechanics, the-overhaul
decisions:
status: current
supersedes:
tags: rejected, cleanup
summary: Host discovery directories are tracked functional adapters; moving them under .break would disable integrations, and no active alert-card artifact exists.
---

The requested cleanup proposed deleting every host-specific directory and moving
its contents below `.break/`, while preserving all functionality. The repository
inventory shows that every candidate directory is tracked. Tests and runtime
registries consume their fixed vendor paths for native skill discovery, rules,
commands, MCP configuration, plugins, or CI. They are thin generated projections
and adapters over the central corpus, not independent authoring authorities.

Moving them would make the relevant hosts stop discovering Rig and would fail the
existing portability contract. The preservation constraint therefore wins: no
host directory was moved or deleted, and `.break/` was not created. The projection
checker reports 38 reproducible generated files with no corpus twin, and the
focused projection, command, MCP-adapter, and context-aware onboarding tests pass
78/78.

A repository-wide filename and content search found no active alert-card artifact
or configuration. The similarly named draft-card file under ignored upstream
research is not loaded by Rig, so deleting it would be unrelated data loss. No
alert-card file was removed.

The candidate is not ready for QA promotion: it is five commits ahead of
`origin/qa-prod` and has a dirty working tree. The ordered release policy still
requires a clean committed candidate, one full test run on the final bytes, a
fresh exact-byte review receipt, required PR checks, then automated health and
real-download clean-install evidence on the exact QA commit before production.
