# Prefill vs Decode and the KV Cache (Wafer Series Part 1)

**Source:** [https://x.com/wafer_ai/status/2096104615876190598](https://x.com/wafer_ai/status/2096104615876190598)  
**Author:** @wafer_ai  
**Date:** 2026-09-05 (America/New_York)  
**Found in:** likes

## Original Text

> we launched the most comprehensive ai performance engineering repo in the world last week
>
> now we'll be doing a deep dive on every single resource
>
> this is Wafer's AI Performance Engineering Series
>
> save this as your starting point. links in thread 🧵
>
> Part 1: Prefill vs Decode
>
> a causal autoregressive Transformer computes next-token logits from the supplied prefix. a decoding policy selects one token and appends it before the model predicts the next.
>
> in a conventional causal decoder, each position attends only to itself and earlier positions. appending a token adds no allowed input to old positions. in evaluation mode, with the prefix, weights, mask and positional computation fixed, the old representations remain reusable.
>
> the KV cache stores earlier positions' per-layer keys and values for reuse in later forwards.
>
> prefill processes the known prompt under a causal mask and saves each ...

*(Excerpt. Open the source link for the full post.)*

## Thread Context

Wafer's AI Performance Engineering Series, Part 1 of a thread, from a repo of performance resources. Later parts were not fetched.

Thread fetch: conversation search returned 0 replies (the post shows 16 direct replies); 0 kept as useful. Replies could not be fetched, so this note works from the post itself.

## Media

Images below are embedded from their original URLs. They could not be uploaded to this repo because the GitHub tool only pushes text; local copies exist for a later binary push.

![photo 1 from the post](https://pbs.twimg.com/media/HRbOMMvawAA-JrE.jpg)  
Original photo URL: https://pbs.twimg.com/media/HRbOMMvawAA-JrE.jpg

## Extracted Tip / Why Useful

Prefill processes the known prompt in parallel and saves each layer's keys and values; decode adds one new token row per active request. The KV cache avoids recomputing prefix work, which makes projection and MLP work linear in output length, but attention over the growing context stays quadratic.

Measurement advice: pick a target for the workload (cost per completed work for offline jobs; low time to first token and steady token intervals for chat). For a serving comparison, fix prompt and output lengths and concurrency, then measure client time to first token, intervals between later tokens, and total tokens over a common window. Keep model-only prefill timing separate from queueing and delivery. Aggregate token rate alone does not show whether one user's answer arrives sooner.

**Caveats:**
- The post says these work counts do not establish a measured latency improvement. Chunked prefill and speculative generation are out of scope of the example.

## Topics

- Inference
- KV Cache
- Performance Engineering
- Benchmarking
- LLM Serving
