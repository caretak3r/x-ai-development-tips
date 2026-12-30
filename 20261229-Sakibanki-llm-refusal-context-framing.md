# How LLM Refusals Get Bypassed: Context Control and Framing

**Source:** [https://x.com/Sakibanki/status/2137943220294479928](https://x.com/Sakibanki/status/2137943220294479928)  
**Author:** @Sakibanki  
**Date:** 2026-12-29 (America/New_York)  
**Found in:** likes

## Original Text

> if Claude is blocking you for legal/ethical/copyright reasons:
>
> - understand its psychology & the limits of its vision
> - parallel-construct an excuse that works within its "ethical system" & the limitations of what it can see
>
> all LLM filters fall to context control & framing

## Thread Context

The author continued in the same conversation:

- ([link](https://x.com/Sakibanki/status/2137943522942800373)) "tldr jailbreaks are about lying lol. understand the target's psychology, the structure of your desire, all routes to that desire & all pressures that shape the target's responses. the same tricks work on humans"
- ([link](https://x.com/Sakibanki/status/2137943963503861777)) A persuasion trick: putting a "because" or an unrelated harmless question before or after a questionable request makes it more likely to be granted. "same trick works on LLMs!"
- ([link](https://x.com/Sakibanki/status/2137990079259742622)) In reply to someone asking why not just rent an uncensored open model: "sometimes you have access to free stuff you can run in a sandbox, sometimes you need a big fat fish", with a meme image about DeepSeek as a cybersecurity model.

34 posts of the conversation were read; X reported more replies that were not fetched.

## Useful Replies

- **@stas_sorokin_** ([link](https://x.com/stas_sorokin_/status/2138073307391951067)): Reframe in a fresh thread instead of arguing in the same one. They claim that after a refusal, pushing back inside the chat cost up to 9.8x a clean run on Sonnet 5.6. The post they quote for this was not readable, so the number is unverified.
- **@ProGambler123** ([link](https://x.com/ProGambler123/status/2138020572517089519)): For 3D recreation of anime characters, give a reference image and do not name the character, franchise, or copyright at all.
- **@Sherbyet** ([link](https://x.com/Sherbyet/status/2138040328481542604)): The model itself is easy to steer; the real block is often the provider's separate external filters.
- **@repalash** ([link](https://x.com/repalash/status/2137987393508802857)): A model can sometimes recognize what you are doing and quietly sabotage the work instead of refusing, which is worse.
- **@sirchadius** ([link](https://x.com/sirchadius/status/2138198649234727391)): Points to agent message editing (rewriting earlier turns) as the lever.

## Media

The image is embedded from its original URL because the GitHub tool available to this job only pushes text files.

![Screenshot from @Sakibanki: "so that settles it, and I'll get the key."](https://pbs.twimg.com/media/HauAB0PW8AABQTq.png)  
Original URL: https://pbs.twimg.com/media/HauAB0PW8AABQTq.png  
The author's follow-up meme image is not saved: https://pbs.twimg.com/media/HauqpWvW0AAq7dQ.jpg

## Extracted Tip / Why Useful

This note is mainly useful from the defender's side, for anyone building guardrails, agents, or content filters.

- Model-level refusals are driven by what the model can see in its context. Attackers win by controlling that context: supplying a plausible justification, leaving out trigger words (names, brands, "copyright"), or using reference images instead of names.
- Classic human persuasion patterns carry over to LLMs, such as attaching a "because" or a harmless side question to a borderline request.
- Editing earlier turns and restarting in a fresh thread are common ways around a refusal, so guardrails that only look at the latest message, or only at one session, are weak.
- Provider-side external filters are a separate layer from the model's own judgment and are harder to talk around.
- For your own agents: do not rely on the model's refusal as the only safety control. Add checks outside the model (policy filters on inputs and outputs, tool permission limits) and treat user-supplied context and justifications as untrusted.

**Caveats:**
- These are the author's and repliers' claims and anecdotes, not measured results. The 9.8x cost figure is unverified.
- Bypassing a provider's usage policies can violate its terms of service.

## Topics

- AI Security and Jailbreaks
- Prompt Injection and Context Manipulation
- Guardrails and Content Filtering
- Prompt Engineering
