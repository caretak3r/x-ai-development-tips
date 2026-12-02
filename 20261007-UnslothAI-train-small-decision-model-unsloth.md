# Fine-Tune a Small Decision Model Locally with Unsloth

**Source:** [https://x.com/UnslothAI/status/2107868866361930236](https://x.com/UnslothAI/status/2107868866361930236)  
**Author:** @UnslothAI  
**Date:** 2026-10-07 (America/New_York)  
**Found in:** bookmarks and likes

## Original Text

> You can now train your own Decision model like Jev locally!
>
> We increased Qwen3.5 0.8B’s aggregate accuracy from 20.7% to 74.3% across 3 decision benchmarks - on just 4GB VRAM.
>
> Turn any LLM like Qwen3.8, Gemma 4 into decision models with our open-source Unsloth repo.
>
> We fine-tuned with a Clef head using Unsloth and LoRA (r=64) for one epoch, increasing downstream accuracy from 30-37% to 78%.
>
> GitHub:
> Guide and Notebooks:

## Thread Context

The post refers to a "Jev" decision-model idea, which could not be verified here. Details below are the numbers as the author states them.

Thread fetch: conversation search returned 0 replies (the post shows 184 direct replies); 0 kept as useful. Replies could not be fetched, so this note works from the post itself.

## Media

Images below are embedded from their original URLs. They could not be uploaded to this repo because the GitHub tool only pushes text; local copies exist for a later binary push.

![photo 1 from the post](https://pbs.twimg.com/media/HUCnWt5bMAAmqLB.jpg)  
Original photo URL: https://pbs.twimg.com/media/HUCnWt5bMAAmqLB.jpg

## Extracted Tip / Why Useful

A small model can be turned into a decision model with LoRA fine-tuning. Reported setup: Qwen3.5 0.8B, a Clef head, LoRA r=64, one epoch, 4GB VRAM. Aggregate accuracy rose from 20.7% to 74.3% across three decision benchmarks, and downstream accuracy from 30-37% to 78%.

Takeaway: before reaching for a big model, try a tiny fine-tuned one for routing or decision steps, then measure on your own benchmark.

**Caveats:**
- Numbers are vendor-reported and not reproduced. The GitHub and notebook links are short URLs that were not opened.

## Topics

- Fine-Tuning
- LoRA
- Local Models
- Small Models
- Evals
