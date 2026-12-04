# Twelve Words That Change How You Build Software (@poteto's List)

**Source:** [https://x.com/vineerpasam/status/2128435023389081741](https://x.com/vineerpasam/status/2128435023389081741)  
**Author:** @vineerpasam (list by @poteto)  
**Date:** 2026-12-03 (America/New_York)  
**Found in:** likes

## Original Text

> 12 words that change how you build software
>
> list by @poteto

The post is 12 illustrated cards explaining each term with a picture, a plain explanation, "the idea", and everyday examples.

## Thread Context

The list comes from @poteto's post ([link](https://x.com/poteto/status/2128224903812006072), 2026-12-02):

> learn new words. you can only ask for what you can imagine

followed by the 12 terms. The author linked that source in a reply ([link](https://x.com/vineerpasam/status/2128489104912638454)). The conversation search returned more than 100 replies; the first 5 pages (116 posts) were read and the rest were not. The same author later posted a second list aimed at code quality (see [20261203-vineerpasam-words-ai-slop-production-code.md](20261203-vineerpasam-words-ai-slop-production-code.md)).

The 12 ideas, as stated on the cards:
- Coyote Time: build for how people actually behave, not for how the rules say they should (for example Gmail Undo Send, tap areas bigger than the button).
- Hitstop: a pause at the right moment makes an action feel like it mattered.
- Impact Frame: break the pattern for one instant to mark what matters.
- Perceived Latency: people judge speed with their eyes, not a stopwatch; show progress instead of a blank screen.
- Optimistic UI: do not make people wait for an answer you can safely guess; if it fails, quietly undo it.
- Graceful Degradation: when something fails, fail a little, not completely; hide the broken part and keep going.
- Progressive Disclosure: do not make everyone pay for features only a few people need.
- Information Scent: people click what looks closest to their goal, so labels must promise what is behind them.
- Liveness: doing nothing is always safe; a useful system must also move forward.
- Deadlock Freedom: if waiting can form a circle, one day it will; add a rule that breaks it.
- Linearizability: once something is confirmed, the whole system agrees it happened (no device reads the old value).
- Vacuously True: "all passed" means nothing until you know how many there were (for example "all tests passed" when none ran).

## Useful Replies

- @aismith_dev ([link](https://x.com/aismith_dev/status/2128509862854504792)): turned the 12 into a Claude Code skill (MIT) with a rule, a check and code patterns per idea, plus a review checklist an agent runs on a diff. The link was a t.co short link that was not followed for this note.
- @ahmethuseyindok ([link](https://x.com/ahmethuseyindok/status/2128482887951319410)): caveat that optimistic UI and perceived latency tricks can lead an agent to hide bugs instead of fixing them.
- @VibeDoggy ([link](https://x.com/VibeDoggy/status/2128583819032772735)): hiding behavior makes problems harder to diagnose; hiding errors is not helpful.
- @HersiYussuf ([link](https://x.com/HersiYussuf/status/2128535189802598536)): vacuous truth maps directly to AI coding: "all tests pass" can be true when you do not know what the tests are.
- @carranzadanielh ([link](https://x.com/carranzadanielh/status/2128504531109470524)): learning the vocabulary is a big part of steering AI to professional results; precise words direct precise actions.
- @abram2k1 ([link](https://x.com/abram2k1/status/2128493012364013828)): several terms are game development vocabulary rather than general software building.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Card: Coyote Time](https://pbs.twimg.com/media/HYm3_QRbsAAeMno.png)  
Original URL: https://pbs.twimg.com/media/HYm3_QRbsAAeMno.png

![Card: Hitstop](https://pbs.twimg.com/media/HYm4Gi9bQAAiaiJ.png)  
Original URL: https://pbs.twimg.com/media/HYm4Gi9bQAAiaiJ.png

![Card: Impact Frame](https://pbs.twimg.com/media/HYm4HQibkAAtOto.png)  
Original URL: https://pbs.twimg.com/media/HYm4HQibkAAtOto.png

![Card: Perceived Latency](https://pbs.twimg.com/media/HYm4H6gbsAAj23_.png)  
Original URL: https://pbs.twimg.com/media/HYm4H6gbsAAj23_.png

![Card: Optimistic UI](https://pbs.twimg.com/media/HYm4IcPakAAXVBS.png)  
Original URL: https://pbs.twimg.com/media/HYm4IcPakAAXVBS.png

![Card: Graceful Degradation](https://pbs.twimg.com/media/HYm4JDWaoAAH5IA.png)  
Original URL: https://pbs.twimg.com/media/HYm4JDWaoAAH5IA.png

![Card: Progressive Disclosure](https://pbs.twimg.com/media/HYm4JphbwAA6CHk.png)  
Original URL: https://pbs.twimg.com/media/HYm4JphbwAA6CHk.png

![Card: Information Scent](https://pbs.twimg.com/media/HYm4KLfbIAEcajH.png)  
Original URL: https://pbs.twimg.com/media/HYm4KLfbIAEcajH.png

![Card: Liveness](https://pbs.twimg.com/media/HYm4Kq3akAAH0KE.png)  
Original URL: https://pbs.twimg.com/media/HYm4Kq3akAAH0KE.png

![Card: Deadlock Freedom](https://pbs.twimg.com/media/HYm4LQObIAAjQDt.png)  
Original URL: https://pbs.twimg.com/media/HYm4LQObIAAjQDt.png

![Card: Linearizability](https://pbs.twimg.com/media/HYm4L2NbwAA5JMY.png)  
Original URL: https://pbs.twimg.com/media/HYm4L2NbwAA5JMY.png

![Card: Vacuously True](https://pbs.twimg.com/media/HYm4NGGa8AEvk22.png)  
Original URL: https://pbs.twimg.com/media/HYm4NGGa8AEvk22.png

## Extracted Tip / Why Useful

"You can only ask for what you can imagine." Knowing the names of UX and distributed systems properties lets you ask an agent for them directly and review for them:
- For product feel, ask for coyote time (forgiving late input), optimistic UI with rollback, visible progress instead of spinners, graceful degradation, and progressive disclosure.
- For backend correctness, ask for liveness, deadlock freedom and linearizability where they matter, and state them as requirements the agent must explain how it meets.
- For verification, watch for vacuous truth: an agent reporting "all tests passed" or "no errors" should also report how many tests ran and whether logging was on.
- A useful pattern from the replies: turn a vocabulary list into a skill with a rule and a check per term, then have the agent review its diff against it.

**Caveats:**
- Optimistic UI and perceived latency tricks change what users see; they must not hide real failures from users or from the agent.
- Some terms (hitstop, impact frame) mostly apply to games and interactive UI.

## Topics

- Prompt Engineering
- Context Engineering
- UX Design
- Distributed Systems
- Testing
- Coding Agents
