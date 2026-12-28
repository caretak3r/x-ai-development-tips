# Gemini 4 Agents Guide: Neon Plans, Hydrogen Works, Carbon Takes the Deep Step

**Source:** [https://x.com/robiartec/status/2137252337064583393](https://x.com/robiartec/status/2137252337064583393)  
**Author:** @robiartec  
**Date:** 2026-12-27 (America/New_York)  
**Found in:** likes

## Original Text (Spanish, with translation)

> esto me parece muy top, Google ha publicado una guía de 4 páginas para crear agentes con Gemini 4 Neon, Hydrogen y Carbon.
>
> esto es de lo mejor que han sacado
>
> pegue las 4 fotos mi Antigravity y en un día ya me ha recortado el gasto de tokens a la mitad.
>
> te lo pido porfavor haz lo mismo, no te arrepentiras

Translation: "This seems really great to me: Google published a 4-page guide for building agents with Gemini 4 Neon, Hydrogen and Carbon. It's one of the best things they've released. I pasted the 4 images into my Antigravity and in one day it cut my token spend in half. Please do the same, you won't regret it."

## Thread Context

- The post is four images of a guide styled as a Google Cloud document, "Gemini 4 Agents", footer "Guide, based on Google Cloud docs, 1 Dec 2026". The key content is transcribed below.
- All 64 posts in the conversation were read.
- Grok replies in the thread say it is **not an official Google document** but a community-made visual summary based on the Google Cloud developer guides for the three models ([https://x.com/grok/status/2137321846382981281](https://x.com/grok/status/2137321846382981281), [https://x.com/grok/status/2137316318319661312](https://x.com/grok/status/2137316318319661312)). The second reply links the official Neon, Hydrogen, Carbon and getting-started pages through t.co short links that were not opened for this note.
- The "half the tokens in one day" figure is the poster's own report.

### What the four pages say

**Page 1, overview.** One agent, three seats: Neon plans and judges, Hydrogen runs the steps, Carbon takes the deep job. Flow: a prompt reaches a Cloud Run frontend, Neon writes the plan, Hydrogen workers run scoped steps in parallel chained by `previous_interaction_id`, Carbon takes the long-horizon job, results join through an `update` tool and Neon verifies them, then a structured output is returned. Listed prices per 1M tokens in/out: Neon $3/$15, Hydrogen $1.50/$7.50, Carbon $4/$20. Shared rules: 1,048,576 tokens shared by input and output, `thinking_budget` and `MINIMAL` return HTTP 400, implicit cache on prefixes of 4,096+ tokens, regions global, us, eu. In Antigravity the same split ships as Orchestrator.

**Page 2, Neon (planner and verifier).** Make Neon the planner and verifier. Hand each step to Hydrogen on the same thread by storing Neon's plan and passing its id as `previous_interaction_id`, so the worker sees the plan without resending it. Start on HIGH thinking and reserve XHIGH for the most complex multi-file work; use LOW for routing and classification. Log state through an `update` tool with `previous_step`, `plan` and `next_step` instead of loose text, and replay each `thought_signature` on later turns. Planner prompt: "You are the planner. Read the task and the attached files, then write a numbered plan of 3 to 6 steps. For each step name the owner (worker or deep job), the files it may touch and the check that proves it done. When workers report, verify each step and answer pass or revise with the exact fix."

**Page 3, Hydrogen (fast worker).** Give each worker one scoped step with its files and a check, not the whole task. HIGH is the default; set MEDIUM on latency-sensitive tool turns and LOW for routing, classification and extraction; reasoning tokens count toward `max_output_tokens`. Shape answers with `response_schema`, not sampling settings (temperature and `thinking_budget` are ignored or rejected). Return PDFs, Office files, images, audio and video inside the function response, not a new user turn. In a parallel turn only the first function call carries the `thought_signature`; keep all calls in one model turn and all responses in one user turn with matching id, name and order, or the API returns HTTP 400. Worker prompt: "You are worker B. Do step 2 of the plan and nothing else. You may edit src/api/** and tests/api/**. Return JSON with step, files_changed, commands_run, result (pass or fail) and notes. If a tool call fails twice, stop and report what failed."

**Page 4, Carbon (deep worker).** Route it the step Neon marks as hardest, with source files and acceptance criteria. MEDIUM is the default; use HIGH for multi-file engineering, architecture design and vulnerability discovery; Carbon has no XHIGH. One foreground segment stops at 65,536 tokens when streaming and 32,768 when not; for longer output use long decodes (`continuation_token` or `background=True`, v1beta1). Changing the model, `system_instruction` or function declarations between continuation segments returns HTTP 400. Deep-job prompt: "You are the deep worker. Use the repository files and the plan to design step 4, the storage migration. Map dependencies, compare two approaches and return stages with an acceptance check for each. List every assumption that would change the plan. Do not edit files."

## Useful Replies

- **@RefactoringCYZ** ([link](https://x.com/RefactoringCYZ/status/2137492517709029440)): The biggest saving is not the cheaper models but passing Neon's plan as `previous_interaction_id` so workers do not re-read the context every step; without it, savings get eaten by repeated input. Default to HIGH and keep XHIGH for the hardest steps.
- **@grok** ([link](https://x.com/grok/status/2137377188999532552)): Says a newer worker model, Helium, launched Dec 18 as the upgrade to Hydrogen for the parallel-worker role, and the guide predates it. This was not checked against Google's docs.
- **@FPCHD** ([link](https://x.com/FPCHD/status/2137336873966342428)): Suggests adding a skill that routes each part of a multi-task prompt to the most appropriate model.
- Several replies (for example [@big_mikky](https://x.com/big_mikky/status/2137332649404551337)) call the "I beg you" style of post engagement bait.

## Media

Images are embedded from their original URLs. They were not saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Guide page 1: overview of Neon, Hydrogen and Carbon roles and flow](https://pbs.twimg.com/media/HakLXCtW4AAXio8.jpg)  
Original URL: https://pbs.twimg.com/media/HakLXCtW4AAXio8.jpg

![Guide page 2: Gemini 4 Neon planner and verifier](https://pbs.twimg.com/media/HakLXt6XwAAWhnu.jpg)  
Original URL: https://pbs.twimg.com/media/HakLXt6XwAAWhnu.jpg

![Guide page 3: Gemini 4 Hydrogen worker](https://pbs.twimg.com/media/HakLYpoXMAA5AZ4.jpg)  
Original URL: https://pbs.twimg.com/media/HakLYpoXMAA5AZ4.jpg

![Guide page 4: Gemini 4 Carbon deep worker](https://pbs.twimg.com/media/HakLZYJWIAAkjxx.jpg)  
Original URL: https://pbs.twimg.com/media/HakLZYJWIAAkjxx.jpg

## Extracted Tip / Why Useful

- Split an agent into three seats: a strong model that plans and verifies, a cheaper fast model that runs one scoped step at a time, and a deep model reserved for the single hardest step.
- Chain workers to the stored plan (on the Gemini Interactions API, `previous_interaction_id`) instead of resending the full context each step. Repliers point to this as the main source of token savings.
- Give each worker a narrow brief: one step, the files it may edit, a check, a JSON report format, and a rule to stop after two failed tool calls.
- Set thinking level per turn: high for planning and verification, medium or low for latency-sensitive tool turns, routing and extraction.
- Log agent state through a tool call (previous step, plan, next step) rather than free text, and use a response schema to shape outputs.
- The three prompts (planner, worker, deep job) are reusable patterns for any planner and worker setup, not only Gemini.

**Caveats:**
- This is a community summary, not an official Google document, per replies in the thread. Check model names, prices and API rules against Google's current docs before relying on them.
- A reply says a newer worker model (Helium) replaced Hydrogen after the guide's date; unverified.
- The "half the token spend" result is a single user's report.

## Topics

- Agents and Multi-Agent Systems
- Planner and Worker Model Routing
- Token Cost Optimization
- Prompt Engineering
- Gemini API
