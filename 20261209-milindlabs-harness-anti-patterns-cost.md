# Agent Harness Anti-Patterns: What Adds Cost Without Accuracy

**Source:** [https://x.com/milindlabs/status/2130707858979422670](https://x.com/milindlabs/status/2130707858979422670)  
**Author:** @milindlabs  
**Date:** 2026-12-09 (America/New_York)  
**Found in:** likes

## Original Text

> tldr if you are building a harness:
>
> • "Double-check your work" → +23% cost, zero accuracy gain
> • A reviewer checking every tool call → +89% cost, no gain
> • Forcing delegation to a specialist subagent → +55% cost
> • "Be extra careful" boosters → +11% cost
> • A token budget that's too tight → only 41% of late tickets resolved, against 100% with enough room
>
> What works now:
>
> - Give the goal, the why, and clear completion criteria
> - Use general tools (shell, SQL) over narrow single-purpose ones
> - Show real time and token limits
> - Use the effort param instead of IMPORTANT/MUST/CRITICAL
> - Verify the finished work once, not every step
>
> and you can audit your harness with /claude-api harness-audit

Quoted post: [@ClaudeDevs](https://x.com/ClaudeDevs/status/2130377920824877172) (2026-12-08): "Our new blog post covers common agent harness anti-patterns that can limit Claude's performance. We also share a skill to help you find and fix them."

Linked article: [Unhobbling agent harnesses (claude.dev blog, Lance Martin, Dec 08, 2026)](https://claude.dev/blog/unhobbling-agent-harnesses/). It was read for this note.

## Thread Context

The post is a summary of the claude.dev article. The article's argument: harness structure added to patch weaker models (verification rituals, per-step reviewers, scripted reasoning, fixed step-by-step workflows, narrow tools, mandatory sub-agent roles, hidden resource limits, IMPORTANT/MUST boosters) now often adds cost without gains on current Claude models. All of the percentages come from Anthropic's own toy support-desk benchmark:

- A ritual to look the order up again after any refund or escalation raised cost about 23% per ticket with no performance gain.
- A reviewer model checking every tool call raised cost about 89% per ticket without improving accuracy. Anthropic moved its own evaluator from every build stage to one final completion check.
- Requiring fact-finding to go to a specialist sub-agent (instead of just offering one) raised cost about 55%, partly because Claude often repeated the lookup anyway. Across several enterprise deployments, one agent using skills to manage context often beat a fixed team of specialist sub-agents.
- A 6,000-token budget with a visible countdown for a 12-ticket shift left only 41% of late-shift tickets resolved (37 of 90), against 100% (90 of 90) with a 40,000-token budget. Claude stopped early and wrote hand-off notes nothing picked up.
- "Be extra careful on every ticket" added extra refund-history checks and about 11% cost.
- The article also says Claude Code removed over 80% of its system prompt for newer models with no measurable loss on coding evaluations, replacing fixed rules (such as "avoid comments") with context-based ones (match the surrounding code's comment density, naming and idiom).

The audit commands it describes: `/doctor prompt-audit` for Claude Code instructions (CLAUDE.md, skills), and `/claude-api prompt-audit` and `/claude-api harness-audit` for custom harnesses on Claude Platform. With eight planted anti-patterns, the audits cut cost per ticket about 23% and raised accuracy about 0.8 points; the article calls this illustrative because the patterns were planted by the authors.

The conversation search returned 34 posts. The author added a few short replies; the rest are replies from others.

## Useful Replies

- @ChaosEmergent ([link](https://x.com/ChaosEmergent/status/2130819155775385690)): self-grading is almost worthless. Use a deterministic check (unit tests, CI) or a reviewer agent running on a different lab's model. A later reply ([link](https://x.com/ChaosEmergent/status/2131016389938872510)) adds that the same model checking its own work returns a confident rationalization for 23% more tokens.
- @theio666 ([link](https://x.com/theio666/status/2130855598493196379)): this applies to models close to the frontier. Delegation to specialized subagents is almost a must for weaker open-weight models on hard tasks.
- @DariusMatin_ ([link](https://x.com/DariusMatin_/status/2130951789797355838)): a reviewer on every tool call is close to a strawman. Spawning reviewers for substeps or for the full result at the end, especially on larger tasks, still catches a lot of bugs.
- @ozdalva ([link](https://x.com/ozdalva/status/2130977590366142522)): an adversarial review subagent is still needed; it finds bugs and unconsidered edge cases ahead of time.
- @IsseyShiitake ([link](https://x.com/IsseyShiitake/status/2130925595685171352)): reports the opposite result on their own setup, cutting the cost of the same task by 60% with no quality loss after adding specialist subagents and pushing the main chat to use them. This is a single anecdote.
- @offbeat ([link](https://x.com/offbeat/status/2130859984887886115)): delegating to subagents is the way to get speed in Claude Code without a fast mode, and verifying only once at the end may not be viable for large projects.
- @CosmicUndercurr ([link](https://x.com/CosmicUndercurr/status/2130839282818691400)): delegation works best when the subtasks can actually run independently.
- @skyzer4ever ([link](https://x.com/skyzer4ever/status/2130755545900708286)): instead of "be extra careful" or "double check", ask the agent to click through the interface and test all cases with screenshots as proof that it works.
- @sardor ([link](https://x.com/sardor/status/2130842307092226291)): never give models time or token constraints, because it produces rushed, corner-cut work. Note the article's narrower advice: show the real limits, and avoid limits that are too small for the task.

## Media

The post has no images. The quoted post's link card image could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files, so it is embedded from its original URL.

![Unhobbling agent harnesses link card](https://pbs.twimg.com/news_img/2130373442369101824/-RPkDpFn?format=png&name=orig)  
Original URL: https://pbs.twimg.com/news_img/2130373442369101824/-RPkDpFn?format=png&name=orig

The article's figures are videos and charts on the blog page and were not saved.

## Extracted Tip / Why Useful

Harness structure that helped older models can now cost tokens without improving results. Audit your prompts and harness and remove what the model no longer needs.

- **Verify once, against clear completion criteria.** Drop "double-check your work" and per-step reviewers. Run checks on the finished work, send specific failures back, and limit retries. The replies add that the check should be independent of the model's own judgment: tests, CI, screenshots of the real interface, or a reviewer on a different model.
- **Give the goal, the reason, and the completion criteria instead of a script of steps.** Prescribe steps only when order or completeness matters. Remove outdated rules, and for the rules you keep, say when they apply and why.
- **Prefer general tools with simple interfaces** (shell, SQL) over overlapping single-purpose tools. Keep narrow tools that enforce a boundary or that testing shows are useful.
- **Offer sub-agents, do not force them.** Tell the model when delegation is worthwhile, let it split work by the context each part needs, and avoid fixed roles that mirror an org chart.
- **Show real time and token limits** and say whether to finish fast or use what is available. A budget that is too small makes the agent stop early. Keep hard limits as backstops.
- **Use the effort parameter instead of IMPORTANT/MUST/CRITICAL boosters.** If work looks shallow, raise effort before adding instructions.
- **In unattended runs, give the agent a tool to report problems** (a missing file, a credential that does not work, a tool that fails silently). The article says these reports reveal harness problems.
- **Measure on your own harness.** Run evals before and after each change and compare both score and cost.

**Caveats:**
- All numbers come from Anthropic's toy support-desk benchmark with Claude models. They may not carry over to other models or tasks.
- Several replies say the advice holds for frontier models only; weaker or open-weight models may still need delegation and more structure.
- Replies disagree on review: a reviewer on every tool call is the costly pattern, but a final or adversarial review on large tasks is still widely used.

## Topics

- Agent Harness Design
- Prompt Engineering
- Context Engineering
- Agent Verification
- Multi-Agent Systems
- Evals
