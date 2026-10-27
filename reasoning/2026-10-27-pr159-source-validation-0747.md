---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
status: current
summary: Source-repo commit validation reports uninstalled semantic-index gap; no policy weakened, generated output moved outside candidate and frozen digest restored.
---

The canonical GitHub remote was verified read-only: old qaynel/Rig-v0.1 and current qaynel/Rig both resolve to repository id1301760494. Local origin now uses the canonical Rig URL; branch and remote commit are unchanged. The optional installed-repository validate-commit CLI was exercised and refused because this source checkout has no installed .rig/context-index.json or its semantic relationship review. It passed sanitation, exact-copy and secrets. The CLI generated only .rig/policy/control-evidence.json; parent moved this output to .context/pr159-validation-output and removed the newly empty directories, restoring the exact frozen2294-file digest. No policy/control or key approval was altered. The source repository authority explicitly defines npm test as its full CI gate; an absent installed-repository adaptation is recorded as a coverage gap, not retroactively imposed as a production-style prerequisite on this source checkout. Before committing/pushing the requested feature remediation, parent will check the exact staged snapshot for secrets and changed harness directives, plus the full source gate. The full npm remains CPU-active in catalogue with no logged failure. Next: gate exit, staged verification, feature-branch update and final reviewer/postscript/wiki publication.
