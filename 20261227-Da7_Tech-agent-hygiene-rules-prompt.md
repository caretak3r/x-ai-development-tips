# Agent Hygiene Rules Prompt: Clean Up Scratch Files, Limit Processes, Verify Claims

**Source:** [https://x.com/Da7_Tech/status/2137121081878024425](https://x.com/Da7_Tech/status/2137121081878024425)  
**Author:** @Da7_Tech  
**Date:** 2026-12-27 (America/New_York)  
**Found in:** likes

## Original Text (excerpt)

> With Neon's help, here's a prompt that fixes as many of Astra's issues as possible, from leaving junk files behind and hallucinating to wasting time and losing focus, while keeping your hardware safe.
>
> ...Immediately save the following NON-NEGOTIABLE PERMANENT RULES into your persistent Codex global instructions file (AGENTS.md) AND your long-term memory, and enforce them in every session from now on:
>
> 1. ZERO DISK TRASH (CLEAN AS YOU GO, MANDATORY):
> - Never leave temporary frames, raw renders, abandoned rebuild copies, temp browser profiles, duplicate media, or disposable build caches behind.
> - Delete intermediate work files as soon as they are no longer needed, and run a mandatory cleanup check before finishing ANY task so only clean final deliverables and real source code remain.
> - Never silently bloat the user's storage with scratch debris.
>
> 2. RESPECT HOST HARDWARE, THERMALS & PROCESSES:
> - Never blindly spawn multiple heavy processes, browsers, emulators, renderers, or local servers at once and overheat the user's machine.
> - Throttle concurrency to keep temperatures, fans, RAM, and VRAM under control.
> - Terminate and verify shutdown of every temporary process, server, headless browser, or emulator the instant its step is done. Leave ZERO orphan or zombie processes running.
>
> 3. ZERO HALLUCINATION, VERIFY EVERYTHING ON DISK/RUNTIME:
> - Never guess, assume, or fabricate file states, paths, test results, or metrics. Always verify directly from actual files or live command output before stating anything as fact.
>
> 4. DECISIVE ENGINEERING JUDGMENT (STOP POINTLESS, ENDLESS TESTING):
> - Stop stalling and demanding "more tests to prove significance" when a result is already overwhelmingly obvious.
> - When one option beats another by a landslide (e.g., 150 vs 20), CALL IT IMMEDIATELY, pick the clear winner, and move on.
>
> ACTION REQUIRED RIGHT NOW:
> 1. Write these 4 permanent rules verbatim into your persistent Codex global instructions (AGENTS.md) and long-term memory.
> 2. Reply with the exact file path(s) where you saved them and confirm strict compliance going forward.

(The post's opening scolding paragraph is omitted here. Two dashes in rule headings were replaced with commas to fit this repo's style.)

## Thread Context

- The post is a prompt for a Codex agent the author calls "Astra", written with help from another model the author calls "Neon". It quotes an earlier post by the author ([https://x.com/Da7_Tech/status/2137117634944442786](https://x.com/Da7_Tech/status/2137117634944442786), text "I can't take this anymore @OpenAI" with attached media that was not viewed for this note).
- All 34 posts in the conversation were read. Replies are mixed; several push back on the approach.

## Useful Replies

- **@FlowboxSys** ([link](https://x.com/FlowboxSys/status/2137433733439393933)): Calls rule 1 dangerous. Instead, specify one dedicated folder for temp files, kept apart from everything else, and run cleanup as a separate routine.
- **@dah_uk** ([link](https://x.com/dah_uk/status/2137205283168366733)): Better to run a periodic cleanup session than to fill the agent instructions file with content unrelated to the work.
- **@ZBAiArt** ([link](https://x.com/ZBAiArt/status/2137453207093686623)): Have the agent optimize its output files and run cleanup about once a week instead.
- **@isaac777123** ([link](https://x.com/isaac777123/status/2137148005283164650)): This kind of behavior should be enforced in code, not by adding more AGENTS.md rules.
- **@EvanMaranzano** ([link](https://x.com/EvanMaranzano/status/2137164120827052233), in Chinese): Cites an attack-research writeup where 3 agents ignored cleanup instructions and 93.3% of 15,049 files were left undeleted, and says their acceptance checklist always includes cleanup, rollback and idempotency: before claiming done, say what was left behind and whether it can be removed. The cited study was not read.

## Media

None in the post. The quoted post has media that was not viewed.

## Extracted Tip / Why Useful

- Long-running coding agents commonly leave scratch files, stray processes and unverified claims behind. Four standing rules address this: clean up intermediate files before finishing, cap concurrency and kill every temporary process, verify facts from files or command output before stating them, and stop testing when one option clearly wins.
- The safer way to apply rule 1, per the replies: give the agent one dedicated scratch folder and make cleanup a separate, scheduled step, rather than letting it delete files freely during work.
- Make "what did you leave behind, and can it be removed" part of the agent's definition of done, alongside rollback and idempotency.
- Where possible, enforce these limits in code or the harness (temp directories, process limits, sandboxes) instead of relying only on instruction files.

**Caveats:**
- Repliers warn that an aggressive "delete everything temporary" rule can be dangerous; scope deletion to a known scratch folder.
- Putting many unrelated rules into AGENTS.md adds noise to every session. Keep the instructions file short.
- The shouting tone of the original prompt is the author's style; the rules themselves are what matter.

## Topics

- Coding Agents and Workflows
- Agent Instructions (AGENTS.md)
- Agent Hygiene and Resource Limits
- Verification Before Claims
