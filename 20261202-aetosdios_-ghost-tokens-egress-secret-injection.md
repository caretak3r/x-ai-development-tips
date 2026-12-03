# Ghost Tokens: Keep Real API Keys Out of the Agent Process

**Source:** [https://x.com/aetosdios_/status/2128206143264805007](https://x.com/aetosdios_/status/2128206143264805007)  
**Author:** @aetosdios_  
**Date:** 2026-12-02 (America/New_York)  
**Found in:** bookmarks

## Original Text

> it's fucking embarrassing that with all the cracked engineers building around agents right now, still nobody has properly solved giving an agent access to api keys without handing over raw secrets.
>
> people treat giving an agent your .env like setting off the tsar bomba, yet everyone still does it because there's no real alternative.
>
> time someone fixed this, and lemme tell you how my solution works:
>
> your .env holds fake placeholder tokens, the agent never touches a real secret. a local rust mitm proxy + mcp interceptor swaps the real credential onto the wire at the last millisecond, pinned strictly to the destination host and gated by revocable capability leases.
>
> if an agent gets prompt-injected and tries to curl your keys to an attacker server, all it exfiltrates is a dummy string. and for isolated containers, the vault doesn't even exist on the worker box.
>
> if someone wants to try it out, dms are open.

## Thread Context

The author's tool is not public; the post invites DMs. Thread fetch: the conversation search returned 125 posts (the page limit for this job), so the thread may have more. In his replies the author adds:
- Placeholders must be format-valid ("ghost tokens"). gh, for example, checks token shape and probes /user and /graphql before running, so random placeholders fail client side. gh also prefers ~/.config/gh/hosts.yml over .env unless GH_TOKEN is injected ([link](https://x.com/aetosdios_/status/2128269595870216681)).
- Tools like Doppler keep .env off disk but still inject raw keys into the agent's environment at runtime ([link](https://x.com/aetosdios_/status/2128362120387690644)).
- Short-lived scoped tokens still leak: exfiltration takes milliseconds, and a prompt-injected agent can run destructive calls during the token's lifetime. He adds a mid-flight "freeze" of destructive requests before they reach the upstream ([link](https://x.com/aetosdios_/status/2128399272383226365)).
- A static allowlist plus header swap is not enough: if the GitHub API host is allowed, a destructive call still gets the real token ([link](https://x.com/aetosdios_/status/2128409384623751222)).
- Sandboxing tool execution (landlock, network namespaces) is the other half; this approach covers the egress boundary when a sandboxed tool needs API or database auth ([link](https://x.com/aetosdios_/status/2128428767618154530)).

## Useful Replies

- @here_amrinder ([link](https://x.com/here_amrinder/status/2128391067133427924)): asks how signed requests (HMAC, AWS SigV4) work, since the secret is needed to build the request, not only a header. No answer was found in the posts read.
- @SrujanRai1 ([link](https://x.com/SrujanRai1/status/2128447704682598443)): landed on the same design for sandboxes: placeholder envs in the sandbox, real credentials injected at the egress proxy, never entering the VM.
- @LaireLaFlare ([link](https://x.com/LaireLaFlare/status/2128403228031438864)): OpenAI and Anthropic now offer workload identity, though it is a pain to set up; other dev APIs need to catch up.
- @john_ssuh ([link](https://x.com/john_ssuh/status/2128279385795109094)) and @alexpaguis ([link](https://x.com/alexpaguis/status/2128354783828349193)): say this pattern has existed for months.
- @kentcdodds ([link](https://x.com/kentcdodds/status/2128371490773192713)): points to Kody, which by the thread's description stores secrets server side, has no secret read call, and injects credentials for {{secret:name}} placeholders only at the network boundary for approved hosts.

## Media

The post has no images.

## Extracted Tip / Why Useful

Give agents placeholders, not secrets:
- Put format-valid fake tokens in the agent's .env and memory, so unmodified CLIs and SDKs (gh, curl, HTTPS clients) still work.
- Swap in the real credential at an egress proxy, pinned to the destination host. If the agent is prompt-injected and exfiltrates its keys, the attacker gets a dummy string.
- Scope further than host allowlists: inspect or hold destructive requests (for example repo delete, DROP TABLE) before they reach the upstream, and use revocable leases.
- Pair it with sandboxed tool execution; neither half alone covers both file access and network egress.
- Where the provider supports it, workload identity removes the static key altogether.

**Caveats:**
- The author's tool is unreleased and its claims are unverified.
- Request signing schemes such as HMAC or SigV4 need the secret to build the request, which a header swap alone does not handle; this was left open in the thread.
- A TLS-intercepting proxy is a high-value component in its own right and must be protected.

## Topics

- AI Security
- Secrets Management
- Prompt Injection
- Agent Sandboxing
- Egress Proxy
