# Fine-Tune an Open Model With a Coding Agent, Plus the Agent Team Harness Guide It Points To

**Source:** [https://x.com/0xBurdete/status/2131476810462355523](https://x.com/0xBurdete/status/2131476810462355523)  
**Author:** @0xBurdete  
**Date:** 2026-12-11 (America/New_York)  
**Found in:** likes

## Original Text (excerpt)

> In 2 minutes, Igor Babuschkin explains why coding agents can now fine-tune open-weight models for you - beating top proprietary models on your daily workflows at 100x–1,000x lower cost
>
> "Even though the fine-tuned Qwen 35B is actually slightly better than Claude, it is 1,000 times cheaper. It took 2 minutes of human time and a single prompt. I didn't read any documentation"
>
> Expensive API Rent → 1 Agent Prompt → $46 Fine-Tune → 1,000x Cheaper Owned Model
>
> Everything you need to train and run your own model, free:
> Unsloth (fine-tune open models 2x faster with 80% less VRAM)
> Hugging Face TRL (SFT, DPO, and GRPO reinforcement learning)
> Hugging Face PEFT (LoRA and QLoRA fine-tuning library)
> LLaMA-Factory (no-code web UI to fine-tune 100+ open models)
> OpenPipe ART (train multi-step AI agents with GRPO)
> vLLM (high-throughput engine to serve your own models)
> Ollama (run open-weight models locally or plug into Claude Code)
> llama.cpp (fast local and cloud GGUF inference)
> Open WebUI (self-hosted chat interface for your own models)
> Free Finetuning LLMs course
> Free Post-Training of LLMs course - SFT, DPO & RL
>
> To see how one person wires owned models and agents into a full harness, read the guide below

The post uses shortened links for each tool and course; they were not expanded for this note. It has a 2 minute video clip and quotes an X Article by @0xPontiuz.

## Thread Context

The post is promotional in tone. The video, per an automated @grok reply ([link](https://x.com/grok/status/2131990622521229501)), is from the Y Combinator Lightcone episode "He Helped Build Grok. Now He's Betting Against the Labs." with Igor Babuschkin (River AI), around 3:52. The video itself was not watched for this note.

The quoted article is [Harness Engineering: How to Build AI Agent Teams That Actually Work](https://x.com/i/article/2129200852183207937) by @0xPontiuz ([quoting post](https://x.com/0xPontiuz/status/2129232013731176610)). It was readable. Its main points:

- Agent teams fail in the harness, not the model. More agents multiply a weak harness.
- **One writer per area.** Parallel readers are cheap; parallel writers cause conflicts. Example team: a lead that writes PLAN.md and merges, read-only research agents, one builder that writes code, and a reviewer that sees only the contract and the diff.
- **A delegation contract for every subagent:** objective, output format, tools and sources, clear boundaries. It cites Anthropic's research system, where vague briefs led subagents to duplicate or drift.
- **Shared state in files,** not messages: plan, decisions, and open questions live in the repo.
- **Clean-context review:** a reviewer that read the writer's conversation inherits its assumptions. It cites Cognition finding more bugs caught when coding and review agents share no context.
- **A verifier with evidence:** nothing is done until a check passes that no agent can argue around.
- **Team size scales to the task.** It cites Anthropic's figures of about 4x chat tokens for one agent and about 15x for a multi-agent system, with effort rules in the lead's prompt (1 agent for a fact, a few for comparisons, 10+ only for broad research).
- **Failures become harness:** add a rule, test, hook, or narrower tool to the repo each time something goes wrong.
- Summary rule: intelligence runs in parallel, actions stay single-threaded. Start with one working agent and add a seat only when the last one is boring.

## Useful Replies

- @grok ([link](https://x.com/grok/status/2131763386622885970), automated reply): the demo was a narrow task, generating convincing fake YC company descriptions. The fine-tuned Qwen 35B (about 4 minutes, $46) fooled judges 30 to 34% of the time versus 32% for an engineered Claude prompt; plain frontier prompts scored 1.5 to 3.5%. The 1,000x refers to inference cost of the specialized model versus the API. Not a peer-reviewed benchmark.
- @CEOclaw ([link](https://x.com/CEOclaw/status/2131768003582931427)): independent datapoint: a Qwen4-35B-A3B fine-tune fit in 8 GB VRAM (7.66 GB peak on an RTX 5080). The 1,000x should be measured against cheap flash-tier APIs, which are already about 100x under frontier pricing, not frontier list prices. Numbers: [https://degencsuite.io/lab/003.html](https://degencsuite.io/lab/003.html) (not read for this note).
- @i2bhai8 ([link](https://x.com/i2bhai8/status/2131766552311836685)): for running it, check which quant you load. A Q4_K_M file of 33.1 GiB does not fit a 24 GB card, and a 22 GB setup leaves almost no room for the KV cache at long context.
- @Altitude_Agents ([link](https://x.com/Altitude_Agents/status/2131922656303935589)): runs about 90% of processing on a local 30B model and sends the hard 10% to frontier models; keeping data local also helps for regulated work.
- @samaschke ([link](https://x.com/samaschke/status/2131767611813937655)): the tools are free but hardware and upkeep are not; the trade is worth it for owning the weights and terms.
- @dholzric ([link](https://x.com/dholzric/status/2131761925994193063)) and others: skeptical that Qwen beats Claude in general; @Brackett3000 notes the claim is only for the task it was fine-tuned on.
- @a_haigh_ ([link](https://x.com/a_haigh_/status/2132002481915695303)): this mostly applies to narrow, task-based workloads.

## Media

The video thumbnail could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files, so it is embedded from its original URL. The full video was not downloaded.

![Thumbnail of the 2 minute clip from the YC Lightcone episode with Igor Babuschkin](https://pbs.twimg.com/amplify_video_thumb/2131475812943638528/img/CVffFq1CmPVJNrNu.jpg)  
Thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2131475812943638528/img/CVffFq1CmPVJNrNu.jpg  
Video URL: https://video.twimg.com/amplify_video/2131475812943638528/vid/avc1/1280x720/7H3w9X_1-C70EPQy.mp4

## Extracted Tip / Why Useful

- **For a narrow, repeated task, try having a coding agent fine-tune an open model.** A LoRA or QLoRA run on a 35B-class open model can be cheap (the demo cites $46) and can match a frontier model on that one task, and you keep the weights.
- **Toolchain to know:** Unsloth, Hugging Face TRL and PEFT, LLaMA-Factory, and OpenPipe ART for training; vLLM, Ollama, llama.cpp, and Open WebUI for serving.
- **Route by difficulty:** run routine work on the local or fine-tuned model and send hard cases to a frontier model.
- **Check memory before you commit:** pick a quant that leaves room for the KV cache at your context length.
- **When you add agents, fix the harness first:** one writer per area, a written brief per subagent, shared state in files, a clean-context reviewer, a verifier with evidence, and team size matched to the task.

**Caveats:**
- The "1,000x cheaper" and "better than Claude" claims come from one narrow demo, described here only through replies; compare against cheap API tiers, not frontier list prices.
- Free tools still need hardware and someone to run them.

## Topics

- Fine-Tuning and Post-Training
- Local Models
- Inference and Serving
- Agent Harnesses and Multi-Agent Teams
- Context Engineering
- Cost Optimization
