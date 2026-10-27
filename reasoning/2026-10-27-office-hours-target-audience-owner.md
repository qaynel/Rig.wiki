---
date: 2026-10-27
source: intent owner
topics: what-rig-is
decisions:
status: current
supersedes:
tags: product-direction, audience, benchmark
summary: Owner names Rig's 90-day audience as independent builders (idea-rich, coding-light, PM-like; college hackathon peers first) and asks for a benchmark against existing harnesses as the starting proof.
---

# Office hours — owner answer on audience and proof (2026-10-27)

Context: office-hours session on the brief "Design a forward-deployed AI harness
for organisational SDLC" plus an external product audit of Rig. Asked who the
harness is for in the next 90 days. Running session log:
[office-hours session log](../specs/office-hours/2026-10-27-session-log.md).

Owner's answer, verbatim:

> And keep track of this conversation in a Markdown file
> I think it is for a lot of people who are like me, who want to develop real good-level code but not produce vibe-coded slop. If the intent is clear then the code is production level. If the intent is not clear it's production level but it doesn't do much. That is what it should help people with: the vibe coding process.
>
> Someone like me: I'm full of ideas but I'm not really strong on coding fundamentals, infrastructure, or stuff like that. I'm like a product manager: I know what the customer wants but I'm not really sure how to implement it or how to deliver it. That would be the biggest target audience.
>
> Further on I think people who will be using it also would be professionals who have just gotten a Claude Code subscription or some subscription like that. They don't want the agent to just produce slop, not keep memory and stuff like that, and just be supercharged with whatever is the latest and greatest. Have strong fundamentals.
>
> Also the difference: a normal agent, vanilla, without a harness or the default harness, would be like an intern who just knows syntax and stuff like that. With the harness he automatically becomes a senior developer. It starts reducing code rather than increasing it, gives architecture-level details, and gives pointers on delivery and stuff like that.
>
> That is within the next 90 days, I'd say: independent developers, because that is who I'm reaching out to, people in my college who are participating in hackathons or have their own projects. I am trying to market to them. Again these people are a bit untrustworthy because they are not trusting it. I think they've not reached the state where they start using it but those are the people I'd want to market to.
>
> I think benchmarking against other projects should be good. I've given you a bunch of open concerns that an external auditor had for my project. I think trying to get a good benchmark against the current things would be a good starting point.

## Agent reading at time of filing

- 90-day audience: independent builders. Primary: idea-rich, coding-light,
  PM-minded people (college hackathon and side-project peers). Secondary:
  professionals newly on a coding-agent subscription who want fundamentals,
  memory and current best practice instead of slop.
- Claimed difference: vanilla agent = syntax-level intern; Rig = senior engineer
  who reduces code, gives architecture and delivery guidance.
- Stage: no outside users yet; the target group has not started using it and
  does not yet trust it.
- Requested first proof: benchmark against existing harnesses, using the
  auditor's concerns as the agenda.
- Open tension flagged for the session: hackathon builders optimise for speed,
  while Rig's current flow includes heavy release ceremony (signed contracts,
  frozen tests). Whether that ceremony is visible to this audience is unresolved.
