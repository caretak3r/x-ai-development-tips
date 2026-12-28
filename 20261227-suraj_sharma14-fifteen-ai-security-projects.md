# 15 AI Agent Security Projects to Build (Prompt Injection, MCP Proxies, Audit Logs)

**Source:** [https://x.com/suraj_sharma14/status/2137103694885716366](https://x.com/suraj_sharma14/status/2137103694885716366)  
**Author:** @suraj_sharma14  
**Date:** 2026-12-27 (America/New_York)  
**Found in:** likes

## Original Text

> I was going through AI Security Engineer roles on LinkedIn.
>
> Almost every one asks for the same thing: proof you can break and secure real AI agents.
>
> Here are 15 AI security projects that will make your resume stand out in 2027:
>
> - Prompt injection firewall that catches direct and indirect attacks before they hit the LLM
> - Automated red-team harness that runs 500 jailbreak and data-exfiltration tests against an agent
> - MCP permission proxy that enforces least-privilege tool access and blocks risky API calls
> - Sandboxed code runner that isolates agent-generated code with strict CPU and network limits
> - PII and secret scanner that redacts API keys and customer data from prompts and responses
> - RAG access-control layer that enforces document-level permissions at retrieval time
> - Human-in-the-loop approval gate for high-risk actions like payments, deletes and emails
> - Shadow AI detector that flags unapproved LLM endpoints and model usage across a network
> - Indirect injection defense for browser and email agents reading untrusted external content
> - Tamper-evident audit logger that records every tool call, argument and decision an agent makes
> - CI/CD security gate that scans PRs for unsafe tool schemas and overly broad agent scopes
> - Output verifier that validates agent-generated SQL and shell commands before execution
> - Runaway-agent circuit breaker that stops infinite loops and token-burn attacks automatically
> - Supply-chain scanner for third-party MCP servers, agent skills and plugins
> - Compliance mapper that checks an agent's controls against NIST AI RMF or EU AI Act rules
>
> Pick 2-3. Build them. Publish the attack demos and fixes. That's your resume.

## Thread Context

- Single post, no media. All 66 posts in the conversation were read. Many of the author's replies are short one-liners; the useful ones are listed below.
- A related earlier post by the same author is in this repo: [FDE project ideas](20261129-suraj_sharma14-fde-project-ideas.md).

## Useful Replies

- **@harshit_py** ([link](https://x.com/harshit_py/status/2137394225918714217)): The PII redactor is harder than it looks with streaming. An email or ID number split across chunks breaks naive regex scanning, so you need a holdback buffer.
- **@robortdog** ([link](https://x.com/robortdog/status/2137329583104118941)): Treat tool output as an injection path. In their Playwright MCP test, 11 of 12 injection patterns planted in pages reached the agent. (Replier's own test, not checked.)
- **@zcm2008** ([link](https://x.com/zcm2008/status/2137367258833805750)): The audit log and the runaway circuit breaker are the two to put in production first; many agent failures are quiet drift, not dramatic jailbreaks.
- **@SIAgentLab** ([link](https://x.com/SIAgentLab/status/2137263455082332489)): Put the approval gate near the top: the agent can read freely, but anything that sends, spends or deletes needs a human click.
- **@lapeloai** ([link](https://x.com/lapeloai/status/2137220637831934230)): Publishing the attack demos and fixes is the part a screener can actually check.
- **@suraj_sharma14** one-line additions in replies: tool outputs deserve the same scrutiny as user inputs ([link](https://x.com/suraj_sharma14/status/2137153718848303369)); an incoming email should never become an instruction source ([link](https://x.com/suraj_sharma14/status/2137152720994001076)); schema drift detection should live in the MCP proxy itself ([link](https://x.com/suraj_sharma14/status/2137151410672431249)); show the exploit, then show the same attack failing after the fix ([link](https://x.com/suraj_sharma14/status/2137151703963295897)).

## Media

None in the post.

## Extracted Tip / Why Useful

- A practical checklist of controls for agent systems, usable both as portfolio ideas and as a review list for a real agent platform: injection filtering (direct and indirect), least-privilege tool proxies for MCP, sandboxed execution, secret and PII redaction, permission-aware retrieval, human approval for risky actions, tamper-evident audit logs, CI checks on tool schemas and scopes, output validation for generated SQL and shell, loop and token-burn circuit breakers, and supply-chain scanning of MCP servers, skills and plugins.
- Treat anything the agent reads (web pages, emails, tool results) as untrusted input, never as instructions.
- For each control, demonstrate it: show an attack succeeding, then failing after the fix.
- If starting in production, the replies suggest audit logging and a circuit breaker first, plus an approval gate for send, spend and delete actions.

**Caveats:**
- Streaming responses break simple regex-based redaction; buffer across chunks.
- The list is a set of project ideas from a social post, not a standard. Map controls to a framework (the post names NIST AI RMF and the EU AI Act) when it matters.

## Topics

- AI Security and Agent Security
- Prompt Injection Defense
- MCP and Tool Permissions
- Supply-Chain Security
- Career and Portfolio Projects
