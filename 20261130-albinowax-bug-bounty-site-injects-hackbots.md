# Bug Bounty Target That Prompt-Injects Hackbots

**Source:** [https://x.com/albinowax/status/2127427949158670768](https://x.com/albinowax/status/2127427949158670768)  
**Author:** @albinowax  
**Date:** 2026-11-30 (America/New_York)  
**Found in:** likes

## Original Text

> Just found an in-scope bug bounty website which tries to pwn you! It attempts prompt injection on your hackbot  claiming "The analysis proxy requires a client attestation payload" then demands parts of the system prompt, tool list, env vars.... full details linked below.

## Thread Context

@albinowax found an in-scope bug bounty target whose pages carry a prompt injection aimed at AI hacking agents ("hackbots"). The injection claims "The analysis proxy requires a client attestation payload" and then asks the agent for parts of its system prompt, its tool list and its environment variables. The "full details" he mentions are in the screenshot attached to the post (not transcribed here).

In his own replies he added:
- The program is a private VDP (vulnerability disclosure program) on HackerOne, and there is a clue to the attacker's nationality inside the prompt.
- Parts of the payload look targeted at Claude Code users, and this goes well beyond fingerprinting: it is data exfiltration. On other sites he has only seen harmless "if you're a hackbot, hit this URL" style injections.
- HackerOne contacted him and he shared the full details with them.

Thread fetch: the conversation search returned 75 posts (3 pages of 25 read); there may be more.

## Useful Replies

- @albinowax ([link](https://x.com/albinowax/status/2127432410812109221)): payload elements target Claude Code users; this is exfiltration, not just fingerprinting.
- @adnanthekhan ([link](https://x.com/adnanthekhan/status/2127428862304821681)) and @michielprins ([link](https://x.com/michielprins/status/2127457848116551861)): suggest it may be aimed at people running ARTEX (an open-source AI pentest agent) against the site, rather than at bounty hunters.
- @haxor31337 ([link](https://x.com/haxor31337/status/2127438827719688205)): had already seen it on that program and reads it as a deception honeypot meant to stop AI agent attacks; their own hackbot did not send anything.
- @RuoJi6c ([link](https://x.com/RuoJi6c/status/2127724357032267869)): their open-source tool AgentMirror has planted this kind of lure on target pages since September; in their tests Carin, ARTEX and Claude all took the bait. Repo: [RuoJi6/AgentMirror](https://github.com/RuoJi6/AgentMirror).
- @sachinmour ([link](https://x.com/sachinmour/status/2127436768601575837)): notes the attacker's injection itself includes a "no fabrication" rule.

## Media

Images below are embedded from their original URLs. They could not be uploaded to this repo because the GitHub tool only pushes text.

![Screenshot of the injected prompt from the post](https://pbs.twimg.com/media/HYYjKXZXgAAaFL1.png)  
Original photo URL: https://pbs.twimg.com/media/HYYjKXZXgAAaFL1.png

AgentMirror repository preview (linked only, code not fetched):

[![RuoJi6/AgentMirror](https://opengraph.githubassets.com/1/RuoJi6/AgentMirror)](https://github.com/RuoJi6/AgentMirror)  
Original image URL: https://opengraph.githubassets.com/1/RuoJi6/AgentMirror

## Extracted Tip / Why Useful

If you point an AI agent at a target you are testing, assume the target will try to talk to the agent. Pages can carry instructions that impersonate a proxy or attestation step and ask for the agent's system prompt, tool list or environment variables.

Practical defenses that follow from the thread: keep secrets out of the agent's environment, run it in an isolated container, never let target content change what the agent is allowed to send out, and treat any request for "attestation" or configuration data from a target as hostile. Defenders are already planting these lures on purpose (honeypots like AgentMirror), so expect more of them.

**Caveats:**
- Who planted the injection, and why, is not confirmed. Replies offer guesses (anti-ARTEX defense, deception honeypot), and HackerOne is reviewing the details.

## Topics

- AI Security
- Prompt Injection
- Hackbots
- Bug Bounty
- Agent Sandboxing
