---
date: 2026-10-26
source: review
topics: ai-sdlc-harness, release-promotion, user-signoff, offline-semantic-search
decisions:
status: current
tags: review
summary: PR 159 (AI-SDLC harness) QA/production review — 15 findings; 4 integrity/secret-leak issues block promotion as specified.
---

# PR 159 review — AI-SDLC harness into qa-prod

Scope reviewed: `git diff origin/qa-prod...vaibhav-kodiyan/ai-sdlc-harness`
(151 files). Focus: end-to-end product safety, security, open-source
compliance. Report-only; nothing changed on the branch.

## Verified state at review time

- GitHub `test` job passes (17m42s) on this head; `offline public archive
  (docker)` **fails** on both runs. That job is `continue-on-error: true`, so
  the PR shows no red.
- Local `node scripts/run-ai-sdlc.js`: 88 tests, 85 pass, 3 fail —
  PT-017 (needs the owner key), PT-068 and PT-077 (need `RIG_PUBLIC_ARCHIVE`).
  The two offline/clean-install criteria pass only when fed the archive the
  same workflow just built; they fail on the real download.
- `rig-mcp` on zod 4.6.7: `npm audit` clean, 6/6 tests pass, server lists both
  tools over stdio. `z.record(z.any())` still accepts one argument in 4.6.7, so
  the major bump is safe here.

## Confirmed by reproduction

1. **Platform sign-off mode is an unrecoverable lockout.** `select()` accepts
   `mode: 'platform'`; every `approve()` then refuses, and `change()` gates on
   `approve()` under the *current* mode — so even a valid Gate 1 signature
   cannot move off it. Only a raw rewrite of
   `.rig/trust/signoff-policy.json` escapes, which the module's own header
   calls a bypass.
2. **Replay/evidence bytes can sit outside `candidate_digest`.**
   `release-evidence.listFiles` skips `.git`, `.context`, `.venv`,
   `node_modules` at root and the mutable `.rig/*` stores, while
   `containedPath` happily resolves `node_modules/check.js`. Rewriting an
   executed replay script there leaves `sourceDigest` unchanged, so
   `learning.promote`'s "unchanged candidate" check does not cover the code
   that produced the evidence.
3. `publish-wiki.js` pushes the whole gitignored `wiki/` tree to the **public**
   GitHub wiki (`qaynel/Rig` is PUBLIC, wiki enabled) with
   `core.hooksPath=` — i.e. the repo's secret guard hook off — and
   `tests/repo-secret-hygiene.test.js` scans only
   `ls-files --cached --others --exclude-standard`, which excludes exactly that
   tree.

## Findings filed

Full numbered findings with acceptance criteria and test specifications were
delivered in the review reply. Severity order: wiki publish secret-leak path;
non-sandboxed replay execution in `learning.js` (whose spawn-guard allowlist
entry asserts "fully sandboxed", which a PATH-only Node child is not);
digest-coverage gap above; unauthenticated evidence stores behind
`workers.accept`/`release-evidence.eligible`; platform-mode lockout;
self-attestation release path vs owner decision 26; self-certifying
real-download digest; archive installer pinning only three files; upstream
model licence provenance (bge-base-en-v1.5, vocab, alibaba/open-code-review
Apache-2.0); implicit binary classification of `embeddings.i8` under
`* text=auto eol=lf`; `[a-z-]+` protected-test regex in `approve-gate1.js`;
per-call 2.3 MB re-hash in `embedding.load()` plus the unused `memory.index()`;
`claude` reviewer driver running Bash with `dontAsk` and no read-only sandbox.
