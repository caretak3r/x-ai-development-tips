# Prime Agent v0.10.7: System 1 / System 2 and Durable Inboxes

**Source:** [https://x.com/sethkarten/status/2127839422783860772](https://x.com/sethkarten/status/2127839422783860772)  
**Author:** @sethkarten  
**Date:** 2026-12-01 (America/New_York)  
**Found in:** likes

## Original Text

> We just shipped Prime Agent v0.10.7 (> 150 commits)
>
> - Decision model support for System 1 / System 2 multi-agent setups
> - Agent programmable software factory state machines
> - Full agent /refine (foundation for wake-sleep)
> - Durable inboxes for large scale multi-agent communication
> + a lot more

## Thread Context

A release post for Prime Agent v0.10.7 (more than 150 commits) with a demo video. The author answered a few questions in replies.

Thread fetch: the conversation search returned 24 posts; 3 kept as useful.

## Useful Replies

- @sethkarten ([link](https://x.com/sethkarten/status/2127841804842094834)), answering how tasks get routed: System 1 is the fast model ("jev"), System 2 is the slow reasoning model (LLMs). Decision models are not used by default; you can ask your agent to run a decision model subagent.
- @sethkarten ([link](https://x.com/sethkarten/status/2127894355927040476)), asked where to read about durable inboxes: there is no blog post yet.
- @hevmind ([link](https://x.com/hevmind/status/2127931347713003932)): durable inboxes keep multi-agent work from depending on a live coordinator.

## Media

Images below are embedded from their original URLs. They could not be uploaded to this repo because the GitHub tool only pushes text.

![Demo video thumbnail](https://pbs.twimg.com/amplify_video_thumb/2127834746776358912/img/Z8J9tywA4RH8eJQb.jpg)  
Original thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2127834746776358912/img/Z8J9tywA4RH8eJQb.jpg (video: https://x.com/sethkarten/status/2127839422783860772/video/1)

## Extracted Tip / Why Useful

Two patterns worth borrowing for multi-agent setups:
- Split work between a fast, cheap "System 1" model and a slow reasoning "System 2" model, and make the expensive decision model opt-in (a subagent you call when needed) rather than the default path.
- Give agents durable inboxes, so messages between agents survive restarts and the system does not depend on one live coordinator.

The release also lists programmable "software factory" state machines and an agent /refine command described as the foundation for wake-sleep.

**Caveats:**
- This is a release announcement. There is no write-up on durable inboxes yet, and the post does not link docs or a repo, so details beyond the bullets above are not available.

## Topics

- Multi-Agent Systems
- Agent Frameworks
- Model Routing
- Agent Messaging
