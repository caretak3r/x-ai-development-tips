# What Makes a Strong Infrastructure Engineer, With or Without LLMs

**Source:** [https://x.com/copyconstruct/status/2132668049908232574](https://x.com/copyconstruct/status/2132668049908232574)  
**Author:** @copyconstruct  
**Date:** 2026-12-14 (America/New_York)  
**Found in:** likes

## Original Text

> To be a really good infrastructure engineer, IMO you need:
>
> - a solid grasp of the fundamentals
> - an intuitive knack for sensing how things can fail
> - endless curiosity
> - a non-trivial amount of paranoia
>
> This remains true with or without LLMs, and with or without infinite tokens

## Thread Context

A single post with no continuation from the author. The conversation had 21 posts when read. Most replies agreed or asked how to build failure intuition before years of on-call (for example @spar_raj and @jai_kora); those questions got no answer in the thread. The useful replies turned "paranoia" into concrete habits.

## Useful Replies

- @jus_eng_njainam ([link](https://x.com/jus_eng_njainam/status/2132670372294386103)): infinite tokens make paranoia cheaper to act on. Have the agent write the failure-mode list and the rollback plan before it writes the code.
- @RoyR3b3llo ([link](https://x.com/RoyR3b3llo/status/2132709056020381945)): failure sensing is what on-call builds. Ask "what happens when this dependency is slow, not down?" before shipping. An LLM can write the config, but a person still owns that question at 3 AM.
- @JuggleIM ([link](https://x.com/JuggleIM/status/2132776194315530583)): aim paranoia at dependencies. If a call times out after the other side already did the work, is a retry safe? Decide that up front and make the operation idempotent where it is not.
- @randomfrequency ([link](https://x.com/randomfrequency/status/2132733015579361617)): think like an attacker and about how things break, not the happy path. Example given: "Queues without timeouts have one in 2037 with 32 bit time_t."
- @distractedIq69 ([link](https://x.com/distractedIq69/status/2132711222130933774)): the same applies to frontend work: ask what happens when a request is slow, fails, or comes back empty.

## Media

The post has no images or video.

## Extracted Tip / Why Useful

- **The core skills of infrastructure work do not change with AI:** fundamentals, a feel for failure modes, curiosity, and healthy paranoia.
- **Use agents to make paranoia cheap.** Before code is written, ask the agent for a failure-mode list and a rollback plan, then review them.
- **Turn worry into design checks:** for every dependency ask what happens when it is slow (not just down), when a call times out after the remote side finished, and whether a retry is safe. Make non-idempotent operations idempotent.
- **Check timeouts and edge cases outside the happy path**, such as queues without timeouts and 32-bit time_t limits.

**Caveats:**
- This is an opinion post. The replies are individual practitioners' habits, not measured results.

## Topics

- Infrastructure and SRE Best Practices
- Reliability and Failure Modes
- Idempotency and Retries
- Coding Agents
