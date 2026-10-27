---
date: 2026-10-27
source: agent
topics: review-receipts, gate1-signing
decisions:
status: current
supersedes:
tags: verification
summary: Exact-head advisory proves Linux replay fixed; three optional real-scanner cases now pass; production owner boundaries unchanged.
---

Fresh PR run40501173044 source HEAD18d374126392dfb92f438366ab6960f4188b88b1 evaluated synthetic merge7245464f078655cc03efd0af8970aff767d4eb65 against qa-prod baseea46b9dcb9a679bf8fcbbadcd46bd751eaa21d4f. Linux sandbox setup and real PT060 assertions pass. Linux/macOS86/88 retain PT046/PT072 frozen-policy conflicts. Windows85/88 additionally retains PT060 as a failure; its unsupported sandbox diagnostic is only proposed in the owner amendment. Every platform advisory job failed; the aggregate workflow success is not a passing acceptance gate. Public-download job correctly skipped.

Official pinned Gitleaks8.30.1 archive checksum and extracted binary identity were verified by Luna; real global-journal suite11/11, zero skips, exact exit0. This separately closes the three optional scanner skips from the earlier full local log; original log counts remain unchanged. Process cleanup passes on all three hosted platforms; Linux Xvfb assertion really ran. Five catalogue shards passed. Full ordinary hosted jobs remain active.

Exact HEAD archive digest is e52993a802aa228089407cb9306e134c36fe028f7cd68e60c75636e494117da6 across2294 files, independently recomputed from Git blobs/modes. Concurrent owner prose remains outside HEAD. Next: collect final full-job exit and Linux parent-death test proof, finish current reviewer packet, publish wiki. No frozen edit, signing, binding attempt or release write occurred.
