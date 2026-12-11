# Local Open-Weight Model Starter Guide: Models, Quant Sizes and Runtimes

**Source:** [https://x.com/dubidubabap/status/2131054340744118714](https://x.com/dubidubabap/status/2131054340744118714)  
**Author:** @dubidubabap  
**Date:** 2026-12-10 (America/New_York)  
**Found in:** likes

## Original Text

The post is a long Korean-language guide titled (translated) "High-performance open-weight AI models and uncensored model downloads, complete roundup (2026.12.11)". Translated excerpt of the opening:

> Regulation of open-weight AI models has started to be seriously discussed in the US. On December 9, a bipartisan bill called the TRACE Act was introduced in the House. Its main point is identity checks for users who upload or download powerful AI models developed in countries the US classifies as adversaries, such as China, on platforms like Hugging Face and GitHub. The bill has not passed, but the need to reduce dependence on specific companies' AI services and build an independent AI environment is growing.

The rest is a reference list, summarized below with the links from the post.

## Thread Context

The conversation search returned a long thread of replies, most of them thanks, bookmarking, or arguments about the bill and about Chinese models. The author's own replies were thank-you notes, plus one answer that you can ask an AI to install and run the tools for you.

### Models listed in the post

Uncensored or abliterated variants (sizes are the author's figures):

- Qwen4-35B-A3B Uncensored Heretic V2: general reasoning, coding, agents, multilingual. MoE. About 25 GB at Q4, about 36 GB with extra files. [Hugging Face](https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v2-GGUF)
- Qwen3.8-27B Abliterated: Korean, writing, research, coding. 27B dense, about 17 GB at Q4. [Hugging Face](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF)
- Qwen3-Coder-Next 80B Uncensored Heretic: coding focused, about 3B active per token, about 45 to 50 GB at Q4, can run split across GPU and system RAM. [Hugging Face](https://huggingface.co/llmfan46/Qwen3-Coder-Next-Uncensored-Heretic-GGUF)
- Ornith 1.5 9B Uncensored: lightweight general model, about 5.7 GB at Q4 and 9.6 GB at Q8. [Hugging Face](https://huggingface.co/mradermacher/Ornith-1.5-9B-uncensored-GGUF)
- Qwen3.8-Flash-Next Abliterated: large general model, about 76 to 84 GB at IQ3, for large RAM or unified memory systems. [Hugging Face](https://huggingface.co/SC117/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF)

Official open-weight models: [Kimi K3.1 Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro), [DeepSeek V4.1 Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017), [GLM-5.3 Flash](https://huggingface.co/zai-org/GLM-5.3-Flash), [Qwen3.8 Flash Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next), [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B), [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B), [Qwen3-Coder-Next](https://huggingface.co/Qwen/Qwen3-Coder-Next), [GPT-OSS 120B](https://huggingface.co/openai/gpt-oss-120b), [GPT-OSS 20B](https://huggingface.co/openai/gpt-oss-20b). The author notes very large models need hundreds of GB to TBs of storage, and individuals should realistically start at 9B to 35B.

Repositories for uncensored and quantized variants: [Huihui AI](https://huggingface.co/huihui-ai), [OS-Software](https://huggingface.co/OS-Software), [DavidAU](https://huggingface.co/DavidAU), [HauhauCS](https://huggingface.co/HauhauCS), [mradermacher](https://huggingface.co/mradermacher), [Unsloth](https://huggingface.co/unsloth), and [abliterated models by downloads](https://huggingface.co/models?other=abliterated&sort=downloads).

### Hardware guide from the post (GPU VRAM plus system RAM together)

- 8 GB VRAM: 7B to 9B
- 12 GB VRAM: 9B to 14B
- 16 GB VRAM: 14B, or 27B to 35B with RAM offload
- 24 GB VRAM: 27B to 35B quantized
- 32 GB VRAM: 30B class at high-quality quantization
- 64 GB RAM: some 70B to 80B at Q4
- 128 GB RAM: some 100B to 120B quantized
- 256 GB or more unified memory: some very large models

Actual fit and speed depend on architecture, quantization level, memory bandwidth, context length and the runtime.

### Which file to download

GGUF is the convenient format for local use, and quantization cuts memory use. BF16 is near-original precision (for archiving and further work), Q8 is high quality, Q6 favors quality, Q5 balances, Q4 is the general recommendation, Q3 saves memory, Q2 is extreme savings. Start testing with Q4_K_M. For long-term keeping, also save the original Safetensors weights, tokenizer, config files and license.

## Useful Replies

- @andycufari ([link](https://x.com/andycufari/status/2131188541086433734)): Qwen4 35B runs at good speed in 6 to 16 GB of VRAM with offload to RAM, using "strata" as the inference engine. The reply gives no link or further detail on strata.
- @heyloopin ([link](https://x.com/heyloopin/status/2131283711673180203)), translated: the longer the list, the harder it is to choose. For work use, check first how well a model fits your own files and report formats, not the benchmark table.
- @dvdr16x ([link](https://x.com/dvdr16x/status/2131159600292667432), [link](https://x.com/dvdr16x/status/2131280129921798301)): selected models can also be converted to run on laptop NPU chips, and they are working on running GGUF models on Pixel phone Tensor chips.
- @ntn_labs ([link](https://x.com/ntn_labs/status/2131163402449899608)) and @RWilles28932 ([link](https://x.com/RWilles28932/status/2131318415360942230)) raised trust concerns about running models from foreign vendors: whether a model or its tooling phones home, and whether update paths could be used to disable it.

## Media

The post has no images or video. It links these GitHub repos for local runtimes. Their social preview images are embedded from their original URLs because the GitHub tool available to this job only pushes text files. No repository code was fetched. The post also links [LM Studio](https://lmstudio.ai/) (recommended for beginners, GUI) and [Ollama](https://ollama.com/) (simple local runs plus an API).

[![ggml-org/llama.cpp social preview](https://opengraph.githubassets.com/1/ggml-org/llama.cpp)](https://github.com/ggml-org/llama.cpp)  
llama.cpp: detailed settings and efficient inference. Repo: https://github.com/ggml-org/llama.cpp (preview image: https://opengraph.githubassets.com/1/ggml-org/llama.cpp)

[![open-webui/open-webui social preview](https://opengraph.githubassets.com/1/open-webui/open-webui)](https://github.com/open-webui/open-webui)  
Open WebUI: a ChatGPT-like local interface. Repo: https://github.com/open-webui/open-webui (preview image: https://opengraph.githubassets.com/1/open-webui/open-webui)

[![anomalyco/opencode social preview](https://opengraph.githubassets.com/1/anomalyco/opencode)](https://github.com/anomalyco/opencode)  
OpenCode: an AI coding agent. Repo: https://github.com/anomalyco/opencode (preview image: https://opengraph.githubassets.com/1/anomalyco/opencode)

[![SillyTavern/SillyTavern social preview](https://opengraph.githubassets.com/1/SillyTavern/SillyTavern)](https://github.com/SillyTavern/SillyTavern)  
SillyTavern: fiction, characters and creative writing. Repo: https://github.com/SillyTavern/SillyTavern (preview image: https://opengraph.githubassets.com/1/SillyTavern/SillyTavern)

[![vllm-project/vllm social preview](https://opengraph.githubassets.com/1/vllm-project/vllm)](https://github.com/vllm-project/vllm)  
vLLM: high-performance inference server. Repo: https://github.com/vllm-project/vllm (preview image: https://opengraph.githubassets.com/1/vllm-project/vllm)

[![sgl-project/sglang social preview](https://opengraph.githubassets.com/1/sgl-project/sglang)](https://github.com/sgl-project/sglang)  
SGLang: high-performance inference framework. Repo: https://github.com/sgl-project/sglang (preview image: https://opengraph.githubassets.com/1/sgl-project/sglang)

## Extracted Tip / Why Useful

A practical starting checklist for running models locally:

- **Size the model to your memory.** Use the VRAM and RAM table above as a rough guide, and remember MoE models with few active parameters (such as 35B-A3B or 80B with about 3B active) can run with part of the model offloaded to system RAM.
- **Start with GGUF at Q4_K_M,** then move up (Q5, Q6, Q8) if quality matters and memory allows, or down (Q3) if it does not fit.
- **Pick a runtime by use:** LM Studio for a GUI, Ollama for a simple local API, llama.cpp for fine control, Open WebUI for a chat interface, OpenCode for a coding agent, and vLLM or SGLang for high-throughput serving.
- **Archive the originals, not just quants.** Keep the Safetensors weights, tokenizer, configs and license, since uncensored and quantized variants are derived from them.
- **Test against your own work,** such as your files and report formats, before trusting benchmark rankings.

**Caveats:**
- The author warns that uncensored, abliterated and Heretic variants are modified weights whose reasoning, accuracy and stability can degrade, so keep the official originals too.
- Model sizes and hardware ranges are the author's approximations.
- The TRACE Act framing is the author's summary of a bill that had not passed at the time of the post. This note does not verify it.
- Replies raise supply-chain trust concerns about third-party and foreign model weights. Check the source of any weights you run.

## Topics

- Local Models
- Quantization and GGUF
- Inference and Serving
- Open-Weight Models
- Hardware Sizing
