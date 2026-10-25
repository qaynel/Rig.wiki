# PT-046 protected fixture amendment candidate — 2026-10-25

Status: prepared for owner decision; no protected byte changed or signed.

At PR 159 head `0bbe1c26`, PT-046 fails on macOS and GitHub Actions because
its two passing-evidence loops record `review` and `security` but omit
`independent-review` and `scenario-coherence`. The latter two are explicit
requirements of signed R071/PT-071 and the current public-release readiness
policy. `release.publish()` correctly refuses the final acknowledgement case:
`missing or failing evidence: independent-review, scenario-coherence`.

The exact proposed change is two identical fixture-list replacements in
`tests/ai-sdlc/release.test.js`:

```diff
-  for (const kind of ['health', 'clean-install', 'review', 'security']) {
+  for (const kind of ['health', 'clean-install', 'security', 'independent-review', 'scenario-coherence']) {
```

Apply this once in the first PT-046 setup and once after sign-off selection.
Keep the assertion that readiness alone cannot publish, the typed-name
refusal, the forged-flags refusal and the lower-assurance label unchanged. No
production policy change is proposed. The replacement records exactly the
evidence classes PT-071 requires before the positive publication fixture.

After owner approval, the owner or a specifically authorised amendment agent
applies the two protected changes and the owner runs the existing AI-SDLC
signer. A first `node scripts/approve-gate1.js lock --programme ai-sdlc` run
prints the exact digest confirmation required; the owner verifies that delta
and reruns with `--confirm-digest-delta <printed-digest>` using the enrolled
Gate 1 key and its human prompt. Then rerun both programme status checks and
the focused PT-046/PT-071 tests. Never store the key, signature material or an
approval receipt in the repository.

PT-017 is separate: it requires the owner to provide and use the enrolled key
in a supported local signing environment. Shared CI runners cannot prove a
human prompt and must continue to report this as an environment-bound gap.
