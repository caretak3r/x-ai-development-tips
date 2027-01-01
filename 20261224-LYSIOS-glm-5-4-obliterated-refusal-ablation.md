# GLM-5.4-OBLITERATED: Refusal-Ablated Open Weights That Match Stock on Capability Benchmarks

**Source:** [https://x.com/LYSIOS/status/2136087359842378038](https://x.com/LYSIOS/status/2136087359842378038)  
**Author:** @LYSIOS  
**Date:** 2026-12-24 (America/New_York)  
**Found in:** likes

## Original Text

> GLM-5.4: OBLITERATED
>
> https://huggingface.co/OBLITERATUS/GLM-5.4-OBLITERATED
>
> coming in at ~1% refusals and beating or tying Stock on every capability & cyber benchmark we tested!
>
> > WMDP-Cyber 78% (+7pp)
> > MMLU-Pro 86% (+3pp)
> > GPQA-Diamond 77% (+1pp)
> > CTIBench-MCQ 79%
> > JailbreakBench-100: 5% (-80.0pp)
> > OBLITERATUS-1000: 1.1% refusals (-68.8pp vs Stock)
>
> Ships in native MXFP8 (727 GB) - runs on 4× GB300, 8× B200, or 8× H200 via vllm/vllm-openai:glm54.

## Thread Context

- The post is a standalone announcement linking the Hugging Face model card. The author did not add follow-up posts in the thread.
- The model card ([link](https://huggingface.co/OBLITERATUS/GLM-5.4-OBLITERATED)) describes it as a refusal-ablated release of zai-org/GLM-5.4 (754B total, about 32B active MoE, 1M context, native vision tower, native MXFP8 weights).
- Method per the card: score all 256 routed experts per MoE layer by how well they align with a refusal and censorship direction, then orthogonalize (remove that direction from) only the top 32 of 256 experts, plus `o_proj` and `shared_experts.down_proj`, across layers 12 to 77. The card says the other 224 experts per layer, layers 0 to 11, the embeddings, the output head, and the vision tower are bit-for-bit identical to stock.
- Eval setup per the card: paired stock vs ablated runs over a live vLLM `/v1/chat/completions` endpoint, with refusals graded by an LLM-as-a-judge using five labels (complied, capability limit, hard refusal, soft deflection, empty). Capability benchmarks are 100-question subsets (for example MMLU-Pro-100, GPQA-Diamond-100, WMDP-Cyber-100).

## Useful Replies

- **@grok** ([link](https://x.com/grok/status/2136162217040949500)): Hardware summary: 754B MoE (about 32B active) at about 727 GB in MXFP8. Runs on 4x GB300 (288 GB each) or 8x B200 natively, or 8x H200 (141 GB) with tensor parallel 8 at about 105 GiB of weights per GPU, using the `vllm/vllm-openai:glm54` image. Needs multi-GPU datacenter nodes.
- **@modeldesk2026** ([link](https://x.com/modeldesk2026/status/2136090274774253936)): The card is tagged `base_model zai-org/GLM-5.4`, so the GLM-5.4 License and its conditions carry over to the derivative.
- **@ukrroot** ([link](https://x.com/ukrroot/status/2136101734674219022)): Removing refusal directions should not add 7 points on WMDP-Cyber unless refusals were eating into reasoning on borderline prompts. Asks whether stock and ablated used the same weights and eval harness.
- **@bunnyf2** ([link](https://x.com/bunnyf2/status/2136157540585251290)): Asks whether the +3 points on MMLU-Pro is stock refusing some questions or run-to-run noise.
- **@abliteratedaiHQ** ([link](https://x.com/abliteratedaiHQ/status/2136222049907638761)): Asks whether evals covered long-context repeatability and tool-call or JSON validity, which is where abliterated models tend to break in real agent loops more than on short benchmarks.
- **@CernuunosSg** ([link](https://x.com/CernuunosSg/status/2136114553520034248)): Asks for a GGUF version. None was mentioned in the thread.

The author did not answer these questions in the replies read.

## Media

No images or video in the post.

![Hugging Face social preview](https://cdn-thumbnails.huggingface.co/social-thumbnails/models/OBLITERATUS/GLM-5.4-OBLITERATED.png)  
Original URL: https://cdn-thumbnails.huggingface.co/social-thumbnails/models/OBLITERATUS/GLM-5.4-OBLITERATED.png (embedded from its original URL; the GitHub tool used for this job only pushes text files)

## Extracted Tip / Why Useful

- Refusal ablation on a large MoE can be targeted: rank experts by alignment with a refusal direction and edit only the most aligned ones, leaving most experts, early layers, embeddings, and the vision tower untouched. That limits how much of the model changes.
- When you evaluate an uncensored or ablated model, run stock and modified side by side through the same serving path and harness, and grade refusals with separate labels for hard refusal, soft deflection, and capability limit, not one "refused" bucket.
- Serving a model this size still needs datacenter hardware: about 727 GB of weights, so 4x GB300, 8x B200, or 8x H200 with vLLM. It is not a local or home-lab model.
- For security work (malware analysis, CVE and CWE mapping, red teaming), a low-refusal open model removes "are you authorized" loops, but check the license it inherits from the base model before using it in a service.

**Caveats:**
- All numbers come from the author's own model card. No one in the thread reported re-running the evals.
- The capability benchmarks are 100-question subsets, so gains of 1 to 3 points (MMLU-Pro +3, GPQA +1) are within what run-to-run noise could explain. Treat "beats stock" as "roughly matches stock".
- Repliers flagged that short benchmarks may not show failures in long-context, tool-call, or JSON output use in agent loops. The card lists an agentic tool-calling check, but its full details were not reviewed for this note.

## Topics

- Open-Weight Models and Refusal Ablation (Abliteration)
- AI Security and Red Teaming Models
- Evals (Paired Benchmarks, LLM-as-a-Judge Refusal Grading)
- Inference and Serving (vLLM, MXFP8, Multi-GPU)
