---
date: 2026-10-25
source: agent
topics: distribution-and-release, testing-strategy
decisions:
status: current
supersedes:
tags: interdependency
summary: Exact-head Windows advisory exposed CRLF byte drift and native backslash manifest/diff paths; four-file uncommitted repair is under verification.
---

# PR 159 Windows advisory root causes

At 2026-10-25 08:21 UTC, both push and pull-request catalogue shard 5 runs on `6636ac3f655eb0ba98a9bd6fa1d9eb617a7e8114` had passed. The required main tests were still running. The advisory archive job passed, but the Windows AI-SDLC lane had 15 failures. PT-017 and PT-046 are the known owner-key and protected-fixture gaps. Additional Windows failures included tokenizer size mismatch in PT-078, generated oracle manifest backslashes in PT-015/016/019/015b/015d/015e, archive projection mismatch in PT-068/077, reviewer diff path mismatch in PT-034, and downstream memory/upgrade failures. The real-download Docker lane still failed PT-068/077 on the published v6.0.0 source archive without `rig-archive.json`. Full exact-head advisory logs are in `.context/pr159-advisory-6636ac3f.log`.

An isolated local clone with `core.autocrlf=true` reproduced checkout byte drift: `vocab.txt` was 249218 bytes while `model.json` pins 219690, with CRLF present and thousands of tracked text files marked modified. The source repository had no `.gitattributes`. A proposed uncommitted repair adds `* text=auto eol=lf`, normalizes `programmeProtectedFiles` paths to slash form before writing signed test manifests, and normalizes reviewer diff paths before asking Git for a diff. No signed oracle or protected acceptance file changed; both Gate 1 status commands still verify under `gate1-owner`.

In flight: focused cross-platform checks, full local repository gate, and independent review of this additional diff. Next: commit and push only after the local gate passes; inspect required checks and Windows advisory on the new exact head. Do not claim Linux/macOS E2E dispatch, which was denied by HTTP 403, or published archive proof from the CI artifact.
