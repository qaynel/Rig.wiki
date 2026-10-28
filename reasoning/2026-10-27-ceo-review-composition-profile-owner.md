---
date: 2026-10-27
source: intent owner
topics: what-rig-is, onboarding-flow
decisions:
status: current
supersedes:
tags: product-direction, composition, token-economy, portable-profile, benchmark, lock-and-key
summary: Owner rebuts the critique — Rig composes harnesses by role (gstack ideates, Ponytail minimises code, Superpowers executes with subagents) rather than merging text; the harness's value is making a cheaper model perform like a stronger one; locked tests are a security feature worth key setup; users carry a portable preference profile across projects while per-repo tailoring is discarded; build the coherent final state, then benchmark and fine-tune.
---

# CEO review — owner on composition, token economy and profiles (2026-10-27)

Context: owner's reply to the blunt verdict in the
[session log](../specs/office-hours/2026-10-27-session-log.md), turn 13. The
message arrived with a first draft and a cleaned copy spliced together; the
cleaned copy is quoted below, and the draft's only extra content was the same
text in rougher wording.

Owner's answer, verbatim (cleaned copy):

> So that is where agentic intelligence comes in: we define what we take. For example, G Stack focuses on product development and revolutionary ideas, while Ponytail looks at ways to reduce code. Superpowers wants to utilize subagents. All of these specialize in different things.
>
> What I do is have the biggest ideas, then have a senior dev implement them with subagents so that the least amount of code is written, with the maximum number of subagents, so the context window and all that does not build up. Figure out everything with your Claude Code and your G Stack, then have your Ponytail direct all your superpower subagents. That is the approach.
>
> Instead of a long prompt, it becomes multiple prompts, and it's not just prompts. These harnesses have some code running with them, so we'd apply that as well.
>
> See everything Claude Code might have, this and that and all, but then why does Superpowers also have a lot of stuff? Why does G Stack have a lot of stuff too? Because they deliver something Claude Code might not have, right? Or they might deliver something, but they don't address specific pain points.
>
> We don't have to focus on everything, and we're not techno-purists. We're not willing to fork anything. We're taking everything and putting it into one cohesive system with my intelligence, so that a person using it just needs to install our harness. Then they'll know they are onto the latest and greatest. What is the latest and greatest? They are onto that.
>
> People aren't using frontier models to code up a calculator app, right? The main point is: if you can achieve, say, Opus-level intelligence with a Haiku or a Sonnet model with good harnessing, then that means this. With the same harness you can get, say, Fable-level intelligence from an Opus model, right? That is the point of harnessing.
>
> If the percentage X means you can get more work done from a weaker model, that's what you do. That is where we have the token economy as well, which is very important.
>
> Locked. Coming to your next point, lock tests and all are like a security feature. We need that because, say, they're the most susceptible to this, right? They might say, "Okay, implement this," and the agent implements it, but what it has done is it's actually trying to brainwash the user into thinking it has done the work (when it is actually a cheapskit, has cheaped out, and has shorthanded the developer), and they have no way of checking.
>
> This is a hard problem to address. I mean, how hard is it, right? Set up your key, whatever. On a Mac it's pretty simple. On Linux it must be just sudo or something like that. You set up that key and then you just sign the acceptance tests that come out of your product discovery process.
>
> I think the audience bundle, every harness, all of this was discussed earlier. You look at the bigger picture, right? If you install Rig right now, it bundles everything that is the latest and greatest benchmark. You install it and then your agent has a complete understanding of what the project is. It has very specific tools for the project so it can hit the ground running.
>
> You can have a profile of your habits and preferences, stuff like that. You have a profile so that when you install Dracula on another system, you can import that profile. You know how in VS Code you change your project but the VS Code hotkeys and settings remain the same? It's the same with your agentic harnesses.
>
> There are certain things that are static, but your preferences are not. For example, you might not like the G-stack approach of evaporating the ocean and doing a lot of things. You tweak that, so you now have a portable profile.
>
> Why would you want UI superpowers or frontend superpowers if you're working on backend integration? Why would you want logging for your frontend or similar features? That's a rough example, but you get the idea: tailor your harness to your specific situation. You delete everything so you can start fresh when you move on. It's like tailoring a harness to a repository, with customization transferable from one project to another. All of this is handled for you. You just need to do a few minimal manual steps to move from one place to another.
>
> That intern-to-senior-engineer transition is where the benchmarking comes in. We have a coherent idea and we implement it completely. We develop that coherent idea, then we implement the final state, benchmark it, and fine-tune it. That's how I'm thinking of proceeding.

## Agent reading at time of filing

- "Union" means composition by role, not merged prompt text: each harness keeps
  its specialty (gstack thinks and plans, Ponytail constrains code, Superpowers
  executes through subagents), and Rig's own contribution is the orchestration
  that assigns roles. Prompts and the harnesses' code both come along.
- "Not willing to fork anything" read as: not purist about source-level forks;
  take what works. Ambiguous; not re-asked.
- Value metric: a cheaper model with Rig performs like a stronger model
  without it (token economy). The benchmark measures this uplift.
- Locked tests are a security feature against an agent claiming work it did not
  do; key setup is acceptable friction.
- Portable profile: personal preferences travel across projects; per-repository
  tailoring is discarded when the user moves on.
- Sequencing: build the coherent final state completely, then benchmark and
  fine-tune.
