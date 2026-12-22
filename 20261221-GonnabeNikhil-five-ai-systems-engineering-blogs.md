# Five Essential AI Systems Engineering Blogs: Determinism, Code Mode, Multi-Agent Scaling, Async Batching, and Tool Design

**Source:** [https://x.com/GonnabeNikhil/status/2134898895620882519](https://x.com/GonnabeNikhil/status/2134898895620882519)  
**Author:** @GonnabeNikhil  
**Date:** 2026-12-21 (America/New_York)  
**Found in:** bookmarks and likes  
**Related post:** [Five Essential Agent and LLM Inference Engineering Blogs](20261221-GonnabeNikhil-five-agent-and-inference-blogs.md)

## Original Text

> Do yourself a favour and spend some time reading actual engineering blogs instead of scrolling through AI news all day.
>
> Found some pretty interesting reads around agents, inference and AI systems that are worth going down the rabbit hole for.
>
> 1. Thinking Machines Lab: Defeating Nondeterminism in LLM Inference
> Ever wondered why LLMs can give different outputs even at temperature 0? Turns out dynamic batch sizes, floating point operations and GPU kernels have a lot to do with it.
> https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
>
> 2. Cloudflare: Code Mode
> Instead of making an LLM call MCP tools one by one, what if you just let it write code that calls those tools? Interesting approach to reducing unnecessary context consumption and handling complex tool interactions.
> https://blog.cloudflare.com/code-mode/
>
> 3. Cursor: Scaling Long-Running Autonomous Coding
> They experimented with hundreds of concurrent coding agents to build a browser from scratch. The interesting part isn't even the browser. It's how their initial coordination mechanisms failed, how agents got stuck and what they changed in the architecture.
> https://cursor.com/blog/scaling-agents
>
> 4. Hugging Face: Unlocking Asynchronicity in Continuous Batching
> Even with continuous batching, your expensive GPU can sit idle waiting for the CPU. This one goes into profiling, asynchronous scheduling and overlapping CPU and GPU workloads to improve inference throughput.
> https://huggingface.co/blog/continuous_async
>
> 5. Anthropic: Writing Effective Tools for AI Agents
> Giving your agent more tools doesn't necessarily make it better. Tool descriptions, response formats, token consumption, namespacing and evaluations matter way more than people realise.
> https://www.anthropic.com/research/writing-tools-for-agents

## Thread Context

- Posted two minutes after @GonnabeNikhil's companion list of 5 agent/inference blogs ([20261221-GonnabeNikhil-five-agent-and-inference-blogs.md](20261221-GonnabeNikhil-five-agent-and-inference-blogs.md)).
- The author emphasized that engineering postmortems and failed experiments often teach more than polished final architecture diagrams.

## Useful Replies

- **@RegularJoe_Ceo** ([link](https://x.com/RegularJoe_Ceo/status/2135022116580036951)): Noted that even after eliminating dynamic-batch variance (as in the Thinking Machines post), moving across different GPU models or driver versions can still shift LLM outputs at temperature 0.
- **@mshayan05** ([link](https://x.com/mshayan05/status/2134930412954943947)): Recommended adding the vLLM PagedAttention paper because GPU memory, not compute, usually determines serving concurrency.
- **@lingerdev** ([link](https://x.com/lingerdev/status/2134973509550121319)): Recommended adding Anthropic's "Effective Context Engineering" post as a key explainer for why agents lose track on long-horizon tasks.
- **@mmisbbahh** ([link](https://x.com/mmisbbahh/status/2134912115093696687)): Highlighted Cloudflare's Code Mode as a cleaner alternative to dumping huge MCP tool schemas into context.

## Extracted Tip / Why Useful

- Use this 5-post reading list as a deep reference on real production bottlenecks in AI systems:
  1. **Inference determinism:** Expect temperature-0 drift under dynamic batching (and across GPU models or driver versions); read [Thinking Machines Lab](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) when reproducibility matters.
  2. **Tool orchestration:** When MCP schemas bloat context or workflows require chaining many tool calls, consider letting the model write code that invokes tools ([Cloudflare Code Mode](https://blog.cloudflare.com/code-mode/)).
  3. **Multi-agent coordination:** Study how naive coordination fails under high concurrency before scaling autonomous coding fleets ([Cursor Scaling Agents](https://cursor.com/blog/scaling-agents)).
  4. **GPU utilization:** Profile CPU-side scheduling stalls even when continuous batching is enabled, and overlap CPU scheduling with GPU execution ([Hugging Face Continuous Async](https://huggingface.co/blog/continuous_async)).
  5. **Tool design:** Optimize tool descriptions, namespacing, and compact response formats rather than simply adding more tools ([Anthropic Writing Tools for Agents](https://www.anthropic.com/research/writing-tools-for-agents)).

**Caveats:**
- The post is a curated index; the underlying engineering details and benchmarks live in the five linked articles, which were not individually fetched in this run.

## Topics

- Coding Agents and Tool Design
- LLM Inference and Serving
- MCP and Code Mode
- Multi-Agent Architecture
- AI Systems Engineering
