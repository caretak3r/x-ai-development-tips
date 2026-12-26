# Agent Substrate (ate.dev): Kubernetes-Native MicroVM and gVisor Sandboxes for Stateful Agents

**Source:** [https://x.com/Gen_Page/status/2136494233611878400](https://x.com/Gen_Page/status/2136494233611878400)  
**Parent Post:** [https://x.com/dakdevs/status/2136304720465797311](https://x.com/dakdevs/status/2136304720465797311)  
**Author:** @Gen_Page (replying to @dakdevs)  
**Date:** 2026-12-25 (America/New_York)  
**Found in:** likes  
**Project Site:** [https://ate.dev/](https://ate.dev/)

## Original Text

Parent post (@dakdevs, 2026-12-24 America/New_York):

> Hear me out... k8s kinda seems like it'd be a good agentic OS architecture now...

Liked reply (@Gen_Page, 2026-12-25 America/New_York):

> @dakdevs https://ate.dev/ on K8s from the folks at Google

## Thread Context

- @dakdevs proposed treating Kubernetes as an agentic OS architecture: an orchestratable manifest of ephemeral resource pods (apps, filesystems) where agents interact with each resource through MCP-style context retrieval ([2136314522713657733](https://x.com/dakdevs/status/2136314522713657733), [2136573676317516261](https://x.com/dakdevs/status/2136573676317516261)).
- @Gen_Page (and @oreganorigami in [2136622522451763481](https://x.com/oreganorigami/status/2136622522451763481)) pointed to **Agent Substrate** ([ate.dev](https://ate.dev/)), an open-source LF Projects runtime originating from Google folks that runs on Kubernetes 1.37+.
- Key architectural properties documented on [ate.dev](https://ate.dev/):
  - **Single-tenant isolation:** Every agent ("actor") is packaged as a standard OCI container running in its own Cloud Hypervisor microVM or gVisor sandbox, with local worker state scrubbed between runs.
  - **Fast suspend/resume ("Actor Teleport"):** Idle agents suspend full memory and filesystem state to snapshot storage and resume on any ready worker pod in under 500 ms (500+ activations/s, demoing ~250 stateful actors multiplexed across 8 warm worker pods).
  - **Kubernetes off the request path:** Kubernetes manages nodes, autoscaling, and recovery, while Substrate's own control and data planes handle agent scheduling and suspend/resume.
  - **Workload identity and zero ambient credentials:** Every actor gets a short-lived SPIFFE X.509 certificate and on-demand JWTs. Sandboxes run credential-free; an egress gateway pulls secrets from pluggable secret stores and injects API keys/tokens out-of-band on authorized outbound calls.
  - **Default-deny networking:** Actors start with no inbound access, no peer-to-peer traffic, and no control-plane reachability; inbound calls authenticate at the router and outbound calls require an explicit egress policy.
  - **CLI and ecosystem:** Managed via `kubectl ate` (`create atespace`, `create actor-template`, `create actor`, `proxy actor`, `suspend actor`). Works with ADK, LangChain, Claude Code, Codex, Hermes, OpenClaw, Antigravity, MCP servers, Agent Executor, and CNCF Sandbox project `kagent`.

## Useful Replies

- **@pcnoic** ([link](https://x.com/pcnoic/status/2136427506177851472)): Noted that any system needing ephemeral compute, container primitives, and solid RBAC fits Kubernetes well; the historical blockers were multi-tenant node isolation and accelerator access.
- **@trevordobbertin** ([link](https://x.com/trevordobbertin/status/2136470728040181828)): Suggested pairing Kubernetes agent runtimes with Flux GitOps to get an auditable collaboration layer.
- **@IamYounesKh** ([link](https://x.com/IamYounesKh/status/2136537701713158481)): Shared that their team built `@GupletBoxAI` entirely on Kubernetes for agent sandboxing with minor tweaks.

## Media

No post images or videos were attached to this thread.

## Extracted Tip / Why Useful

- When designing production multi-tenant agent infrastructure on Kubernetes, use the Agent Substrate pattern rather than running long-lived pods with static secrets: isolate each user or session in a microVM or gVisor sandbox, suspend idle memory/filesystem state to snapshots for sub-second resume across warm worker pools, assign per-actor SPIFFE X.509 identities, and inject credentials out-of-band at an egress gateway so compromised agents never see raw secrets.
- Keeping Kubernetes out of the hot request path (using K8s for node lifecycle and autoscaling while a dedicated data plane routes and wakes suspended actors) avoids API server bottlenecks and gives much higher density for mostly-idle agent workloads.

**Caveats:**
- Agent Substrate targets Kubernetes 1.37+ clusters and is a newer LF Projects ecosystem project; validate microVM vs gVisor kernel/hardware requirements (such as nested virtualization or bare-metal nodes for Cloud Hypervisor) in your target cloud environment.
- The linked site did not expose a direct GitHub repository URL on its landing page during this run; verify current maturity and docs directly at [https://ate.dev/](https://ate.dev/).

## Topics

- Kubernetes and AI Infrastructure
- Agent Sandboxing and MicroVMs
- SPIFFE Workload Identity and Zero-Secret Egress
- Stateful Agent Runtimes
