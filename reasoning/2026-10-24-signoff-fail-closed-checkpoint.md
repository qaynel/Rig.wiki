---
date: 2026-10-24
source: agent
topics: onboarding-flow, delivery-plan
decisions:
status: current
supersedes:
tags: security, testing
summary: Platform sign-off now fails closed pending a verified adapter; focused sign-off tests pass and AT-P4 passes on stable files.
---

Review found that platform sign-off minted a local receipt without performing
platform authorization. The interim implementation keeps the choice visible
but refuses its approval path until an adapter is implemented and verified.
The owner was offered a choice of this behavior or a fresh lower-assurance
sudo prompt; no answer was received before this safe, reversible interim step.
Focused sign-off and release-security tests pass, 17/17. The isolated AT-P4
case and its whole file pass on stable files, 1/1 and 74/74 respectively.
The full `npm test` must still be repeated on frozen candidate bytes.
