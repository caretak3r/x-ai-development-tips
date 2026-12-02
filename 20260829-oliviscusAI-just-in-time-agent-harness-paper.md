# Per-Task Agent Harnesses Beat a Fixed One (Paper Summary)

**Source:** [https://x.com/oliviscusAI/status/2093658191628554547](https://x.com/oliviscusAI/status/2093658191628554547)  
**Author:** @oliviscusAI  
**Date:** 2026-08-29 (America/New_York)  
**Found in:** likes

## Original Text

> claude code's harness is cooked.
>
> a new paper builds a different agent harness (memory, tools, planning steps) for every single task instead of locking one in place, and it beats the fixed version while using way less.
>
> same task, same underlying model, different setup around it, here's what changed:
>
> > Claude Code: 79.6 score, 625k tokens, $0.088/case
> > Codex: 77.8 score, 760k tokens, $0.107/case
> > OpenCode: 75.9 score, 1,832k tokens, $0.258/case
> > JIT-Agent: 85.1 score, 400k tokens, $0.066/case
>
> same principle as the guide, load only what the task actually needs instead of running the same fixed setup for everything. 
>
> researchers describe it as "a trainable, transferable, and compounding dimension of agent capability," separate from just picking a bigger model.
>
> paper:
>
> full article below 👇

## Thread Context

Numbers below are the poster's summary of the paper. The paper link is a short URL and was not opened.

Thread fetch: conversation search returned 0 replies (the post shows 20 direct replies); 0 kept as useful. Replies could not be fetched, so this note works from the post itself.

## Media

Images below are embedded from their original URLs. They could not be uploaded to this repo because the GitHub tool only pushes text; local copies exist for a later binary push.

![photo 1 from the post](https://pbs.twimg.com/media/HQ4pX3dakAAq_SD.jpg)  
Original photo URL: https://pbs.twimg.com/media/HQ4pX3dakAAq_SD.jpg

## Extracted Tip / Why Useful

Do not lock one harness in place. Load only the memory, tools and planning steps a task needs. Reported: Claude Code 79.6 score, 625k tokens, 0.088 dollars per case; Codex 77.8, 760k, 0.107; OpenCode 75.9, 1,832k, 0.258; the JIT approach 85.1, 400k, 0.066.

The authors call the harness "a trainable, transferable, and compounding dimension of agent capability", separate from picking a bigger model.

**Caveats:**
- Secondhand figures from a post with a promotional headline; verify in the paper before using them.

## Topics

- Agent Harness
- Context Engineering
- Token Efficiency
- Evals
