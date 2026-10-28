---
date: 2026-10-27
source: intent owner
topics: what-rig-is
decisions:
status: current
supersedes:
tags: product-direction, snapshot, union, maintenance, critique
summary: Owner pegs phase 1 to a 2026-10-27 snapshot of the best harnesses, merges each capability as the de-duplicated union of upstream features, defers maintenance automation, takes only significant upstream releases for cohesion, and asks for critical analysis instead of more product planning.
---

# CEO review — owner on pegging, union and maintenance (2026-10-27)

Context: CEO review D3 asked how forked harnesses stay current. Previous answer:
[benchmark loop and phasing](2026-10-27-ceo-review-benchmark-loop-phasing-owner.md).
Running log: [session log](../specs/office-hours/2026-10-27-session-log.md).

Owner's answer, verbatim:

> Yeah I think we can do a bot which pulls in the latest and then pulls in this. That is a maintenance issue. We can deal with that later.
>
> Once we have done that we'll peg it to October 27, 2026. Once we have pegged it then we can just figure out how we automate the maintenance. I might have a bot which updates it and then raises a pull request but that takes a lot of tokens. I might only want releases which are actually significant and not just any maintenance sort of release because we want cohesion.
>
> Let's say 10 people would market 10 different skills, say research, PR review skills, right? Then we take the entire union of all of those things without duplication and just ship it out so that it's holistic without losing out on features. Say for a PR review there's always an intersection but there's also something which is missing in the intersection. We'll take the union. That's the maintenance issue so we'll deal with that later.
>
> We'll peg a date and then we'll do that for everything. What I want is the overall idea: stop coming up with a product plan and just critically analyze whether we are on the right track or not. If you keep on agreeing with me then there's no point in having this conversation.

## Agent reading at time of filing

- Phase 1 is a snapshot pegged to 2026-10-27. Maintenance automation (update
  bot) is deferred; later updates take only significant upstream releases.
- Per capability, ship the de-duplicated union of upstream features rather
  than one winner. This refines "best of each" in North star 31.
- The owner ends the section-by-section review and asks for a blunt verdict on
  whether the direction is right. The critique is in the session log, turn 13.
