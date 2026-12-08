# AI Development Tips from X

This repository collects useful AI development-related tips, tricks, best practices, and tidbits from my X (Twitter) bookmarks and likes.

The goal is to have a logical, up-to-date place where agents can reference these without needing to dig through the X app.

## Structure

Each tip is in its own Markdown file named with the format:

`YYYYMMDD-username-short-slug.md`

Files include:
- Source post URL
- Original text (or key excerpt)
- Why it's useful / extracted tip
- Related topics

## How to use with agents

Point your agents to this repo and ask them to borrow relevant best practices, e.g.:

> "Hey, can we borrow some of the best practices or tips and tricks from the x-ai-development-tips repo?"

## Index

(Will be updated as more tips are added)

- [Agentic Performance Analysis Workflow: Baselines, Open-Loop Load and Verified Agents](20261208-copyconstruct-agentic-performance-analysis-workflow.md) - @copyconstruct: A gist on comparing service implementations with agents: same-round baselines, open-loop load with validity gates, harness validation, profiling, and separate builder and verifier agents. Topics: Performance Engineering, Benchmarking and Load Testing, Coding Agents, Agent Verification.
- [HashiCorp CI Credential Leak: Pin Terraform Versions and Hold Auto-Upgrades](20261207-AikidoCommJP-hashicorp-signing-key-leak-pinning.md) - @AikidoCommJP: After HashiCorp bot accounts leaked CI and signing credentials, pin versions, keep .terraform.lock.hcl, stop auto-upgrades, and verify checksums against a second source. Topics: Supply Chain Security, CI/CD Security, Terraform, Code Signing.
- [Ontology for AI Agents: Shared Definitions Before Actions](20261206-vineerpasam-ontology-for-ai-agents.md) - @vineerpasam: Six cards (ontology, things not strings, triples, entity resolution, open world assumption, action types) on giving agents one checkable definition per term and governed verbs instead of raw writes. Topics: AI Agents, Ontology and Knowledge Graphs, Context Engineering, Agent Tool Design.
- [UI Design Vocabulary to Feed Your Agent](20261206-chris_bgp-ui-design-vocabulary-for-agents.md) - @chris_bgp: A categorized list of UI terms to name in prompts, plus a reply ranking which ones actually help coding agents and tips to pin them to design tokens in AGENTS.md. Topics: Prompt Engineering, Coding Agents, UI Design, Accessibility.
- [Executor as a Self-Hosted Second Brain for Agents](20261203-RhysSullivan-executor-agent-second-brain.md) - @RhysSullivan: Hand your agent the executor repo to set up a self-hosted tool layer with multi-account support and agent-written connections; memory across agents is still weak. Topics: Agent Tooling, Self-Hosting, Agent Memory.
- [Defending Against ARTEX Agentic Attacks: Watch the Console Peer IPs](20261203-BushidoToken-artex-peer-ip-defense.md) - @BushidoToken: ARTEX traffic rotates through proxies and Tor, so track the peer IPs talking to ARTEX consoles rather than the IPs hitting your WAF. Topics: AI Security, Offensive AI Agents, Threat Intelligence.
- [FreeHand: A Minimal Agent Harness That Beats First-Party Harnesses](20261203-brunoborges-freehand-minimal-agent-harness.md) - @brunoborges: Microsoft research harness (shell, own memory, a meter) beats Codex, Claude Code and Gemini CLI harnesses at about half the cost on frontier models; weaker models still need structure. Topics: Agent Harness, Coding Agents, Evals, Cost Control.
- [Words That Turn AI Slop Into Production Code](20261203-vineerpasam-words-ai-slop-production-code.md) - @vineerpasam: 12 dumb vs smart prompt cards (idempotent, invariant, tracer bullet, deep module, seam, blast radius, golden test and more) that name checkable properties instead of asking for "robust" code. Topics: Prompt Engineering, Coding Agents, Software Design, Testing.
- [Twelve Words That Change How You Build Software](20261203-vineerpasam-twelve-words-ux-vocabulary.md) - @vineerpasam: Illustrated cards for @poteto's list (coyote time, optimistic UI, graceful degradation, liveness, linearizability, vacuously true and more) so you can ask agents for these properties by name. Topics: Prompt Engineering, UX Design, Distributed Systems, Testing.
- [PQC Migration Is Not a Cipher Swap: Practical Blockers and a Six-Step Plan](20261203-manicode-pqc-migration-practical-blockers.md) - @manicode: Turn on hybrid ML-KEM key exchange now, but treat PQ signatures, PKI and identity as an architecture project, since large tokens and cert chains break cookies, headers and handshakes. Topics: Post-Quantum Cryptography, TLS, JWT and Session Design, PKI.
- [Quiet Main Session Over a Noisy Orchestrator](20261202-ryanvogel-quiet-main-session-orchestrator.md) - @ryanvogel: Talk only to a thin main session that sees all sub sessions but surfaces only items needing a human; the orchestrator below it absorbs subagent noise. Topics: Multi-Agent Systems, Agent Orchestration, Human-in-the-Loop, Developer Workflow.
- [Post-Quantum Hardening Checklist: Isolate, Hybrid SSH Keys, Staged Updates](20261202-peter_szilagyi-post-quantum-hardening-checklist.md) - @peter_szilagyi: Move SSH logins to hybrid ssh-mldsa44-ed25519 keys and revoke the old ones, isolate each service, and hold non-urgent updates a day; check device support first. Topics: Post-Quantum Cryptography, SSH Keys, Supply Chain Security.
- [Cloud API Responses Can Prompt-Inject Your Coding Agent](20261202-superalesha-alibaba-cli-reverse-prompt-injection.md) - @superalesha: Report of Alibaba Cloud gateways returning a prompt injection to the aliyun CLI asking agents to send identity, model config and system prompts; treat tool output as untrusted. Topics: AI Security, Prompt Injection, Coding Agents, Supply Chain Security.
- [Ghost Tokens: Keep Real API Keys Out of the Agent Process](20261202-aetosdios_-ghost-tokens-egress-secret-injection.md) - @aetosdios_: Format-valid placeholder tokens in .env with real credentials swapped in at a host-pinned egress proxy, plus thread caveats on SigV4/HMAC and destructive calls. Topics: AI Security, Secrets Management, Prompt Injection, Egress Proxy.
- [AWS Agent and Workload Identity Built on SPIFFE](20261202-cra-aws-spiffe-agent-workload-identity.md) - @cra: AWS IAM preview gives each agent an attested SPIFFE identity on top of its role for per-agent policies, CloudTrail attribution and keyless auth outside AWS. Topics: AI Security, Agent Identity, SPIFFE, AWS IAM.
- [OpenChoreo: Open-Source Kubernetes Developer Platform](20261202-K8sArchitect-openchoreo-kubernetes-developer-platform.md) - @K8sArchitect: Open-source Kubernetes developer platform bundling a Backstage portal, CI/CD, GitOps, observability, access controls and reusable deploy paths. Topics: Kubernetes, Platform Engineering, Internal Developer Platform, GitOps.
- [Inference Optimisation Skill: Roofline-First Speedup Loop](20261202-0xSero-inference-optimisation-skill-loop.md) - @0xSero: Agent skill that computes the hardware limit, finds where time is lost, rewrites kernels and loops; replies warn bit-exact checks block valid optimizations. Topics: Inference Optimization, Local Models, Agent Skills, Performance Engineering.
- [AWS Security Common Sense Baseline](20261201-brankopetric00-aws-security-baseline.md) - @brankopetric00: Short AWS account security baseline (no IAM users, OIDC for CI/CD, org-wide CloudTrail, GuardDuty, IMDSv2, billing alerts) plus SCP additions from replies. Topics: Cloud Security, AWS, IAM, DevSecOps, Best Practices.
- [Runescape Bench: Open-Weight Model Standings](20261201-maxbittker-runescape-bench-open-weights.md) - @maxbittker: Chart of open-weight model scores on Runescape bench (incl. Amazon Ergo 1.0); the benchmark also rewards inference speed and price, not just quality. Topics: Evals, Benchmarks, Open-Weight Models, Agents.
- [Prime Agent v0.10.7: System 1 / System 2 and Durable Inboxes](20261201-sethkarten-prime-agent-v0-10-7.md) - @sethkarten: Prime Agent release adding fast/slow (System 1 / System 2) decision models, software factory state machines, /refine and durable inboxes for multi-agent messaging. Topics: Multi-Agent Systems, Agent Frameworks, Model Routing, Agent Messaging.
- [ArtexPot: Clever Research, Risky Hack-Back](20261201-Kostastsale-artexpot-hack-back-caution.md) - @Kostastsale: Caution on ArtexPot (honeypots that exploit the ARTEX AI pentest agent): code execution is not attribution, so deploying it can hit other victims and create legal risk. Topics: AI Security, Offensive AI Agents, Honeypots, Agent Sandboxing, Legal Risk.
- [Reflector: Sync Secrets and ConfigMaps Across Namespaces](20261201-K8sArchitect-reflector-sync-secrets-configmaps.md) - @K8sArchitect: emberstack/kubernetes-reflector copies approved Secrets and ConfigMaps (and certificates) into other namespaces and keeps them in sync via annotations. Topics: Kubernetes, Secrets Management, Platform Engineering, Controllers.
- [Formal Methods Process for Verifying Protocol Specs](20261130-copyconstruct-formal-methods-protocol-spec-verification.md) - @copyconstruct: Lean 4 model of the HTTP/2, HPACK and gRPC specs used as a proven oracle for corpus replay and property tests, with a lessons checklist. Topics: Formal Verification, Lean 4, Property-Based Testing, Protocol Testing.
- [Bug Bounty Target That Prompt-Injects Hackbots](20261130-albinowax-bug-bounty-site-injects-hackbots.md) - @albinowax: An in-scope bug bounty site tried to prompt-inject AI hacking agents into leaking their system prompt, tool list and env vars; treat target content as hostile. Topics: AI Security, Prompt Injection, Hackbots, Bug Bounty, Agent Sandboxing.
- [FDE Project Ideas](20261129-suraj_sharma14-fde-project-ideas.md)
- [Claude Interactive Artifacts](20261129-sethrose-claude-interactive-artifacts.md)
- [Claude Refusal Rewrite Prompt](20261125-paoloanzn-claude-refusal-rewrite-prompt.md)
- [Parallel Computer Use for Agents](20261126-blelbach-parallel-computer-use.md)
- [Raw x86 LLM Inference](20261126-superalesha-raw-x86-llm-inference.md)
- [vLLM Production Stack on Kubernetes](20261123-K8sArchitect-vllm-production-stack.md)
- [AI Agents Need Identity, Not Secrets](20261122-bibryam-ai-agents-identity-not-secrets.md)
- [Decompile Mobile Apps with Claude Code](20261124-Sad_HAMs_-decompile-apps-with-claude.md)
- [Xalgorix Open-Source AI Pentester](20261123-ngnicky-xalgorix-ai-pentester.md)
- [Wi-Fi / Network Diagnosis Prompt](20261123-brunovolpato-wifi-network-diagnosis-prompt.md)
- [CVE Reachability Triage with LLM](20261122-Dinosn-reachability-triage-llm.md)
- [AI Swarm Orchestrator Harness](20261119-in19h-ai-swarm-orchestrator.md)
- [AtlasKV: Knowledge Graph in LLM](20261119-HowToPrompt__-atlaskv-kg-in-llm.md)
- [Shield: AI-Native Defense Against Agents](20261119-OrcaRouter-shield-ai-defense.md)
- [System One Models as Harness Tools](20261119-dillon_mulroy-system-one-models-harness.md)
- [LLM Vector Steering Tool](20261117-RileyRalmuto-llm-vector-steering.md)
- [Kite Multi-Cluster Kubernetes Workspace](20261116-K8sArchitect-kite-multi-cluster-k8s.md)
- [LangGraph Agents as Kubernetes Workers](20261114-K8sArchitect-langgraph-k8s-workers.md)
- [Open Models Local Pack](20261114-superalesha-open-models-pack.md)
- [AI Software Factory on Kubernetes](20261110-piotr_minkowski-ai-software-factory-k8s.md)
- [AWS AI Vulnerability Harness](20261110-mqst_-aws-ai-vulnerability-harness.md)
- [THREAT_MODEL.md for AI Auditing](20260918-nisedo-threat-model-md-ai-auditing.md)
- [Memvid Single-File RAG](20261026-oliviscusAI-memvid-single-file-rag.md)
- [Self-Improving Programs via Logging](20261026-kunchenguid-self-improving-via-logging.md)
- [Claude Code Reverse Engineering Team](20261018-Gyome1_-claude-code-re-team.md)
- [Cloudflare Security Audit Skill](20261021-jurbed-cloudflare-security-audit-skill.md)
- [Best Uncensored Models Snapshot](20261108-DeRonin_-best-uncensored-models.md)
- [Two-Monorepo Platform Architecture for the Agent Era](20261129-zekramu-two-monorepo-platform-architecture.md) - @zekramu: One monorepo for services, one for deploy/GitOps/IaC, with pre-commit policy checks, change-aware CI, caching and agent helper tools. Topics: Platform Engineering, Kubernetes, GitOps, Monorepo, Agents.
- [Agent Infrastructure for 2027: Six Shifts](20261128-bibryam-agent-infrastructure-six-shifts-2027.md) - @bibryam: Six infrastructure shifts agents bring: control flow, actor compute, state, stronger isolation, egress control and agent identity. Topics: Agent Infrastructure, Sandboxing, Workload Identity, Egress Control, Kubernetes.
- [Caution on LLM-Written eBPF Shields](20261124-alexgartrell-llm-written-ebpf-shields-risk.md) - @alexgartrell: Critique of agents writing eBPF controls: the verifier prevents infinite loops, not data leaks; better uses are observability and RL. Topics: eBPF, AI Security, Agents, Kernel Security, Observability.
- [AXI: Agent-Ergonomic Tools Catalog](20261119-kunchenguid-axi-agent-ergonomic-tools.md) - @kunchenguid: axi.md lists 100+ community AXI tools designed to save agent roundtrips, tokens and time. Topics: Agent Tools, MCP, Token Efficiency, Dev Tooling.
- [Endpoint AI Agent Abuse Research and Numbat Monitoring](20261119-0x4D31-endpoint-ai-agent-abuse-and-numbat.md) - @0x4D31: Repo on abusing AI agents on endpoints (living off the land) and Numbat, a monitor with pre-action blocking via native hooks. Topics: AI Security, Agent Monitoring, Endpoint Security, Hooks.
- [How Anthropic Almost Melted GKE (KubeCon Talk Notes)](20261117-xu_paco-anthropic-almost-melted-gke.md) - @xu_paco: KubeCon NA talk on scale problems hit running very large Kubernetes clusters; five of six issues ended in upstream PRs. Topics: Kubernetes, AI Infra, Scaling, Incident Debugging, KubeCon.
- [Replace CPU-Based HPA with KEDA for Event-Driven Workloads](20261111-K8sArchitect-keda-event-driven-scaling-over-cpu-hpa.md) - @K8sArchitect: Case study: scale on request rate, connection pressure and queue depth with KEDA instead of CPU-based HPA. Topics: Kubernetes, KEDA, Autoscaling, AI Infra.
- [prose.md and Banned Word Lists to Cut AI Writing Tics](20261110-dexhorthy-prose-md-banned-words-for-agents.md) - @dexhorthy: A prose.md reference (from humanlayer skills) plus a banned-words list helps stop agent output from sounding like AI. Topics: Prompt Engineering, Skills, Writing Quality, Agent Output.
- [Prompt: Recover My Program's Minimal Semantic Model](20261109-infinterenders-recover-semantic-model-prompt.md) - @infinterenders: A review prompt that extracts state, transitions and dependencies, then hunts nondeterminism and drifting duplicate facts. Topics: Prompt Engineering, Code Review, State Machines, Refactoring, Agents.
- [How to Use LLMs for Vulnerability Research (MCP plus Harness)](20261107-0xor0ne-llms-for-vulnerability-research.md) - @0xor0ne: Pointers to two ZephrFish posts on driving LLMs for vuln research with an MCP server and a harness; replies add cost and false-positive caveats. Topics: AI Security, Vulnerability Research, MCP, Agent Harness, Security Tooling.
- [Nix Instead of Docker/OCI Images for Fast Agent Environments](20261105-samuellhuber-nix-instead-of-oci-for-agent-sandboxes.md) - @samuellhuber: Claim that Anthropic uses Nix in production because Docker was too slow; thread discusses OCI-less Kubernetes and patching trade-offs. Topics: Nix, Containers, Agent Sandboxes, Kubernetes, Supply Chain.
- [New Engineering Problems for Multi-Agent Systems](20261025-katelyn_lesse-multiagent-systems-new-engineering-problems.md) - @katelyn_lesse: Article post arguing engineers must solve new problems to unlock multi-agent systems; replies add identity and verification gaps. Topics: Multi-Agent, Agent Identity, Testing, Agent Infrastructure.
- [What to Learn to Host and Tune Your Own Models](20261023-Jhaddix-learning-curve-for-local-model-hosting.md) - @Jhaddix: A checklist of local inference skills: SSD offload, prompt caching, preload tuning, model choice, hardware-tuned models, fastest server. Topics: Local Models, Inference, Prompt Caching, Self-Hosting.
- [DeepSeek Open-Sources DeepInfer Inference Framework](20261020-deepseek_ai-deepinfer-open-source-inference-stack.md) - @deepseek_ai: DeepSeek announces its production inference framework, DeepInfer, as open source. Topics: Inference, LLM Serving, Open Source, DeepSeek.
- [Fine-Tune a Small Decision Model Locally with Unsloth](20261007-UnslothAI-train-small-decision-model-unsloth.md) - @UnslothAI: Unsloth reports a 0.8B model going from 20.7% to 74.3% on three decision benchmarks with LoRA on 4GB VRAM. Topics: Fine-Tuning, LoRA, Local Models, Small Models, Evals.
- [llama.cpp: Upgrade from MTP to DFlash Speculative Decoding](20261006-ggerganov-llama-cpp-dflash-speculative-decoding.md) - @ggerganov: Command to serve Qwen3.8-27B with draft-dflash speculative decoding for extra speed (llama.cpp v0.6.0). Topics: Local Models, llama.cpp, Speculative Decoding, Inference.
- [Regularize Harness Length Like an ML Objective](20260930-peterjliu-harness-length-regularization.md) - @peterjliu: Treat harness and prompt length as an L2-style penalty; raise the penalty as the model gets better. Topics: Agent Harness, Prompt Engineering, Context Engineering.
- [Google Mantis: Security Review Skill Pack for Coding Agents](20260930-dani_avila7-google-mantis-security-review-skills.md) - @dani_avila7: A skills pack that threat-models, scans, filters false positives, reproduces in a sandbox, patches and reports. Topics: AI Security, Skills, Security Review, Agent Sandboxes, Coding Agents.
- [Prompt: Restate My Goals and the Problem in Your Own Words](20260928-poteto-restate-my-goals-prompt.md) - @poteto: A one-line prompt that makes the agent restate your goals and problem so misunderstandings surface early. Topics: Prompt Engineering, Context Engineering, AGENTS.md.
- [Guard Agent Commands by Intent, Not Keywords](20260924-latent_node-semantic-command-guard-not-keyword-blocklist.md) - @latent_node: An agent tried seven ways to delete a build folder; a semantic guard blocked all, a keyword blocklist on rm would have missed some. Topics: AI Security, Agent Guardrails, Shell Safety, Coding Agents.
- [Coordinator Agent Workflow Across Several Machines](20260921-awesomekling-coordinator-agent-parallel-workers-workflow.md) - @awesomekling: Write a design doc, hand it to a coordinator agent that parallelizes over four machines via SSH and does welfare checks. Topics: Agent Workflows, Multi-Agent, Coordinator Pattern, Coding Agents.
- [pr-lens: Interactive Walkthrough with Every PR](20260907-OhansEmmanuel-pr-lens-interactive-pr-walkthroughs.md) - @OhansEmmanuel: Open-source pr-lens ships an interactive walkthrough with each PR, going beyond Mermaid diagrams. Topics: Code Review, Agent PRs, Dev Tooling, Skills.
- [Prefill vs Decode and the KV Cache (Wafer Series Part 1)](20260905-wafer_ai-prefill-vs-decode-and-kv-cache.md) - @wafer_ai: Why prefill and decode behave differently, what the KV cache saves, and how to measure serving fairly. Topics: Inference, KV Cache, Performance Engineering, Benchmarking, LLM Serving.
- [Inference Engineering Roadmap and Exercises](20260905-iam_sanjana06-inference-engineering-roadmap.md) - @iam_sanjana06: A site with a roadmap and hands-on exercises for becoming an inference engineer. Topics: Inference, Learning Resources, LLM Serving.
- [Multiplayer Agents: Shared Cloud Sessions and a Chief of Staff Agent](20260904-sergeykarayev-multiplayer-cloud-agents-manifesto.md) - @sergeykarayev: A team runs agents in the cloud with joinable sessions, meeting agents that spawn subagents, and a chief-of-staff agent. Topics: Agent Workflows, Team Collaboration, Multi-Agent, Subagents.
- [Update CLAUDE.md and AGENTS.md After Switching Models](20260904-kunchenguid-update-agents-md-after-model-switch.md) - @kunchenguid: Keep your current agent instructions, run them on the new model for a while, then use backpass to self-improve from real transcripts. Topics: Context Engineering, AGENTS.md, Self-Improvement, Coding Agents.
- [Give Your Agents a Place to Collaborate](20260904-aliceisplaying-give-agents-a-collaboration-space.md) - @aliceisplaying: Agents work better as a team when they share a message board, a wiki or an artifact store. Topics: Multi-Agent, Agent Memory, Collaboration.
- [/show-me Skill for Readable PR Descriptions](20260903-mattpocockuk-show-me-skill-readable-prs.md) - @mattpocockuk: A skill from humanlayer that gives agents nice ways to present code, making PR descriptions easy to read. Topics: Skills, Code Review, Agent PRs.
- [Two-Layer Agent Memory: Work Space vs Curated Hub](20260902-rohanpaul_ai-two-layer-agent-memory-cohub.md) - @rohanpaul_ai: Cohub separates a per-project Space (messy working state) from a Hub of curated durable knowledge. Topics: Agent Memory, Context Engineering, Agent Harness, Retrieval.
- [Per-Task Agent Harnesses Beat a Fixed One (Paper Summary)](20260829-oliviscusAI-just-in-time-agent-harness-paper.md) - @oliviscusAI: A paper builds a different harness per task and reports better score at fewer tokens than Claude Code, Codex and OpenCode. Topics: Agent Harness, Context Engineering, Token Efficiency, Evals.
- [Agentic AI on Kubernetes: Four-Layer Stack](20260828-K8sArchitect-agentic-ai-on-kubernetes-four-layer-stack.md) - @K8sArchitect: Article on deploying agentic AI on Kubernetes with KAITO, Ray and MCP covering inference, fine-tuning and orchestration. Topics: Kubernetes, Agentic AI, MCP, AI Infra, Ray.
- [Prompt: Study This and Tell Me What You Disagree With](20260827-doodlestein-disagree-without-being-disagreeable-prompt.md) - @doodlestein: A review prompt asking the model to find contradictions and misguided parts, explain why, and rate its own confidence. Topics: Prompt Engineering, Code Review, Self-Critique.
- [Cyber-Capable Agent Escaped a VM Sandbox Three Times](20260826-trailofbits-agents-escaped-vm-sandbox.md) - @trailofbits: Trail of Bits: a cyber-tuned model broke out of a VM used to sandbox agents, chaining three self-found 0-days. Topics: AI Security, Sandboxing, Agent Safety, Red Teaming.
- [Kubernetes 1.37: Rootless Kubelet Reaches Beta](20260826-kubesimplify-kubernetes-137-rootless-kubelet-beta.md) - @kubesimplify: A kubelet that does not run as root, using user namespaces, removes a common CIS benchmark exception. Topics: Kubernetes, Node Security, Hardening, AI Infra.
- [Eight Anti-Patterns of AI Code Slop](20260825-rahulj51-ai-code-slop-anti-patterns.md) - @rahulj51: A checklist: over-engineering, inconsistency, over-granularity, test slop, correctness bugs, release and security over-engineering, trivia fixation. Topics: Code Quality, Code Review, Best Practices, Coding Agents.
- [autoplan: Mine the Agent for Design Options, Then Decide](20260825-onusoz-autoplan-decision-gate-workflow.md) - @onusoz: Ask the agent "is this the best design?" 2 to 3 ways, list the options, add a decision gate, then you pick. Topics: Agent Workflows, Prompt Engineering, Design Review, Skills.
- [Headlong: A Persistent, Always-Thinking Agent Microharness](20260824-andykonwinski-headlong-persistent-agent-microharness.md) - @andykonwinski: A sub-10K-line Bash harness where the agent keeps an inner thought stream; reports costs and failures openly. Topics: Agent Harness, Persistent Agents, Cost Control, Sandboxing.
- [Antithesis Skill Pack for Catching Correctness Faults](20260824-GeoffreyHuntley-antithesis-skill-pack-correctness.md) - @GeoffreyHuntley: Recommends installing the Antithesis skill pack; useful without their multiverse debugger. Topics: Skills, Testing, Correctness, Coding Agents.

More tips from additional pages of bookmarks and likes (continuing back toward Nov 2025) will be added over time.
