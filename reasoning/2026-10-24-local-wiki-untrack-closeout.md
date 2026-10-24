---
date: 2026-10-24
source: agent
topics: wiki, distribution
decisions:
status: current
summary: The agent wiki and stray internal docs stay on disk and off the code pull request; publish-wiki.js updates the GitHub Wiki tab.
---

The branch was renamed to `vaibhav-kodiyan/ai-sdlc-harness`. Merging `origin/qa-prod` kept the Gate 1 oracle in git and left every other wiki page gitignored on disk, including the AI-SDLC specs. Stray agent plans, internal CI notes, and the open-source instruction bundle moved under `wiki/archive/imported-docs/`. User-facing root pages and the install, troubleshooting, architecture, vision, portability, and operator guides stayed in the repository. `node scripts/build-wiki-index.js` regenerates the status and reasoning indexes. `node scripts/publish-wiki.js` pushes the local wiki to the GitHub Wiki tab; a workflow on this repository cannot see gitignored pages, so CI only restores the last published snapshot with `scripts/ensure-wiki.js` and then rebuilds the generated indexes.
