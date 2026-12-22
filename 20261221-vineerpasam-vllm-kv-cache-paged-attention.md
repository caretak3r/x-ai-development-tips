# How vLLM Fixes GPU Memory Waste: KV Cache, PagedAttention, Prefix Caching, and Continuous Batching

**Source:** [https://x.com/vineerpasam/status/2135094237184368759](https://x.com/vineerpasam/status/2135094237184368759)  
**Author:** @vineerpasam  
**Date:** 2026-12-21 (America/New_York)  
**Found in:** likes

## Original Text

> vLLM is one of the most important things to understand in AI right now:

(Followed by an 8-slide visual explainer covering GPU memory limits, KV cache sizing, static reservation waste, PagedAttention, prefix caching, and continuous batching.)

## Thread Context

- The post consists of 8 sequential diagrams explaining why self-hosted LLMs run out of GPU memory under concurrency even though model weights stay fixed (about 140 GB for Llama 3 70B).
- Slide 2 and Slide 3 explain the KV cache (saved per-token intermediate state): a 4,096-token chat takes about 1.3 GB on Llama 3 70B and must live in GPU HBM because the GPU reads all of it on every generated token. Split across 8x 80 GB GPUs (17.5 GB weights + 3 GB overhead + 59.5 GB KV cache per GPU), there is room for roughly 354 full-length chats.
- Slide 4 cites Kwon et al. showing that naive static reservation (allocating the maximum context window up front for every request) leaves only 20% to 40% of KV cache memory holding real tokens while the rest sits empty.
- Slides 5 to 8 walk through vLLM's three fixes: PagedAttention (allocating KV cache in fixed blocks of 16 or 64 tokens via a block table so blocks do not need to be contiguous), prefix caching (hashing blocks with their preceding tokens so shared system prompts are stored once, where 1,000 shared tokens cost 0.33 GB once instead of 42 GB across 128 users), and continuous batching (freeing blocks and admitting a waiting request on the very next decode step after any request finishes).

## Useful Replies

- **@iamsamthakur011** ([link](https://x.com/iamsamthakur011/status/2135244128594374994)): Highlighted that PagedAttention is the core breakthrough because KV cache fragmentation was what killed serving throughput.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Slide 1: Why GPU memory fills up as concurrent users grow](https://pbs.twimg.com/media/HaFgmtzaUAALV8H.jpg)  
Original URL: https://pbs.twimg.com/media/HaFgmtzaUAALV8H.jpg

![Slide 2: What fills GPU memory (KV cache per chat)](https://pbs.twimg.com/media/HaFgn8dbIAABRdA.png)  
Original URL: https://pbs.twimg.com/media/HaFgn8dbIAABRdA.png

![Slide 3: Why KV cache must stay in GPU HBM instead of a database](https://pbs.twimg.com/media/HaFgoqbaAAAnJz4.jpg)  
Original URL: https://pbs.twimg.com/media/HaFgoqbaAAAnJz4.jpg

![Slide 4: How static context reservation wastes 60% to 80% of KV cache](https://pbs.twimg.com/media/HaFgpsnawAATtyp.jpg)  
Original URL: https://pbs.twimg.com/media/HaFgpsnawAATtyp.jpg

![Slide 5: Overview of the three wastes vLLM fixes](https://pbs.twimg.com/media/HaFgqZHboAAuCUN.jpg)  
Original URL: https://pbs.twimg.com/media/HaFgqZHboAAuCUN.jpg

![Slide 6: Fix 1 - PagedAttention block allocation](https://pbs.twimg.com/media/HaFgrL6a8AAuYEh.jpg)  
Original URL: https://pbs.twimg.com/media/HaFgrL6a8AAuYEh.jpg

![Slide 7: Fix 2 - Prefix caching for shared system instructions](https://pbs.twimg.com/media/HaFgr8SbcAISzyt.jpg)  
Original URL: https://pbs.twimg.com/media/HaFgr8SbcAISzyt.jpg

![Slide 8: Fix 3 - Continuous batching per decode step](https://pbs.twimg.com/media/HaFgsm1aMAA1YF0.jpg)  
Original URL: https://pbs.twimg.com/media/HaFgsm1aMAA1YF0.jpg

## Extracted Tip / Why Useful

- When self-hosting LLMs for concurrent users, GPU memory (specifically KV cache capacity and fragmentation) usually caps throughput before compute does. Use an inference server like vLLM (which exposes an OpenAI-compatible API) to get PagedAttention, prefix caching, and continuous batching without changing the model.
- Always place static system instructions, tool schemas, and shared context at the very beginning of the prompt. Because prefix caching hashes each block together with all preceding tokens, placing dynamic values like a user name, session ID, or current timestamp at the top of the prompt invalidates prefix sharing for everything that follows.
- Size your serving cluster around realistic active KV cache usage rather than naive max-context multiplication, since paged block allocation only wastes the trailing slots of each request's final block.

**Caveats:**
- As Slide 8 notes, if you only call hosted APIs like OpenAI or Anthropic, the provider handles PagedAttention and continuous batching for you (though prompt prefix ordering still matters for hosted prompt caching).
- Numbers in the slides (140 GB weights, 1.3 GB per 4,096-token chat, 354 chats across 8x 80 GB GPUs) are illustrative for Llama 3 70B and vary by model architecture, quantization, and GQA configuration.

## Topics

- LLM Inference and Serving
- vLLM and PagedAttention
- Prompt Caching and KV Cache
- AI Infrastructure and GPU Capacity
