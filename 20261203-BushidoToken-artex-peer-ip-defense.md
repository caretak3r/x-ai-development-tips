# Defending Against ARTEX Agentic Attacks: Watch the Console Peer IPs

**Source:** [https://x.com/BushidoToken/status/2128560309937799256](https://x.com/BushidoToken/status/2128560309937799256)  
**Author:** @BushidoToken  
**Date:** 2026-12-03 (America/New_York)  
**Found in:** likes

## Original Text

> For those still looking for tips on defending against ARTEX and Agentic attacks, the list of ARTEX panels is a start but only the beginning.
>
> The FBI warned that ARTEX users can route traffic via res-proxies, Tor, SOCKS proxies, and compromised relays (https://www.ic3.gov/CSA/2026/261113.pdf) 🧵

## Thread Context

ARTEX is an open-source LLM-driven pentest agent (see [20261201-Kostastsale-artexpot-hack-back-caution.md](20261201-Kostastsale-artexpot-hack-back-caution.md)). The author's thread continues:

> This means, looking at the peer IPs of ARTEX consoles is really what your watching out for, as a defender.
>
> For those still not clear, here's a simplified diagram (thanks Gemini).
>
> Now you should understand why you want the list of Peer IPs communicating with ARTEX consoles 👇

([link](https://x.com/BushidoToken/status/2128560321791230098))

> The good news is, at @TeamCymru, we can track these Peer IPs of the ARTEX consoles using our Global NetFlow data.
>
> Even better news is, my colleague @ElijahWoodward9 is giving a walkthrough next week on what we can see with ARTEX in the NetFlow data: https://www.team-cymru.com/gate/ai-threat-intelligence-offensive-ai-infrastructure

([link](https://x.com/BushidoToken/status/2128560325909713149))

The conversation search returned only these 3 posts, so there were no replies to summarize. The FBI advisory PDF and the Team Cymru page were not read for this note. The last post promotes the author's employer's walkthrough.

## Useful Replies

None found.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Diagram: ARTEX console host sends attacks through a rotating pool of proxies, Tor exits and residential IPs, so the target WAF only sees rotating IPs](https://pbs.twimg.com/media/HYoqU8UWMAAubut.jpg)  
Original URL: https://pbs.twimg.com/media/HYoqU8UWMAAubut.jpg

## Extracted Tip / Why Useful

Blocking the IPs that hit you is weak against agentic attack tools like ARTEX:
- Per the FBI advisory the author cites, ARTEX operators route traffic through residential proxies, Tor, SOCKS proxies and compromised relays, so a WAF sees bursts of requests from IPs that keep changing.
- Lists of known ARTEX console panels are a start, but the more useful indicator is the set of peer IPs that talk to those consoles, since that is where the proxy pool connects back.
- Getting those peer IPs needs network flow visibility beyond your own perimeter (the author's employer offers this from NetFlow data), so for most teams this means threat intelligence feeds rather than something built in-house.

**Caveats:**
- The diagram was generated with Gemini and is simplified.
- Part of the thread is promotion for a vendor walkthrough.

## Topics

- AI Security
- Offensive AI Agents
- Threat Intelligence
- Network Defense
