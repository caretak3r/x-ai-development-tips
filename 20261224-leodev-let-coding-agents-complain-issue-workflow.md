# Let Coding Agents "Complain": Post-Task Friction Logging and Nightly Cleanup PRs

**Source:** [https://x.com/leodev/status/2136084230514016266](https://x.com/leodev/status/2136084230514016266)  
**Author:** @leodev  
**Date:** 2026-12-24 (America/New_York)  
**Found in:** likes

## Original Text

> i highly recommend you let your agents "complain"
>
> this was not my idea, i stole this from the goat @kentcdodds
>
> but don't just copy this prompt, you should also adjust it to your workflows 🫡

**Prompt shown in attached image:**

> When you finish a task, complain about it.
>
> Tell me what slowed you down: flaky tests, broken scripts, stale docs. You get two complaints, so pick the worst.
>
> File each one as an issue. Say what happened, how to reproduce it and what it cost you. Don't fix it now.
>
> Every night, group the complaints and open PRs. Anything risky waits for me.

## Thread Context

- @leodev shared a prompt pattern credited to @kentcdodds that turns coding agents into continuous developer-experience sensors: after completing a task, the agent logs at most two high-impact friction items (flaky tests, broken scripts, stale docs) as reproducible issues with time or token cost, without derailing the current task to fix them inline.
- A scheduled nightly pass groups related complaints and opens cleanup PRs automatically, holding back risky changes for human review.

## Useful Replies

- **@ericlitman** ([link](https://x.com/ericlitman/status/2136222739023491279)): Recommended logging complaints into a shared ledger or analytics tool (such as PostHog) and running periodic sweeps for root causes and aggregate fixes. Chasing every small annoyance individually can produce local patches that mask larger architectural issues.
- **@PeterSkott** ([link](https://x.com/PeterSkott/status/2136167332120555798)): Advised running the complaint review across sessions over time rather than after every single task, so improvements target the overall workflow and setup.
- **@paul_schwind** ([link](https://x.com/paul_schwind/status/2136139411121447269)): Shared a practical caveat from trying a similar workflow: it often surfaces 1 to 2 genuinely useful fixes early on and then drifts into low-priority noise unless filtered or capped.
- **@metalfox** ([link](https://x.com/metalfox/status/2136148502921228354)): Noted that this pattern is closely related to retrospective commands like `/retro` (Matt Pocock) and `/reflect` (pstack).
- **@zinndotsh** ([link](https://x.com/zinndotsh/status/2136151503354093603)): Suggested using a local issue tracker with labels and cross-project links when GitHub issues are not an option, to avoid accumulating scattered markdown files.
- **@alakazam1314** ([link](https://x.com/alakazam1314/status/2136254143777939529)): Pointed out that the same friction-logging pattern works well for non-coding production agents too.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Agent complaint prompt card shared by @leodev](https://pbs.twimg.com/media/HaTlSZsaUAArMdB.png)  
Original URL: https://pbs.twimg.com/media/HaTlSZsaUAArMdB.png

## Extracted Tip / Why Useful

- Add a lightweight post-task friction hook to your coding agent instructions: cap it at 1 to 2 worst blockers per run, require reproduction steps and observed cost, and forbid inline detours ("don't fix it now") so the primary task stays clean.
- Aggregate friction logs in a structured tracker or ledger and sweep them on a cadence (nightly or weekly) to fix recurring root causes (flaky tests, broken scripts, stale docs) via grouped PRs, keeping risky changes gated on human approval.
- Customize the prompt to your own repo's issue tracker and risk boundaries instead of pasting it verbatim.

**Caveats:**
- Expect diminishing returns after the first few obvious papercuts are fixed; without strict filtering or periodic aggregation, per-task complaints can turn into noisy backlog spam.
- Fixing each complaint one by one can lead to local workarounds that hide deeper tooling or architecture problems, so batch and triage by root cause first.

## Topics

- Coding Agents and Workflows
- Prompt Engineering and Context Engineering
- Developer Experience and Automation
- Agent Retrospectives and Continuous Improvement
