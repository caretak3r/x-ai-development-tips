# Orchestrator Agents Cause Slop by Over-Specifying Subagent Instructions

**Source:** [https://x.com/NotRyanB/status/2137726798502797427](https://x.com/NotRyanB/status/2137726798502797427)  
**Author:** @NotRyanB  
**Date:** 2026-12-28 (America/New_York)  
**Found in:** likes

## Original Text (excerpt)

> i'm now convinced that this is the primary cause of slop for anyone using an orchestrator agent
>
> i use neon as an orchestrator and every time something particularly sloppy comes up, a separate session root-causes it back to bad instructions by the orchestrator
>
> it gives hyperspecific instructions (that are usually incorrect or misinformed because it didn't investigate deeply enough) instead of just letting the subagent be smart and understand my intent
>
> i started with a block in my agents.md telling it to only pass along my message verbatim and any references (PRs/artifacts/etc), which worked for the first ~5-10 turns but then the orchestrator fell back into its old pattern
>
> then i added a custom context hook that would re-inject a reminder about this ... every 8 turns. this seemed to work for a while, but if even one bad delegation slipped through it would poison the context and it would ignore the rule from then on
>
> finally i started blocking its raw subagent spawn/message operations ... and added a custom tool where it can only pass a reference to one of my messages + a short note that caps at 100 words
>
> but *even then* it would sneak faulty instructions into that short note, so i removed the note field entirely unless it has no message of mine to reference (automated wakes), added paragraph slicing for my messages, and a list of "ref" strings that are validated against a set of types (PR links, diff ranges, filepaths, skill names, etc)
>
> so far so good... this feels like a bit of an antipattern / not bitter-lesson pilled, and one can certainly get by without doing all this (e.g. don't use an orchestrator, or let it spend a bunch of time doing the investigation needed to send valid subagent instructions), but from my experience it feels like a genuine gap in the models rn

It quotes @jjpcodes ([link](https://x.com/jjpcodes/status/2136032185467428892)): "astra 6.3 and opus 5.6 are STILL terrible at micromanaging other agents, and give hyper-specific (bad) orders instead of goal oriented prompts that actually work. i have a skill for this which works well.... but the models never follow the instructions until you yell at them repeatedly too."

## Thread Context

- The author added in a reply ([link](https://x.com/NotRyanB/status/2137771310058987979)) that the problem is smaller when the orchestrator investigates things itself in more detail before delegating.
- The first 50 posts in the conversation were read (more exist).

## Useful Replies

- **@sebvett** ([link](https://x.com/sebvett/status/2137902213527916670)): The orchestrator now points dev and tester subagents at a spec and lets them coordinate with each other; after spawning, the orchestrator only dispatches and merges. They describe the change as "night and day".
- **@Siliconwild** ([link](https://x.com/Siliconwild/status/2137803305850142730)): Goal plus constraints works; step-by-step orders multiply the mistakes.
- **@olorosia** ([link](https://x.com/olorosia/status/2137761657652986094)): Investigation should be its own step before implementation.
- **@DevAutomata** ([link](https://x.com/DevAutomata/status/2137836714941116488)): Idea: a hook before subagent tool calls that judges the subagent prompt against the goal and rejects the call when it drifts.
- **@asno3030** ([link](https://x.com/asno3030/status/2137887683611640027)): Forcing a code review, refactor, and performance review about every 12 turns helps plug holes that compaction removed.
- **@jacob_dietle** ([link](https://x.com/jacob_dietle/status/2137763473241330170)) and **@MaxFangX** ([link](https://x.com/MaxFangX/status/2137830940240134620)): Model choice matters for the orchestrator role; experiences differ by model, so test which one infers intent best.

## Media

No images or videos in the post or the useful replies.

## Extracted Tip / Why Useful

- When agent output is sloppy, root-cause it in a separate session. Often the cause is the orchestrator's delegation, not the subagent.
- Delegate goals, constraints, and references, not step-by-step orders. Let subagents read the user's actual words.
- Prose rules and periodic reminders decay; one bad delegation in context can poison the rest of the session. Structural limits held better: block raw spawn and message commands, pass a reference to the user's message (optionally a sliced paragraph), and accept only typed, validated refs (PR links, diff ranges, file paths, skill names).
- Alternatives from the replies: have the orchestrator only dispatch and merge while workers coordinate from a shared spec, add a pre-delegation judge hook, or make investigation a separate step before the orchestrator writes instructions.

**Caveats:**
- The author calls the approach a possible antipattern; skipping the orchestrator, or letting it investigate more before delegating, also works.

## Topics

- Agent Orchestration and Harness Engineering
- Subagents and Delegation
- Context Engineering
- Hooks and Tool Restrictions
