# llama.cpp: Upgrade from MTP to DFlash Speculative Decoding

**Source:** [https://x.com/ggerganov/status/2107462737211056421](https://x.com/ggerganov/status/2107462737211056421)  
**Author:** @ggerganov  
**Date:** 2026-10-06 (America/New_York)  
**Found in:** likes

## Original Text

> If you are using Qwen3.8-27B + MTP, make sure to upgrade to DFlash for extra speed:
>
> llama serve -hf ggml-org/Qwen3.8-27B-GGUF --spec-type draft-dflash --spec-draft-n-max 7
>
> Requires the latest llama.cpp v0.6.0

## Thread Context

Quoting his own earlier post, which used the draft-mtp setting.

Thread fetch: conversation search returned 0 replies (the post shows 39 direct replies); 0 kept as useful. Replies could not be fetched, so this note works from the post itself.

## Extracted Tip / Why Useful

If you serve Qwen3.8-27B with MTP, switch to DFlash for more speed. Run: `llama serve -hf ggml-org/Qwen3.8-27B-GGUF --spec-type draft-dflash --spec-draft-n-max 7`. It needs llama.cpp v0.6.0 or newer.

Earlier version for comparison: `llama serve -hf ggml-org/Qwen3.8-27B-GGUF --spec-type draft-mtp`.

**Caveats:**
- No speed numbers were given. Benchmark on your own hardware and prompts before switching.

## Links

- His earlier post (draft-mtp): https://x.com/ggerganov/status/2088312667253391546

## Topics

- Local Models
- llama.cpp
- Speculative Decoding
- Inference
