---
date: 2026-10-27
source: intent owner
topics: what-rig-is
decisions:
status: current
supersedes:
tags: product-direction, fork-dont-invent, research-intake, memory, release-cadence
summary: Owner answers CEO D1 with the strategy itself — keep forking the latest open-source harness and research releases (e.g. recursive self-improvement repos), show how each applies to an AI SDLC, ship it in the forward-deployed pack with locked acceptance tests and the best open-source memory; users just install the newest version. No outside users, so no adoption gates.
---

# Office hours / CEO review — owner on continuous research intake (2026-10-27)

Context: CEO review D1 asked how the rebuild should reach users (full rebuild
first / staged with adoption gates / free harness check-up first). Running log:
[session log](../specs/office-hours/2026-10-27-session-log.md). Step 0 critique:
[adoption step 0](2026-10-27-ceo-review-adoption-step0.md).

Owner's answer, verbatim:

> There are no active users apart from me and I can keep on forking whatever is the latest and greatest in research papers and all. Just keep forking that and have that app.
>
> There are research papers for recursive self-intelligence and stuff like that and then they've just put out a GitHub repo. What I can do is take that package into an AI SDLC, show how that applies to an AI SDLC, and do that. Just keep on fooking things because what is important is that you can have a fancy thing, a fancy AI thing, but then how does that apply to an AI SDLC?
>
> It's a pack, right? Say I've read on X about the recursive self-intelligence but then I want to apply that to my workflow. How do I do that? I just get rigged to do that, right? Don't have to do anything. That is my kind of strategy: keep on fooking from whatever's the latest and greatest.
>
> Have that integrated into an AI SDLC and then have the forward-deployed engine, forward-deployed harness. There's the lock-in key of the acceptance criteria so that the agent does not mess with the acceptance criteria. There must be memory and stuff like that so we're just going to get the best memory available in open source and all distributions. That's the entire thing.
>
> Say, for example, if there's another breakthrough in AI harnessing and stuff like that, then I can just go ahead and fork that unless it's proprietary. I can then release it and people can just install the newest version, stuff like that. That should be a thing. I don't know whether it calls for a complete overhaul of the existing product but then yeah, that's that.

## Agent reading at time of filing

- D1 answered by strategy, not a letter: no adoption gates (no outside users to
  gate on); continuous fork-and-release cadence. Closest to option A, but as an
  ongoing loop rather than one rebuild.
- Product sharpened: Rig is the translation layer from "a new AI technique on
  GitHub" to "that technique running in my SDLC". Sources include research
  repos, not only harnesses and skill packs. Proprietary sources are excluded.
- Four fixed parts: AI-SDLC integration of each fork; forward-deployed
  install/re-fit; locked acceptance criteria; best open-source memory (forked,
  not home-grown).
- Users get breakthroughs by upgrading Rig ("get Rigged"), with no work of
  their own.
- Open: whether this needs a complete overhaul. Agent view filed in the session
  log: no, it is an intake pipeline plus swap-able capability slots on top of
  the existing corpus, installer, oracle and memory.
- Critique kept for the review: most research repos are demos; unproven forks
  can make the pack worse, so "best" needs a measured release gate. Locked
  acceptance tests are what make a self-improving loop safe to ship, because
  the loop cannot rewrite its own scoring.
