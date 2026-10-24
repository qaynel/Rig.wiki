---
date: 2026-10-24
status: current
topics: agent-working-conventions
summary: The project wiki is local and on the GitHub Wiki tab; git tracks only the Gate 1 oracle.
---

Owner direction: stop shipping wiki markdown through the code repository. Same
shape as origin/qa-prod — gitignore `wiki/` except the six Gate 1 oracle files
the prod pin reads from the candidate commit, restore the rest at test time
with `scripts/ensure-wiki.js`, and keep the living copy on the GitHub Wiki tab.

Local pages remain on disk. New reasoning, specs, and hubs stay here and are
published to the Wiki tab; they are not part of ordinary commits.
