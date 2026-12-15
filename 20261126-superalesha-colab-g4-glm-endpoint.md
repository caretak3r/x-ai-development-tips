# Use the Colab G4 GPU in a Google AI Plan as a Private Model Endpoint for Your Coding Harness

**Source:** [https://x.com/superalesha/status/2126011712692224264](https://x.com/superalesha/status/2126011712692224264)  
**Author:** @superalesha  
**Date:** 2026-11-26 (America/New_York)  
**Found in:** likes

## Original Text

> If you pay for a Gemini or Google AI subscription, you're sitting on a 96 GB RTX PRO 6000 Blackwell in Colab and probably haven't touched it.
>
> 1 script launches GLM-5.3-Flash Uncensored (321B) at 102 tok/s in ~10 minutes and gives you a local API endpoint for your coding harness.
>
> Google bundles Colab compute units straight into Google AI plans, and a G4 instance (RTX PRO 6000 Blackwell 96 GB + 176 GB RAM + Zen 5 EPYC) only burns 10.05 CU/hr. That's cheaper than H100 (~18.05 CU/hr) with 16 GB more VRAM:
>
> - Google AI Pro ($20/mo, 200 CU): ~20 hours
> - Google AI Ultra 5x ($100/mo, 1,000 CU): ~99 hours
> - Google AI Ultra 20x ($200/mo, 2,000 CU): ~199 hours
>
> I tested 3 public abliterated EXL3 tiers on Project Maya + DFlash2 and packed them into 1 launcher with SSH port forwarding to 127.0.0.1:18100 (OpenAI /v1 and Anthropic /v1/messages, with tool calls, thinking, vision, and 0 refusals):
>
> - 2.51 bpw (default, 98.1 GiB, 131K ctx): 102.3 tok/s decode, 1,190 / 2,255 tok/s prefill (~10 min cold start, ~22s warm)
> - 2.51 bpw at 262K ctx: 98.9 tok/s decode
> - 3.05 bpw (117.5 GiB, 131K ctx): 89.0 tok/s decode
> - 4.05 bpw (153.8 GiB, 131K ctx): 71.8 tok/s decode
>
> It prints your local URL, port, model ID, and ready-to-paste snippets for Claude Code, Codex, or OpenCode as soon as the tunnel is live, and ships with stop(.)sh so you don't burn units while idle. Link to the repo in the reply.

## Thread Context

The author's first reply: "Repo, scripts, and tuned Maya configs (2.51, 3.05, 4.05 bpw)" at [https://github.com/alesha-pro/tools/tree/main/colab-g4-glm53](https://github.com/alesha-pro/tools/tree/main/colab-g4-glm53) ([link](https://x.com/superalesha/status/2126011716135952685)). The repository code was not opened for this note.

Author follow-ups in the thread:
- Use it responsibly, only for your own projects, and follow Google's rules ([link](https://x.com/superalesha/status/2126033042149969935)).
- Later the script was updated: it waits in a loop with polite backoff retries until it gets a GPU, then sends keep-alive pings so Google does not drop the session for idle timeout. "The main thing is DON'T FORGET YOU EVEN STARTED THIS!!!" ([link](https://x.com/superalesha/status/2126084927376818349)).
- G4 GPUs are sometimes unavailable; then you wait ([link](https://x.com/superalesha/status/2126023032460443697)). After the post spread, the author said he could not get a G4 himself ([link](https://x.com/superalesha/status/2126055189769801742)).
- Google allocates around 250 GB of SSD, so DeepSeek does not fit ([link](https://x.com/superalesha/status/2126032443857576390)).
- Asked about privacy: "100% private (except google ofc)" ([link](https://x.com/superalesha/status/2126064401132511732)).

The conversation had over 100 replies; the search returned 113 posts plus all of the author's own replies, so a few early replies may not have been read.

## Useful Replies

- @xocr137 ([link](https://x.com/xocr137/status/2126268998878962087)): reported no capacity anymore; A100 or RTX 6000 is almost impossible to get on Pro, and Ultra may get priority.
- @ShibaDogshit ([link](https://x.com/ShibaDogshit/status/2126288442837368923)): on the AI Pro plan the Blackwell runtime was always busy for them.
- @Hellozsoza ([link](https://x.com/Hellozsoza/status/2126313923984957869)): on the Google AI Plus plan they got nothing beyond the normal free Colab limits.

## Media

The video thumbnail and the repository preview image could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files, so they are embedded from their original URLs. The full video was not downloaded.

![Thumbnail of the launcher demo video](https://pbs.twimg.com/amplify_video_thumb/2126011426414243840/img/7027i0o09sB-uD9v.jpg)  
Thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2126011426414243840/img/7027i0o09sB-uD9v.jpg  
Video URL: https://video.twimg.com/amplify_video/2126011426414243840/vid/avc1/1086x794/qiASCGuM-wcfXB9K.mp4

[![alesha-pro/tools repository preview](https://opengraph.githubassets.com/1/alesha-pro/tools)](https://github.com/alesha-pro/tools/tree/main/colab-g4-glm53)  
Preview image URL: https://opengraph.githubassets.com/1/alesha-pro/tools

## Extracted Tip / Why Useful

- **Google AI Pro and Ultra plans include Colab compute units**, and per the post a G4 runtime (RTX PRO 6000 Blackwell, 96 GB VRAM) costs about 10.05 CU per hour, so Pro's 200 CU is about 20 GPU hours a month.
- **You can serve a large open model there and tunnel it to localhost** (127.0.0.1:18100 in the launcher) with OpenAI-style and Anthropic-style endpoints, then point Claude Code, Codex, OpenCode, or another harness at it.
- **Pick the quant tier for your context and speed needs:** lower bpw is faster and fits longer context; higher bpw needs more memory and decodes slower (102 vs 72 tok/s across the tiers listed).
- **Always stop the runtime when idle.** The launcher ships a stop script, and the updated version keeps the session alive while it runs, so forgetting it burns units.
- **Plan for availability:** G4 capacity can be scarce, especially on Pro, so the script retries with backoff until a GPU frees up.

**Caveats:**
- Several replies say the G4 runtime was busy or not offered on their plan (Pro or Plus) after the post spread, so the hours above may not be usable in practice.
- The default model in the post is an "uncensored" (abliterated) build; the author asks people to stay within Google's terms of service.
- Speed numbers are the author's own tests. Prompts and outputs pass through Google's infrastructure.
- Disk is about 250 GB, which rules out the largest models.

## Topics

- Inference and Serving
- Cloud GPUs and Cost Optimization
- Local Model Endpoints for Coding Harnesses
- Quantization (EXL3)
