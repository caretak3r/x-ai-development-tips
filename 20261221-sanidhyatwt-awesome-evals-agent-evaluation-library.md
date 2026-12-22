# Awesome Evals: Curated Agent Evaluation Library and Practical Eval Design Lessons

**Source:** [https://x.com/sanidhyatwt/status/2134919522390102051](https://x.com/sanidhyatwt/status/2134919522390102051)  
**Author:** @sanidhyatwt  
**Date:** 2026-12-21 (America/New_York)  
**Found in:** likes  
**Code:** [benchflow-ai/awesome-evals](https://github.com/benchflow-ai/awesome-evals)

## Original Text

> best place to learn agent evals right now
>
> wish i'd found this sooner
>
> https://github.com/benchflow-ai/awesome-evals

## Thread Context

- The post points to `benchflow-ai/awesome-evals`, a curated repository of papers, blogs, talks, tools, and benchmarks for building and evaluating AI agents, maintained by BenchFlow.
- @sanidhyatwt agreed with a reply highlighting DeepEval, Langfuse evals, and LiveKit evals as additional practical options ([link](https://x.com/sanidhyatwt/status/2134956226341748915)).

## Useful Replies

- **@MayukhSam** ([link](https://x.com/MayukhSam/status/2134947488704720955)): Recommended DeepEval, Langfuse evals, and LiveKit evals as strong hands-on evaluation frameworks, noting in a follow-up ([link](https://x.com/MayukhSam/status/2134987079331541322)) that they use Langfuse to trace and score production agent conversations.
- **@NicoHao4s** ([link](https://x.com/NicoHao4s/status/2134928827579240891)): Warned that curated reading lists save less time than 3 worked examples with expected outputs, and advised structuring each eval case around three concrete artifacts: input, tool trace, and pass condition.
- **@NicoHao4s** ([link](https://x.com/NicoHao4s/status/2134973304964522118)): Added a sharp failure mode: the hardest part of agent evals is making them fail for the right reason. Half of their initial evals passed green while the agent silently executed the same write twice because nothing asserted idempotency.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

### Linked Repository Preview

[![benchflow-ai/awesome-evals repository preview](https://opengraph.githubassets.com/ea4d8e2c71140b8d189c4d6cdbf8e58cb433b858440410c3bbcb0f3cd0440fba/benchflow-ai/awesome-evals)](https://github.com/benchflow-ai/awesome-evals)  
Preview image URL: https://opengraph.githubassets.com/ea4d8e2c71140b8d189c4d6cdbf8e58cb433b858440410c3bbcb0f3cd0440fba/benchflow-ai/awesome-evals

## Extracted Tip / Why Useful

- Use [benchflow-ai/awesome-evals](https://github.com/benchflow-ai/awesome-evals) as a reference index for agent evaluation papers, benchmarks, and tooling, alongside practical frameworks like DeepEval, Langfuse evals, and LiveKit evals.
- Turn reading into working evals immediately by defining each test case with three elements: the input, the expected tool-call trace, and an explicit pass condition.
- Assert side effects and idempotency (such as verifying a write tool was called once, not twice), not just final answer text; otherwise an eval suite can stay green while the agent silently corrupts state.

**Caveats:**
- Curated lists can turn into passive bookmark queues if you do not pair them with a small set of real trace-based regression evals from your own agent.

## Topics

- Agent Evals and Benchmarks
- Observability and Tracing
- Agent Reliability and Idempotency
- Developer Tooling
