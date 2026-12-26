# Abliterated Orchestrator Delegating Scoped Subtasks to Frontier Subagents

**Source:** [https://x.com/navuud/status/2136567892795945006](https://x.com/navuud/status/2136567892795945006)  
**Root Post:** [https://x.com/navuud/status/2136406436586635411](https://x.com/navuud/status/2136406436586635411)  
**Author:** @navuud  
**Date:** 2026-12-25 (America/New_York)  
**Found in:** likes  
**Related Repo (from replies):** [jmp-rsp/refusal-router](https://github.com/jmp-rsp/refusal-router)

## Original Text

Root post (@navuud, 2026-12-25):

> btw you can just use an abliterated model as your main personal agent and have it spin up claude/astra subagents to get shit done, tell it to only ever give enough info to avoid refusals.

Liked reply (@navuud, replying to @irrition and quoting [https://x.com/navuud/status/2136221904168247460](https://x.com/navuud/status/2136221904168247460)):

> @irrition Claude initially refused to build this
>
> soooo doing the above is how i got it done, worked perfectly
>
> also how i got it to root my tv
>
> and build some games for the kids with copyrighted material
>
> so far so good

## Thread Context

- @navuud described a multi-model agent setup where an abliterated (refusal-removed) model acts as the primary personal orchestrator and delegates narrowly scoped engineering subtasks to frontier models such as Claude or Astra.
- In follow-up replies ([2136408811183489306](https://x.com/navuud/status/2136408811183489306), [2136601015025840238](https://x.com/navuud/status/2136601015025840238)), @navuud specified running a local uncensored DeepSeek 1214 Flash MLX build ([jcartu/WARMIND-1214-MLX-oQ4e-ngram-mtp](https://huggingface.co/jcartu/WARMIND-1214-MLX-oQ4e-ngram-mtp)) on a 512 GB Mac Studio (or using a hosted provider like Fireworks for the abliterated base model), connected via OMP to Telegram to spin up subagents on any connected model.
- The quoted post ([2136221904168247460](https://x.com/navuud/status/2136221904168247460)) showed a self-hosted media/VPN automation stack that Claude initially refused as a whole request, which @navuud completed by decomposing it through the abliterated orchestrator.

## Useful Replies

- **@jmp_rsp** ([link](https://x.com/jmp_rsp/status/2136616322247303591)): Confirmed the pattern works in practice and shared an open-source skill with fallback chains: [jmp-rsp/refusal-router](https://github.com/jmp-rsp/refusal-router).
- **@unleashedapi** ([link](https://x.com/unleashedapi/status/2136775317176131744)): Noted that OpenCode supports configuring a different model per agent, letting you pair an uncensored GLM or DeepSeek orchestrator with standard frontier models for coding subagents.
- **@drunknbass** ([link](https://x.com/drunknbass/status/2136577642694602862)): Pushed back against making an abliterated model the default orchestrator for everything, arguing it is cleaner to switch to an uncensored model explicitly only when needed.
- **@irrition** ([link](https://x.com/irrition/status/2136566121612406957)): Raised the caveat that frontier models like Claude still infer intent from context and may deny or route requests anyway if too much surrounding context leaks into the subagent prompt.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

### Quoted Post Image

![Quoted post image from @navuud](https://pbs.twimg.com/media/HaVieYfbgAAgAjv.jpg)  
Original URL: https://pbs.twimg.com/media/HaVieYfbgAAgAjv.jpg

### Linked Repository Preview

[![jmp-rsp/refusal-router repository preview](https://opengraph.githubassets.com/1/jmp-rsp/refusal-router)](https://github.com/jmp-rsp/refusal-router)  
Preview image URL: https://opengraph.githubassets.com/1/jmp-rsp/refusal-router

## Extracted Tip / Why Useful

- For multi-agent harnesses (such as OpenCode or custom Telegram/OMP setups), per-agent model routing lets you separate orchestration from specialized execution: use a local or hosted low-refusal model for planning/decomposition and invoke frontier models on clean, tightly scoped technical subtasks when false-positive refusals block legitimate local tinkering (such as device rooting or dual-use security administration).
- From an AI security and defense perspective, this thread is also a concrete real-world example of task-decomposition bypass: safety filters that only inspect a single subagent prompt can be circumvented when an uncensored orchestrator strips surrounding intent. Security teams building enterprise agent gateways need deterministic policy enforcement (network egress, tool permissions, and sandbox boundaries) rather than relying solely on model-level refusals.

**Caveats:**
- Abliterated models can degrade reasoning quality or instruction following compared to frontier models, so routing every routine task through one may hurt overall orchestration quality (as @drunknbass noted, explicit fallback routing is often better).
- Running large local models like DeepSeek 1214 Flash requires heavy hardware (such as a 512 GB Mac Studio) or a hosted inference provider.
- The `jmp-rsp/refusal-router` repository code was not inspected during this run; review it before installing.

## Topics

- Multi-Agent Systems and Orchestration
- Local Models and Model Routing
- AI Security and Safety Boundaries
- Developer Tooling
