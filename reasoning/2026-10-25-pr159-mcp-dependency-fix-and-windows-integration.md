---
date: 2026-10-25
source: agent
topics: distribution-and-release, testing-strategy
decisions:
status: current
supersedes:
tags: interdependency
summary: Recovered and verified the interrupted MCP dependency remediation (zod 3→4, body-parser, fast-uri), integrated it with the already-reviewed Windows path/CRLF fix, and committed both to PR 159 after a green full local gate.
---

# PR 159 — MCP dependency fix recovered and integrated with the Windows fix

At session start the working tree already held three uncommitted, previously
reviewed edits (`.gitattributes`, `scripts/approve-gate1.js`,
`rig/catalog/baseline/review-loop.js`) plus an isolated checkout at
`.context/pr159-dep-fix` with a candidate `zod` bump. Confirmed PR 159 is open
against `qa-prod` at `6636ac3f655eb0ba98a9bd6fa1d9eb617a7e8114`, matching
`IMPLEMENTATION-STATUS.md` and the prior `2026-10-25-pr159-windows-advisory-root-causes.md`
trace; both Gate 1 contracts verified under `gate1-owner` before any change.

`npm audit` on `rig-mcp` showed three real vulnerabilities: zod <4.6.6 (high,
unbounded collection memory exhaustion, fix requires the 3→4 major bump),
body-parser 2.0.0–2.3.0 (high, DoS via trailing compressed bytes), fast-uri
3.0.0–3.1.8 (moderate, scheme/host confusion, four advisories). Bumped `zod` to
`^4.6.7` in `rig-mcp/package.json`, ran a clean `npm install` (resolved
`@modelcontextprotocol/sdk` to 1.32.1 within the existing `^1.26.0` range),
then `npm audit fix` for the transitive body-parser/fast-uri bumps. Result: 0
vulnerabilities, versions zod 4.6.7, sdk 1.32.1, body-parser 2.4.0, fast-uri
3.1.9 — matching the versions named in the handoff.

Checked zod 3→4 compatibility directly rather than trusting a clean audit: the
only zod APIs `rig-mcp/index.js` uses are `z.record(z.any())`, `z.enum(...).optional()`,
`z.number().int().optional()`, and `z.string().nullable()`. Smoke-tested all
four against the installed zod 4.6.7 package — unchanged behavior. The MCP
SDK's own `peerDependencies` already accept `zod: "^3.25 || ^4.0"`. The
`rig-mcp` test suite (6/6, including the stdio integration test that exercises
the server end-to-end) passed with the new dependency tree.

Copied the identical `package.json`/`package-lock.json` into
`rig/mcp-runtime` (the installed runtime mirror; `scripts/check-rule-copies.js`
requires byte parity) and verified: clean install there too, 0 vulnerabilities,
and `check-rule-copies.js` passes.

Independently re-verified the already-reviewed Windows diff rather than
re-deriving it: `.gitattributes` applies `text=auto eol=lf`, confirmed via
`git check-attr` on the pinned tokenizer asset
(`rig/catalog/baseline/assets/potion-base-2m/vocab.txt`, 219,690 bytes, the
exact size the prior trace pinned). The path-normalization edits in
`review-loop.js` and `approve-gate1.js` are both output-boundary conversions
(`path.sep` → `/`) with no change to containment or protected-file logic,
matching the standing independent review at
`.context/pr159-windows-independent-review.md` (no defect found).

Ran the full local `npm test` gate once, after combining the dependency fix
with the Windows fix: exit 0, main Node suite 1445/1440/0/5 (unchanged from
the first repair commit), `rig-mcp` 6/6. Log saved at
`.context/pr159-npm-test-deps-windows-final.log`. No signed oracle or
acceptance file changed; both Gate 1 contracts still verify.

Left untouched, correctly out of scope for this diff: the PT-046 protected
fixture amendment (`wiki/specs/ai-sdlc-harness/24-pr159-pt046-amendment-request.md`,
still awaiting owner sign-off), PT-017 (requires the owner's enrolled key, not
reproducible on a shared runner), and the PT-068/PT-077 published-archive gap
(the public v6.0.0 tarball predates the self-contained archive format; no new
release was cut).

Committed and pushed both fixes together as one engineering diff. Next: watch
the triggered GitHub Actions run on the new head, specifically the Windows
AI-SDLC advisory lane (PT-015/016/019/034/078 family) and the MCP job, since a
hosted Windows runner is the only environment that can prove the CRLF/path fix
and local macOS passes cannot substitute for it.
