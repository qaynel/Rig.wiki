---
date: 2026-10-25
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: current
supersedes: 2026-10-25-ci-green-committed-offline-proof
tags: interdependency
summary: Final signed-candidate suite remains active without a failure; fresh offline proof, coherence and reviewer CLI preflight have passed.
---

At 2026-10-25 16:19 UTC, the final npm gate on clean committed candidate 29ee1f73 has reached the CPU-heavy catalogue portion with no reported failure. Its earlier short checks passed. Fresh-clone network-disabled Docker passes 88/88, coherence agrees with 66 live tracker transitions, and the Luna CLI review preflight succeeded. No tracked byte changed after the gate began.

Read-only repository-variable inspection found no RIG_PUBLIC_ARCHIVE_URL value. Before the first candidate push, configure its known 6.0.1 public asset URL so every push/PR attempt targets that same expected release. It will correctly fail download until authenticated publication; no release proof is claimed by configuring a URL. This avoids future retries remaining tied to the obsolete source archive. Actual publication still requires exact-QA eligibility and a fresh owner signature.

Next: await successful full-gate exit, generate the binding review receipt, set the non-secret public URL, push, and inspect exact-head hosted results. Do not bypass any red job or alter the owner-selected public-download source.
