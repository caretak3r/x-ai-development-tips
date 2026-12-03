# Inference Optimisation Skill: Roofline-First Speedup Loop

**Source:** [https://x.com/0xSero/status/2128136519353311279](https://x.com/0xSero/status/2128136519353311279)  
**Author:** @0xSero  
**Date:** 2026-12-02 (America/New_York)  
**Found in:** bookmarks, likes

## Original Text

> Over 100 people have reported 30%-500% throughput improvement in 1 prompt with this skill
>
> Here's how it works
>
> > local ai too slow
> > look inside, can be faster
> > check effective memory bandwidth
> > check kv cache size and active params
> > measure theoretical limit
> > check current speed
> > breaks down where time is lost
> > finds inefficient kernels
> > reduces ops and math
> > checks if faster
> > saves in registry
> > back to step 1
> > loops until fast af

Linked repo: [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill) (not cloned or read for this note).

## Thread Context

Thread fetch: the conversation search returned 50 posts. Author replies in the thread:
- It works anywhere, and he has run it on Omarchy for over a month ([link](https://x.com/0xSero/status/2128146633246286264)).
- To a reply saying you can just tell the agent the goal: agents need structure ([link](https://x.com/0xSero/status/2128171139910467715)), and this loop climbs to 90 to 95 percent of the hardware limits ([link](https://x.com/0xSero/status/2128177306120142873)).
- To @thefp4brain: use exl3-3bpw ([link](https://x.com/0xSero/status/2128146567156637935)).

## Useful Replies

- @sablewick ([link](https://x.com/sablewick/status/2128146456284364872)): the skill's rule "write a bit-exact or tight-tolerance test against the old kernel" is too tight. Kernels are not bit exact across inference engines, so bit-exactness forbids reassociation, different accumulation order and different fusion. In a linked post ([link](https://x.com/sablewick/status/2127982178491384201)) he adds that there are no official perplexity numbers, engines aim for functionally equivalent results, and temperature 0 is generally but not always equivalent across engines.
- @thefp4brain ([link](https://x.com/thefp4brain/status/2128140107555258374)): confirms it helped even after his own optimization rounds (screenshot attached).
- @genoneai ([link](https://x.com/genoneai/status/2128434490272055460)): a 30 to 500 percent spread across 100 people measures their setups, not the prompt; bandwidth and KV cache math are what matter, and the prompt forces you to look at the roofline.
- @Hawkeswatcher ([link](https://x.com/Hawkeswatcher/status/2128285069257396375)): worries a long optimization loop would thermally throttle a small Mac Mini and give misleading numbers.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

[![GitHub social preview for sybil-solutions/inference-optimisation-skill](https://opengraph.githubassets.com/1/sybil-solutions/inference-optimisation-skill)](https://github.com/sybil-solutions/inference-optimisation-skill)  
Original image URL: https://opengraph.githubassets.com/1/sybil-solutions/inference-optimisation-skill

The post itself has no images.

## Extracted Tip / Why Useful

A structured loop for making local inference faster, usable as an agent skill:
1. Compute the theoretical limit first: effective memory bandwidth, KV cache size and active parameters give the roofline.
2. Measure current speed and break down where time is lost.
3. Find inefficient kernels, reduce operations and math, and re-measure.
4. Record each win in a registry and repeat until close to the hardware limit (the author claims 90 to 95 percent).

**Caveats:**
- Reported 30 to 500 percent gains are self-reported and depend on how unoptimized the starting setup was.
- Choose the correctness check carefully: bit-exact comparison to an existing engine blocks valid optimizations; a functional or tolerance check against quality metrics leaves more room.
- Long benchmark loops on small or passively cooled machines can be skewed by thermal throttling.

## Topics

- Inference Optimization
- Local Models
- Agent Skills
- Performance Engineering
- KV Cache
