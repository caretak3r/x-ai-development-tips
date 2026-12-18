# Weekly Decision-Mining Prompt: Turn Past Agent Choices Into Standing Rules

**Source:** [https://x.com/kunchenguid/status/2133636717689339941](https://x.com/kunchenguid/status/2133636717689339941)  
**Author:** @kunchenguid  
**Date:** 2026-12-17 (America/New_York)  
**Found in:** likes

## Original Text

> sharing an incredibly powerful prompt i run as a weekly automation - 
>
> "analyze choices i've made in the past 7 days, identify consistent patterns/principles that emerge, and propose deterministic rules or standing directions so i don't need to repeat the same choices moving forward. optimize for precision so every skip would be of high confidence"
>
> it feels like your own RLHF pipeline at home. every time this ran, my agents got better and i free up more time
>
> this is very straightforward in @getinfinitary because every decision is already a card with full records, but should be doable in other harnesses as well

## Thread Context

- On how the review scales across many sessions ([link](https://x.com/kunchenguid/status/2133655000492790086)): @kunchenguid starts with one agent, and when there are many transcripts it fans out a swarm of agents to analyze them.
- On why a weekly retroactive batch beats an always-on watcher ([link](https://x.com/kunchenguid/status/2133656003011039266) and [link](https://x.com/kunchenguid/status/2133658608160424339)): looking back across a larger set of sessions separates real repeatable patterns and principles from one-off anecdotes or temporary mood-driven corrections.
- On realistic expectations ([link](https://x.com/kunchenguid/status/2133654824373854413)): agents will not fully match your taste, but they can capture repeatable bits that save substantial time.
- On pruning stale or harmful rules ([link](https://x.com/kunchenguid/status/2133728550805188719)): @kunchenguid splits rule removal into two categories: (1) rules that no longer matter (harder to prune without A/B testing at volume) and (2) rules that actively harm agent performance, which he runs a separate daily routine to detect and remove because evidence of harm is easy to spot.

## Useful Replies

- @atr0t0s ([link](https://x.com/atr0t0s/status/2133643999185355066)): Warns that rules from last month's choices go stale fast and agents follow them blindly. Recommends attaching a source decision and a review date to every derived rule, and having agents confirm with you when a rule is old to either reinforce or cancel it.
- @DanielLenton1 ([link](https://x.com/DanielLenton1/status/2133652115411374096)): Adds a meta-rule against saving rules for things the agent could have figured out on its own without human intervention.
- @echantech1 ([link](https://x.com/echantech1/status/2133780938765353290)): Suggests running the prompt in reverse ("Identify inefficient patterns I am making in my decision making and approach and add guard rails to prevent me from doing that") to surface planning checks like verifying whether the codebase already solved a problem.
- @whichaiwon ([link](https://x.com/whichaiwon/status/2133888475514425759)) and @huahuadaren2023 ([link](https://x.com/huahuadaren2023/status/2133904555012460865)): Recommend requiring multiple real examples (such as three instances) and attaching the specific source decisions to each proposed rule so temporary preferences do not silently become permanent instructions.
- @deepakguptacse ([link](https://x.com/deepakguptacse/status/2133768063267066272)): Notes that persisting approved rules as files (e.g., `AGENTS.md` or a rules repo) ensures future runs read them instead of rediscovering the same habits every week.
- @ekalaivan ([link](https://x.com/ekalaivan/status/2133896413436428757)): Shares a structured post-session codification prompt that checks existing `AGENTS.md` files first to avoid duplicates/conflicts, asks for right-sized invariants (not hyper-specific code), requires a WHAT + WHY summary per proposed rule, separates reusable atoms from project recipes and golden examples, and asks for explicit human confirmation before writing.

## Media

The source post and useful replies have no images or videos. No GitHub repositories are linked.

## Extracted Tip / Why Useful

- Schedule a weekly retroactive prompt over the past 7 days of agent transcripts or decision logs to mine consistent patterns and propose deterministic standing rules, explicitly optimizing for precision so automated skips stay high-confidence.
- Prefer a weekly batch pass over saving every single correction on the fly: reviewing a full week of sessions filters out one-off anecdotes and bad-day instructions.
- Persist approved rules to versioned files (such as `AGENTS.md` or memory/skills files) and check existing rules before adding new ones to prevent duplicates and contradictions.
- Pair rule creation with rule hygiene: run a daily check for rules that actively cause friction or harm, attach source decisions and review dates to derived rules, and require a minimum evidence bar (such as 3 examples) plus human approval before promoting a pattern to a standing rule.
- Optionally run the same pattern-mining prompt in reverse to spot recurring mistakes in your own workflow and turn them into pre-flight planning guardrails.

**Caveats:**
- Stale rules quietly cause drift because agents follow standing instructions literally; without expiry dates or a harm-detection pass, accumulated rules degrade performance and waste context window.
- Avoid encoding rules for things the underlying model can already deduce on its own, especially as models improve.
- Works cleanest in harnesses that log structured decisions; in other harnesses you need reliable access to recent transcripts and may need fan-out subagents when volume is high.

## Topics

- Prompt Engineering
- Coding Agents and Agent Harnesses
- Context Engineering and Standing Rules
- Agent Memory and Rule Hygiene
- Personal AI Automation
