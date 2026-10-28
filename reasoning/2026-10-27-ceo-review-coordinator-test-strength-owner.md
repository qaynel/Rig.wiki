---
date: 2026-10-27
source: intent owner
topics: what-rig-is
decisions:
status: current
supersedes:
tags: product-direction, coordinator, subagents, test-strength, benchmark-baseline
summary: Owner states Rig is the single harness that coordinates the best of every top harness; per repository it adds or removes pieces rather than downloading more files; lightweight subagents do bounded tasks and report back; the harness must assert test strength against standards; benchmark the current prod release as a baseline and every release after it.
---

# CEO review — owner on the coordinator, test strength and baseline (2026-10-27)

Context: reply to the four held objections in the
[session log](../specs/office-hours/2026-10-27-session-log.md), turn 14.

Owner's answer, verbatim:

> See that was just an example but then you carry this forward to all the top harnesses and you'd eventually find a union of the best of each. Claude has that sort of intelligence but ideally as you have said, you don't want several disjointed harnesses. You'd just want one single harness which coordinates everything, which completes everything. You don't want several disjointed harnesses, you just want one thing which does the job, right? That's what this rig is attempting to do.
>
> Now what you'd say is that you'd implement a rig and instead of, say, downloading another Markdown file, it would add or subtract whatever it is and then fine-tailor the harness to whatever the repository requires. Subagents would be easier, right? Instead of the same one big model hallucinating and then burning all the tokens, it would just spin up a small lightweight subagent, get that task done, and get the report instead of the same big model hallucinating everything.
>
> The test itself needs to be strong and the strongness of the test needs to be asserted in the harness. Tests need to attend to certain standards and also we'll have to build up that sort of context in the harnessing itself. We'll get a baseline on how hard it is to benchmark this project, right? We'll keep a baseline to the current product on prod and then on each successive release we'll benchmark and we'll check how it works out.

## Agent reading at time of filing

- Rig is one coordinating harness; the conflict rules between upstream
  harnesses are Rig's own layer (consistent with North star 30: Rig's code is
  what no upstream provides).
- Tailoring adds or removes pieces per repository instead of piling on files.
- Subagents run as small, lightweight models on bounded tasks and report back,
  which is how the token economy is meant to work.
- Test strength is asserted by the harness against written standards before
  signing.
- Benchmark baseline is the current prod release; every later release is
  benchmarked against it.
