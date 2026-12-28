# Agentic Factory: One Job Model Across Claude Code, Codex, Antigravity and OpenCode

**Source:** [https://x.com/sermakarevich/status/2137083683886727541](https://x.com/sermakarevich/status/2137083683886727541)  
**Author:** @sermakarevich  
**Date:** 2026-12-27 (America/New_York)  
**Found in:** likes  
**Repo:** [sermakarevich/agentic_factory](https://github.com/sermakarevich/agentic_factory) (linked in the author's follow-up post, [https://x.com/sermakarevich/status/2137083794016629134](https://x.com/sermakarevich/status/2137083794016629134))

## Original Text

> And here is my agentic factory setup, also harness agnostic.
>
> Few interesting tricks with session id to make harness native session continuation after restart and auto compaction to avoid hitting context limits.

## Thread Context

- The post carries one diagram (transcribed below). The author's first reply links the repo.
- All 43 posts in the conversation were read. The author answered several questions in the replies; the useful answers are summarized below.
- In one answer the author links an older post of his listing how the setup evolved ([https://x.com/sermakarevich/status/2100197711370707128](https://x.com/sermakarevich/status/2100197711370707128)). That older post was not read for this note.

### What the diagram shows

Title: "Agentic factory makes four harnesses look the same, so the same job can run on any of them."

1. **Harnesses.** Claude Code, Codex, Antigravity and OpenCode each have their own way to report progress, create a session, shorten (compact) a session, start a run, hand in the answer, finish, and report a problem (for example `--session-id` and `--autocompact` in Claude Code, `thread/start` and `thread/compact/start` in Codex, `session.create` and `session.compact` in OpenCode).
2. **Adapters.** One adapter per harness translates commands and messages in both directions.
3. **Abstractions.** A shared vocabulary: Event (one step of the run), session_id (known before try 1 and kept in every retry), autocompact (at 150,000 tokens, summarize then continue), Job (prompt, model, folder, limits), structured_output (JSON that fits the asked format), JobResult (tokens, cost, time, tool calls) and JobFailed (limit, stall, crash, timeout).
4. **Job path, the same for every harness.** Session first (created before the first try so a retry has something to continue), Queue (waits in Temporal for a free harness slot), Run (long sessions are shortened; a run is stopped if silent, slow or too long), Retry (after an error or limit, wait and continue in the same session, not from the start, up to 5 tries), Check (the answer must fit the format; one reminder if missing), Record (every event, token and report goes to Postgres).
5. **Workflows built from jobs.** Single worker, chain, fan-out, dynamic fan-out (the first worker lists the parts and each part gets its own job), check and fix, score and filter (a scoring model scores results or jobs vote), and nested workflows.
6. Footnote: only Claude Code can limit which tools a job may use; Codex is asked to shorten a session only before a retry, not during a run; in Claude Code only the session ID exists in advance.

## Useful Replies

- **@sermakarevich** answering @dragonhound ([link](https://x.com/sermakarevich/status/2137123890266878186), [link](https://x.com/sermakarevich/status/2137113691573420488)): Runs get interrupted by network issues, provider outages or local problems, so being able to continue a job from the failed step, and from where the worker stopped, is what makes resuming worthwhile. Resuming rescues runs unless the task is too large, which is why he decomposes everything and uses dynamic fan-out.
- **@sermakarevich** answering @jan_ruettinger ([link](https://x.com/sermakarevich/status/2137150317313826839)): The only moving part is dynamic fan-out, where the workflow starts more or fewer identical workers that each process a chunk (for example distillation, random forest or research workflows).
- **@sermakarevich** answering @thoughtsreB ([link](https://x.com/sermakarevich/status/2137150667013886121)): Score and filter is mostly for picking the top X out of Y candidates; it is not required.
- **@sermakarevich** answering @jaywulab ([link](https://x.com/sermakarevich/status/2137410419853832233)): Compaction is just the harness's native auto compaction.
- **@sermakarevich** answering @ArmyOfRobots ([link](https://x.com/sermakarevich/status/2137132001522229674)): The setup grew over a year from need: todo lists with manual iterations, then automated iterations in Python, then beads, and so on.
- **@sermakarevich** answering @davibraga ([link](https://x.com/sermakarevich/status/2137163386810933518)): He also uses herdr, which works at the terminal level across harnesses, while this factory works at the conversation level.
- **@sha_sujin** ([link](https://x.com/sha_sujin/status/2137421645631685030)): Argues harness-agnostic is the right default because the harness alone can move a coding benchmark score by about 11 points on the same model weights. This number is the replier's claim and was not checked.
- **@jaywulab** ([link](https://x.com/jaywulab/status/2137412739090022699)) and **@SunnyRaestays** ([link](https://x.com/SunnyRaestays/status/2137353029720621135)): Open questions on whether native compaction drops something the job needed, such as the exact failing command mid-debug. No answer was posted.

## Media

Images are embedded from their original URLs. They were not saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

### Agentic factory diagram

![Agentic factory diagram: harnesses, adapters, abstractions, job path and workflows](https://pbs.twimg.com/media/HahxgheacAAK7WC.png)  
Original URL: https://pbs.twimg.com/media/HahxgheacAAK7WC.png

### Repository preview

[![sermakarevich/agentic_factory](https://opengraph.githubassets.com/1/sermakarevich/agentic_factory)](https://github.com/sermakarevich/agentic_factory)  
Original URL: https://opengraph.githubassets.com/1/sermakarevich/agentic_factory

## Extracted Tip / Why Useful

- To run agent jobs on several harnesses, define one job model (job, event, session, result, failure) and write a thin adapter per harness, so the queue, retries, checks and logging do not care which harness runs the job.
- Create the session before the first attempt and keep its ID for every retry. A retry then continues the same session instead of starting over, which makes restarts after network or provider failures cheap.
- Compact long sessions at a token threshold (the diagram uses 150,000 tokens) using the harness's own compaction, so long jobs do not hit the context limit.
- Stop runs that go silent, slow or too long, retry with a cap (5 tries in the diagram), and check that the final answer fits a structured format, with one reminder before failing.
- Record every event, token count and result in a database so cost and failures can be reviewed later.
- Keep tasks small enough to resume. The author relies on decomposition and dynamic fan-out so a failed piece can be retried on its own.

**Caveats:**
- Harnesses differ: only Claude Code can restrict tools per job and lets you set the session ID in advance; Codex compaction is only triggered before a retry.
- Whether native compaction loses important details (like the failing command during debugging) was asked in the replies and not answered.

## Topics

- Coding Agents and Workflows
- Agent Orchestration and Harness Engineering
- Context Management and Compaction
- Reliability, Retries and Resumable Jobs
