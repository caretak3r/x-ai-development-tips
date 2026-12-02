# Two-Layer Agent Memory: Work Space vs Curated Hub

**Source:** [https://x.com/rohanpaul_ai/status/2095155725140140136](https://x.com/rohanpaul_ai/status/2095155725140140136)  
**Author:** @rohanpaul_ai  
**Date:** 2026-09-02 (America/New_York)  
**Found in:** likes

## Original Text

> this new open-source github repo gives agents a persistent workspace beyond the conversation, built around an agent harness.
>
> Cohub is an open-source agent OS that gives agents one shared place for files, sessions, tools, scheduled tasks, and reusable context.
>
> I like the 2-layer memory model Cohub ended up with.
>
> The context hub is curated organizational memory. A Space is the working state of one project.
>
> Those need very different write policies.
>
> If every temporary script, draft, failed attempt, and personal note enters global memory, retrieval quality eventually collapses. But deleting all of that after a task finishes is wasteful too, because the failed attempts and intermediate artifacts often explain how the result was reached.
>
> So Cohub keeps the full work-site inside the Space and promotes only durable knowledge into the Hub.
>
> That gives the harness two retention horizons: ...

*(Excerpt. Open the source link for the full post.)*

## Thread Context

rohanpaul_ai summarizes Cohub, an open-source agent OS giving agents a shared place for files, sessions, tools, scheduled tasks and reusable context. It quotes a post by @xiuhan_xhu (not readable here).

Thread fetch: conversation search returned 0 replies (the post shows 9 direct replies); 0 kept as useful. Replies could not be fetched, so this note works from the post itself.

## Media

Images below are embedded from their original URLs. They could not be uploaded to this repo because the GitHub tool only pushes text; local copies exist for a later binary push.

![photo 1 from the post](https://pbs.twimg.com/media/HRN7M3xaUAAy3CY.png)  
Original photo URL: https://pbs.twimg.com/media/HRN7M3xaUAAy3CY.png

## Extracted Tip / Why Useful

Do not send everything into global memory. If every script, draft and failed attempt lands there, retrieval quality collapses. Keep the full work-site in a per-project Space and promote only durable knowledge into the Hub.

That gives two retention horizons: preserve execution state cheaply, curate shared judgment selectively. Agents need somewhere to make a mess and somewhere they cannot.

**Caveats:**
- This is a summary of the design, not a test of it. Repo not opened.

## Topics

- Agent Memory
- Context Engineering
- Agent Harness
- Retrieval
