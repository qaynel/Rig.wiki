---
date: 2026-10-26
source: agent
topics: the-overhaul
decisions:
status: historical
tags: review, remediation
summary: Protected-test filename omission is reproduced and corrected with 10 passing checks; wiki/reviewer and archive fixes are being independently tightened before closure.
---

The new filename regression failed because release_v2.test.js disappeared from programmeProtectedFiles. Discovery now captures all explicitly referenced proving-test paths, validates safe basenames, and refuses traversal rather than silently omitting it. The focused signer/discovery suite passes 10/10 without touching the signed oracle.

Workers returned preliminary wiki/reviewer and archive changes. Integration review identified missing closure proof: NUL content must not bypass wiki scanning, and the actual publisher must be shown to refuse before commit/push. The archive review's three-file trust issue belongs to baseline portability.installArchive, not only install.sh; the worker is correcting that boundary and testing self-consistent forged archives. Preliminary worker claims are not marked resolved.

The mutable evidence-store finding crosses a frozen report-only readiness contract. Binding evidence bytes into existing owner release signatures is safe hardening; changing readiness/publication semantics requires an owner amendment and remains unresolved. Root is implementing catalogue matrix coverage and embedding cache checks while investigating upstream licence provenance.
