---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
status: current
summary: Full gate intentionally stopped for concrete release-handoff projection defect; live acceptance83/88 retains two known contract conflicts and three environment gaps.
---

The unchanged live acceptance lane returned83/88, exit1: two protected tests still require acknowledgement publication and remain honest contract failures; three environment criteria require enrolled owner authentication and actual public release bytes. These are recorded unchanged at .context/pr159-live-acceptance-result.json. The latest isolated proposal again reached88/89 with only the owner-key environment gap. The guarded handoff review then exposed a real production usability defect: the handoff projects the existing canonical trust root into .rig/trust, but strict committed-source validation rejects that required derived file. The worker is adding a narrowly verified deterministic projection exception (only exact tracked canonical root bytes), preserving the same sole trust root. Because source must change, the full npm gate was intentionally stopped and its log renamed superseded; termination-induced failures are not claimed as regressions or evidence. The final gate will restart once on repaired frozen bytes. The local handoff is also being adapted to verify local provenance before any GitHub write, and its unprivileged tests will run. No binding attempt/signature/publication occurred.
