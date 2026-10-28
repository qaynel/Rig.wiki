---
date: 2026-10-27
source: agent
topics: review-receipts, gate1-signing
decisions:
status: superseded
supersedes:
tags: verification
summary: Reviewer re-verification of PR159 against exact head; 15 of 20 filed findings fixed in current bytes, 3 owner-amendment, 1 low open; QA eligibility met, advisory lane still fails PT-046/PT-072.
---

# PR159 QA-prod verdict after remediation

Owner statement: "All tests have cleared, we are good for qa prod." Verified
against the exact head `18d374126392dfb92f438366ab6960f4188b88b1`, which equals
the local HEAD and the PR head.

## CI reality

Required entries are green on that head: `test` (11m), `catalogue-tests` 1-5,
`archive`, `gate1-pin`, `descendants-linux/macos/windows`. `verify published
archive (post-publication)` is skipping, as expected before publication.

Not all tests cleared. `AI-SDLC advisory` concludes failure on ubuntu, macos and
windows. The jobs are `continue-on-error` by North star 21, so the top-level run
reports success and `mergeStateStatus` is `UNSTABLE` rather than `BLOCKED`. The
failures are PT-046 and PT-072 on every platform (the frozen contract still
asserts acknowledgement-backed publication, which owner decision 26 forbids and
the code now refuses) plus Windows PT-060 on its unsupported sandbox path.

## Review findings re-verified against current bytes

Fifteen of the twenty filed items are fixed in the working tree:

- B-01 `scripts/publish-wiki.js` now calls `scanStagedSnapshot` as a mandatory
  preflight that refuses on scanner read failure, with no optional binary.
- B-02 `learning.js` replaces the PATH-only Node child with
  `detectSandboxSync`/`runSandboxed`; an unavailable sandbox is a named gap.
- B-03 replay fixtures must pass `sourceFileCovered`, their bytes are compared
  against the candidate snapshot before copying, and `sourceDigest` is rechecked
  after the copy, so a `node_modules` path can no longer be substituted.
- B-04 evidence acceptance runs through `verifyIntegrationBatch`, an
  existing-root signature over repository, SHA, source and evidence bytes.
- M-06 a platform-mode policy may now be escaped by strengthening to
  cryptographic mode under the same root; weakening still refuses.
- M-08 `installArchive` compares the complete trusted byte set, file count and
  reconstructed metadata, not three pinned files.
- M-09 the distilled weights carry a pinned BGE MIT licence source and file, and
  the BERT vocabulary carries its Apache-2.0 notice.
- M-10 the protected-test regex is `[^`]+`, so dotted, underscored and digit
  basenames are discovered.
- N-12 `.gitattributes` marks `embeddings.i8` binary explicitly.
- N-13 `load()` returns the fingerprint cache before re-hashing the assets.
- N-14 the reviewer driver runs `--tools Read,Grep,Glob`, no Bash.
- N-16 the download now requires `vars.RIG_PUBLIC_ARCHIVE_SHA256`, an
  independently configured digest, instead of the archive's own sidecar.
- N-17 the shard denominator derives from `strategy.job-total`.
- I-19 and I-20 were already closed.

Three remain and are owner-only, all carried by the prepared unapplied patch
`.context/pr159-owner-amendment-complete.patch`: M-07 (PT-046 publication
policy), M-11 (`_harness.environmentBound` reporting shape) and N-18 (PT-066 and
PT-077 oracle strength). B-05 stands as designed, since acceptance failures must
never redden repository CI. N-15 is still open and low: `approve-gate1.js`
resolves `ssh-keygen` through PATH.

## Verdict

QA eligibility is met under owner decision 28: feature to `qa-prod` needs
ordinary unprivileged CI, which is green on the exact head. Everything still
open is either an owner signing action or a production-stage proof.

Two items to clear before the merge commit: North stars 29 to 33 are present in
the working `CLAUDE.md` but uncommitted, and `vars.RIG_PUBLIC_ARCHIVE_SHA256`
could not be read with the current token, so the real-download acceptance
criterion stays pending administrator configuration.
