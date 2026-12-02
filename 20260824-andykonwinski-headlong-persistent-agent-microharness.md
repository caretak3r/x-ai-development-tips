# Headlong: A Persistent, Always-Thinking Agent Microharness

**Source:** [https://x.com/andykonwinski/status/2091990178638496195](https://x.com/andykonwinski/status/2091990178638496195)  
**Author:** @andykonwinski  
**Date:** 2026-08-24 (America/New_York)  
**Found in:** likes

## Original Text

> Introducing Headlong, an open source microharness for persistent agents: self-guided agents that think continuously.
>
> Most agent harnesses are reactive: you send a task, the agent completes it, and then it sits frozen until the next request. Cron jobs and heartbeats wake it up to run a checklist and put it back to sleep.
>
> A Headlong agent is never asleep. It keeps generating thoughts about whatever it decides is interesting, in a self-guided loop inspired by human inner monologue. Your message doesn't start a session. It's one more observation that lands in the agent's thought stream, and the agent decides if and when to reply.
>
> Headlong is built on the idea of persistent agency: continuous inner thought generation between external interactions. The agent sets its own interests and priorities, comes up with its own projects, and sometimes pings you unprompted with progress.
>
> To keep our ...

*(Excerpt. Open the source link for the full post.)*

## Thread Context

@andykonwinski introduces Headlong, an open-source microharness from a Laude Institute and MIT collaboration.

Thread fetch: conversation search returned 0 replies (the post shows 139 direct replies); 0 kept as useful. Replies could not be fetched, so this note works from the post itself.

## Media

Images below are embedded from their original URLs. They could not be uploaded to this repo because the GitHub tool only pushes text; local copies exist for a later binary push.

![video thumbnail 1 from the post](https://pbs.twimg.com/amplify_video_thumb/2091989063385686016/img/icS7L3Y5k9C3zALx.jpg)  
Original video thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2091989063385686016/img/icS7L3Y5k9C3zALx.jpg

## Extracted Tip / Why Useful

Design: a loop generates the next thought; shellm is a recursive language model in Bash; the trajectory is a DAG of jsonl files; context is a projection of that trajectory. Your message is one more observation in the stream, not a new session.

Reported lessons: background thinking costs 1 to 2 dollars an hour, the agent stopped its own service three times by accident, and self-delegation died on day one. In one run, with nobody talking to it, it found an unwired recall process, fixed it and verified the fix in 48 minutes.

Safety advice from the post: use a dedicated sandbox and a spend-capped API key, since it runs real shell commands around the clock.

**Caveats:**
- Research software, as the author warns. Do not run the one-line installer outside a sandbox.

## Topics

- Agent Harness
- Persistent Agents
- Cost Control
- Sandboxing
