---
date: 2026-10-26
source: agent
topics: the-overhaul
decisions:
status: historical
tags: review, remediation
summary: Eight review items have focused passing evidence; remaining active work is replay/evidence/signoff, licence provenance, owner questionnaire and final integration.
---

At 08:12 UTC the resolution tracker records focused evidence for proving-test filename coverage, mandatory wiki secret preflight, read-only reviewer tools, complete shard partitions, complete archive binding, independent public-download digest validation, binary embedding attributes and embedding cache efficiency. These are code corrections, not production/public-release certification.

The embedding performance regression initially had a macOS /var versus /private/var instrumentation mismatch; resolving the real temp path made it correctly red with twelve repeated reads. The cache correction then passed with zero reads while existing same-length corruption and known-vector tests stayed green. File metadata (including ctime) changes invalidate the verified immutable buffers; a bounded in-process vector cache is warmed by index and reused by recall. Stored vector files are not an authority.

Upstream primary sources confirm potion's immutable revision, its base-model configuration and matching vocabulary digest. BGE's vocabulary is byte-identical to the Apache-2.0 BERT vocabulary and potion's is a subset. The shipped int8 weights were reproduced byte-for-byte from the pinned upstream safetensors using Float64 scale computation and Math.round semantics; using a rounded float32 scale or numpy banker's rounding does not reproduce all bytes. Licence files and this provenance are being added, rather than merely asserting every asset is MIT.

Next: complete remaining worker repairs and independently review their boundaries; finish the owner-only questionnaire without reopening settled product decisions; integrate focused suites, preserve both oracle signatures and run the full npm gate on final bytes.
