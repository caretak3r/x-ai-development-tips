# Agent Infrastructure for 2027: Six Shifts

**Source:** [https://x.com/bibryam/status/2126796942269096259](https://x.com/bibryam/status/2126796942269096259)  
**Author:** @bibryam  
**Date:** 2026-11-28 (America/New_York)  
**Found in:** likes

## Original Text

> 🌟𝗔𝗴𝗲𝗻𝘁 𝗶𝗻𝗳𝗿𝗮𝘀𝘁𝗿𝘂𝗰𝘁𝘂𝗿𝗲 𝗳𝗼𝗿 𝟮𝟬𝟮𝟳 🌟
>
> The agent debate is concentrated in the application layer. But underneath, the infrastructure change is as significant as the move from monoliths to microservices.
>
> There are 6 big shifts:
>
> 𝟬𝟭 𝗖𝗼𝗻𝘁𝗿𝗼𝗹 𝗳𝗹𝗼𝘄
> ↳ Monoliths centralised code-defined logic in a single application.
> ↳ Microservices distributed that logic into bounded contexts, but the flow was still written in code.
> ↳ Agents let the LLM choose the next step at runtime. This non-determinism drives all the other changes below.
>
> 𝟬𝟮 𝗖𝗼𝗺𝗽𝘂𝘁𝗲 𝘂𝗻𝗶𝘁
> ↳ VMs hosted whole applications, and sometimes the database too.
> ↳ Containers packaged a single service, which made it cheap to start, stop and scale.
> ↳ Agents run as stateful actors. An actor suspends when idle and resumes on a shared worker Pod, so startup means restoring a session, and a warm resume takes hundreds of milliseconds.
>
> 𝟬𝟯 𝗔𝗽𝗽𝗹𝗶𝗰𝗮𝘁𝗶𝗼𝗻 𝘀𝘁𝗮𝘁𝗲
> ↳ ...

*(Excerpt. Open the source link for the full post.)*

## Thread Context

bibryam argues the agent debate sits in the application layer, but the infrastructure change underneath is as large as monoliths to microservices.

Thread fetch: conversation search returned 28 replies (the post shows 28 direct replies); 3 kept as useful. Only the first page of 25 was read.

## Useful Replies

- @vdf_ai ([link](https://x.com/vdf_ai/status/2126962942700662975)): adds a seventh shift, audit; if the sandbox filesystem is the agent's state, each snapshot is evidence and needs identity and delegated scope recorded.
- @pratikbin ([link](https://x.com/pratikbin/status/2126971515698896907)): default-deny egress to everything except the gateway is needed first, or teams ship the gateway and treat it as the boundary too early.
- @bibryam ([link](https://x.com/bibryam/status/2126970633959731505)): people typically start with agentgateway and add an agent runtime later.

## Media

Images below are embedded from their original URLs. They could not be uploaded to this repo because the GitHub tool only pushes text; local copies exist for a later binary push.

![photo 1 from the post](https://pbs.twimg.com/media/HYPmDnuXsAA1lrW.jpg)  
Original photo URL: https://pbs.twimg.com/media/HYPmDnuXsAA1lrW.jpg

## Extracted Tip / Why Useful

1) Control flow: the LLM picks the next step at runtime, which makes everything else non-deterministic. 2) Compute unit: agents run as stateful actors that suspend when idle and resume on a shared worker Pod (warm resume in hundreds of milliseconds). 3) State returns next to compute: a sandbox filesystem saved as an actor snapshot on suspend.

4) Execution isolation: a shared kernel is too thin for model-written code, so use gVisor or a microVM. 5) Network isolation: outbound traffic is the critical boundary, controlled by an AI gateway such as agentgateway. 6) Identity: agents need their own identity that survives moving between Pods, plus scoped delegation of user authority via OAuth 2.0 token exchange.

From replies: audit is a seventh need, since a snapshot is also evidence of what the agent did. Set default-deny egress before relying on a gateway as the boundary.

**Caveats:**
- This is one architect's framing, not a standard. Project names (agentgateway, Agent Substrate) are linked only by name.

## Topics

- Agent Infrastructure
- Sandboxing
- Workload Identity
- Egress Control
- Kubernetes
