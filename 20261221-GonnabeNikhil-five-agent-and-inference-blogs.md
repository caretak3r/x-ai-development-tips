# Five Essential Agent and LLM Inference Engineering Blogs

**Source:** [https://x.com/GonnabeNikhil/status/2134898224972665178](https://x.com/GonnabeNikhil/status/2134898224972665178)  
**Author:** @GonnabeNikhil  
**Date:** 2026-12-21 (America/New_York)  
**Found in:** likes  
**Related post:** [Five Essential AI Systems Engineering Blogs](20261221-GonnabeNikhil-five-ai-systems-engineering-blogs.md)

## Original Text

> Jokes apart,
>
> If you're into AI engineering, agents or LLM infra, these are 5 blogs worth bookmarking.
>
> Not the usual AI wrapper tutorials. Actual engineering stuff from people building these systems.
>
> 1. Anthropic: Building Effective Agents
> Probably the best starting point for understanding agent loops, workflows and when you actually need an agent. Also explains why keeping things simple works surprisingly well.
> https://www.anthropic.com/research/building-effective-agents
>
> 2. Cognition: Don't Build Multi-Agents
> Pretty interesting take on why multi-agent architectures can fail, context sharing and how seemingly independent agent decisions affect each other.
> https://cognition.com/blog/dont-build-multi-agents
>
> 3. Anthropic: Effective Harnesses for Long-Running Agents
> How do you make an agent work for hours without losing track of what it's doing? Covers context windows, persistent state and incremental progress across sessions.
> https://www.anthropic.com/research/effective-harnesses-for-long-running-agents
>
> 4. NVIDIA: Mastering LLM Techniques, Inference Optimization
> Prefill, decode, KV cache, memory bandwidth, continuous batching, FlashAttention and speculative decoding.
> https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/
>
> 5. OpenAI: Harness Engineering
> An engineering experiment where an entire software product was built using coding agents. Covers feedback loops, observability, architectural constraints and technical debt.
> https://openai.com/index/harness-engineering/

## Thread Context

- Companion post to @GonnabeNikhil's second list of 5 AI systems blogs posted two minutes later ([20261221-GonnabeNikhil-five-ai-systems-engineering-blogs.md](20261221-GonnabeNikhil-five-ai-systems-engineering-blogs.md)).
- In replies, @GonnabeNikhil agreed with adding the vLLM PagedAttention writeup for KV cache optimization ([link](https://x.com/GonnabeNikhil/status/2134907704355500403)) and praised Anthropic's harness loop design ([link](https://x.com/GonnabeNikhil/status/2134910649952260318)).

## Useful Replies

- **@TaiHengj14** ([link](https://x.com/TaiHengj14/status/2134905956068979014)): Recommended adding the vLLM PagedAttention writeup, noting that eliminating KV cache fragmentation drives 2x to 4x serving throughput gains and directly affects how you size context windows in production.
- **@ByAxionova** ([link](https://x.com/ByAxionova/status/2134909715482067095)) and **@surlymochan** ([link](https://x.com/surlymochan/status/2134909369708146864)): Reinforced that Anthropic's "Building Effective Agents" remains the best baseline because most agent failures are workflow design failures, and a simple loop with clean tools routinely outperforms overcomplicated routing frameworks.

## Extracted Tip / Why Useful

- Ground your agent and inference architecture decisions in primary engineering writeups rather than framework hype:
  1. Start with simple workflows and clean tool loops before reaching for complex agent frameworks ([Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)).
  2. Be cautious with multi-agent splits because fragmented context and conflicting sub-agent decisions frequently cause silent failures ([Cognition: Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents)).
  3. For multi-hour coding or ops tasks, design explicit persistent state and incremental progress checkpoints across sessions ([Anthropic: Effective Harnesses for Long-Running Agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)).
  4. Learn the full inference stack from prefill/decode and KV cache bandwidth to continuous batching, FlashAttention, and speculative decoding ([NVIDIA: Mastering LLM Techniques](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/)).
  5. Invest in feedback loops, observability, and enforceable architectural constraints when scaling coding agents ([OpenAI: Harness Engineering](https://openai.com/index/harness-engineering/)).

**Caveats:**
- As a curated reading list, the actionable specifics require reading the linked articles directly (which were not fetched in this run).

## Topics

- Agent Architecture and Harnesses
- Multi-Agent Tradeoffs
- LLM Inference Optimization
- Coding Agents and Engineering Practices
