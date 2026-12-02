# Coordinator Agent Workflow Across Several Machines

**Source:** [https://x.com/awesomekling/status/2102089363631059199](https://x.com/awesomekling/status/2102089363631059199)  
**Author:** @awesomekling  
**Date:** 2026-09-21 (America/New_York)  
**Found in:** likes

## Original Text

> My current agentic coding workflow for larger projects (simplified):
>
> 1. Spend 10-30 minutes crafting a design document.
> 2. Hand it to a coordinator agent (frontier model with maxed-out reasoning)
> 3. Tell coordinator to parallelize the work over 4 separate computers via SSH (because I work on a browser and rebuilds/tests are very CPU+RAM intensive)
> 4. Tell coordinator to do regular welfare checks on all workers in case someone gets stuck/crash-loops/etc.
> 5. Let them cook.
>
> Projects frequently take days, not minutes or hours. I don't really steer. I just check in every now and then to see how things are going. Mostly because I get curious.
>
> While this goes on, I do e-mails, meetings, and little bug fixes that can be wrapped up in minutes.
>
> I loved software development before AI, and I love it even more now. It's insanely cool that anyone can now operate at an altitude that previously ...

*(Excerpt. Open the source link for the full post.)*

## Thread Context

@awesomekling describes how he works on large projects such as a browser, where rebuilds and tests need a lot of CPU and RAM.

Thread fetch: conversation search returned 0 replies (the post shows 102 direct replies); 0 kept as useful. Replies could not be fetched, so this note works from the post itself.

## Extracted Tip / Why Useful

1) Spend 10 to 30 minutes on a design document. 2) Give it to a coordinator agent (frontier model, maximum reasoning). 3) Tell it to parallelize work across four machines over SSH. 4) Tell it to run regular welfare checks on workers in case one gets stuck or crash-loops. 5) Let it run; projects often take days, and he only checks in now and then.

**Caveats:**
- Heavy compute and trust in unattended runs. No replies could be read.

## Topics

- Agent Workflows
- Multi-Agent
- Coordinator Pattern
- Coding Agents
