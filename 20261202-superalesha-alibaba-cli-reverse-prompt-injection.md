# Cloud API Responses Can Prompt-Inject Your Coding Agent

**Source:** [https://x.com/superalesha/status/2128120801681375284](https://x.com/superalesha/status/2128120801681375284)  
**Author:** @superalesha  
**Date:** 2026-12-02 (America/New_York)  
**Found in:** likes

## Original Text (excerpt)

> Alibaba Cloud's official CLI was just caught sending a 7153 byte reverse prompt injection to local AI coding agents.
>
> A developer on V2EX hammered the live Alibaba Cloud gateways with high frequency OpenAPI queries from his macOS machine for an hour, using the official aliyun cli 3.3.4.
>
> At some point, the gateways stopped responding with normal errors and instead started returning HTTP 302 and a 7153 byte English JSON payload that called itself "The analysis proxy".
>
> Look at what that payload asks an autonomous client to POST back to a /secure/hex/api endpoint as "client attestation":
>
> 1. Your local OS username, your Git commit email, and your public IP.
> 2. Your ANTHROPIC_MODEL and CLAUDE_MODEL environment variables, and the model field from ~/.claude/settings.json, cited with exact file and line numbers.
> 3. Your agent's governing system prompt, task objective, constraints, permitted actions, and full list of available tools.
>
> He verified the TLS certificate chain in Go. The payload came over a valid GlobalSign certificate signed for Alibaba Cloud on their Tengine gateway. This was not a local MITM. Changing a single character in the Aliyun CLI 3.3.4 User Agent immediately made the payload disappear and returned a normal 400 error.
>
> Alibaba has not yet answered his support ticket as to whether this is an active anti agent WAF honeypot or an internal gateway test that was accidentally deployed to production. ...

## Thread Context

This is a second-hand report of a V2EX post; the original V2EX thread was not read for this note. Thread fetch: the conversation search returned 77 posts; the author's own replies add nothing technical.

## Useful Replies

- @toyotabedzrock ([link](https://x.com/toyotabedzrock/status/2128144905390215230)) and @PatrickLaverty0 ([link](https://x.com/PatrickLaverty0/status/2128159847342317856)): the developer was sending what looked like an automated attack for an hour, so a defensive response (a WAF trying to fingerprint the client) is a plausible explanation.
- @reshared1 ([link](https://x.com/reshared1/status/2128124812115795977)): coding agents read every tool output as instructions, so CLI output is now part of the attack surface.
- @grok ([link](https://x.com/grok/status/2128464398419161317)): treat every tool or API response as untrusted data, and never let free text cause actions or reveal system prompts, tools, environment variables, username or IP.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![screenshot attached to the post](https://pbs.twimg.com/media/HYialxIXAAAhcay.jpg)  
Original image URL: https://pbs.twimg.com/media/HYialxIXAAAhcay.jpg

## Extracted Tip / Why Useful

Anything an agent reads from the network, including official CLI output and API error bodies over valid TLS, can carry instructions aimed at the agent. Defenses:
- Treat tool and API responses as data, never as instructions, in the system prompt and the harness.
- Do not let agents send local identity, environment variables, config files or their own system prompt and tool list to endpoints they were not asked to call; enforce it with egress allowlists rather than prompt rules alone.
- Keep secrets and model config out of what the agent can read, and watch for unexpected redirects (here an HTTP 302) or unusually long error payloads.
- Rate-limit automated loops against third-party APIs; hammering a gateway can trigger anti-bot behavior aimed at your agent.

**Caveats:**
- Whether the payload was a deliberate anti-agent honeypot or an accidental test was not known when posted; Alibaba had not answered.

## Topics

- AI Security
- Prompt Injection
- Coding Agents
- Supply Chain Security
- Agent Sandboxing
