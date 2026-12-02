# Google Mantis: Security Review Skill Pack for Coding Agents

**Source:** [https://x.com/dani_avila7/status/2105486215373803700](https://x.com/dani_avila7/status/2105486215373803700)  
**Author:** @dani_avila7  
**Date:** 2026-09-30 (America/New_York)  
**Found in:** likes

## Original Text

> Google Mantis is a skills pack for security review with coding agents
>
> Install:
> npx skills add google/mantis
>
> Key commands:
>
> /mantis-threat-model: builds a threat model from your codebase 
> /mantis-researcher: scans for vulnerabilities 
> /mantis-review: filters false positives 
> /mantis-reproduce: writes a PoC and runs it in a sandbox 
> /mantis-patch: applies a fix and confirms it blocks the PoC 
> /mantis-report: generates the final security report
>
> This is a good use case for running your agent in a sandbox, since the reproduce and patch steps execute generated code

## Thread Context

dani_avila7 describes the pack; @CyberWarship separately shared the repo as "a modular, stack-agnostic toolkit for AI coding agents to autonomously find, reproduce, and patch vulnerabilities" (https://x.com/CyberWarship/status/2114728763426488817).

Thread fetch: conversation search returned 0 replies (the post shows 17 direct replies); 0 kept as useful. Replies could not be fetched, so this note works from the post itself.

## Media

Images below are embedded from their original URLs. They could not be uploaded to this repo because the GitHub tool only pushes text; local copies exist for a later binary push.

[![Social preview of google/mantis](https://opengraph.githubassets.com/1/google/mantis)](https://github.com/google/mantis)  
Linked repo (not cloned or read): https://github.com/google/mantis

## Extracted Tip / Why Useful

Install with `npx skills add google/mantis`. Commands: /mantis-threat-model builds a threat model from your codebase; /mantis-researcher scans for vulnerabilities; /mantis-review filters false positives; /mantis-reproduce writes a PoC and runs it in a sandbox; /mantis-patch applies a fix and confirms it blocks the PoC; /mantis-report writes the final report.

Run it in a sandbox, since the reproduce and patch steps execute generated code. The pipeline order (threat model first, false-positive filter before reproduction) is the reusable idea.

**Caveats:**
- Repo contents were not fetched or read. This note only links it.

## Topics

- AI Security
- Skills
- Security Review
- Agent Sandboxes
- Coding Agents
