# Attacks Are Dense Now: Adjusting Threat Hunting, Learning, and Detections for Agentic Offensive Frameworks

**Source:** [https://x.com/ramimacisabird/status/2135021364834972102](https://x.com/ramimacisabird/status/2135021364834972102)  
**Author:** @ramimacisabird (Rami McCarthy, Wiz Research)  
**Date:** 2026-12-21 (America/New_York)  
**Found in:** likes  
**Reference:** ramimac.me/attacks-are-dense (shown in image)

## Original Text

> A lot of our job @wiz_io Research is tracking how attackers adapt
>
> Right now, that means assessing how Agentic Offensive Frameworks change the volume and shape of attacks.
>
> One mental model shift: Attacks Are Dense Now

## Thread Context

- The post is a standalone visual snippet ("Attacks Are Dense Now", Dec 21, 2026) arguing that security programs were historically built around a relative scarcity of successful attacks, whereas operators running agentic offensive frameworks replace scarcity with density.
- The graphic lays out three operational changes for defenders:
  1. **Hunting:** Digging for attacks used to pay off because attacks were rare and each one carried high signal. Now the challenge is the noise of frequent, successful attacks.
  2. **Learning:** The bar for what counts as an interesting vulnerability or attack has risen sharply, with dozens of disclosed incidents per week plus research blogs on attacker OPSEC lapses. Skip rubbernecking and focus strictly on what you need to learn.
  3. **Tuning:** Agentic attacks start broader, drill deeper, and pivot more effectively, so detection engineering must revisit recall and precision targets.

## Useful Replies

- **@W4S1_H3X** ([link](https://x.com/W4S1_H3X/status/2135333344111906989)): Pointed out that when many attack steps land within minutes, alert-by-alert triage breaks down, making identity-level or session-level grouping the practical unit of investigation instead of individual alerts.
- **@peritumAI** ([link](https://x.com/peritumAI/status/2135031702548545789)): Cited a report on [skills.sh](https://skills.sh) involving nearly 5,000 fake skills pushed to trick coding agents into dropping Windows stealers, illustrating how agentic campaigns flood the tool layer faster than single-intruder alert tuning expects.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Attacks Are Dense Now graphic thumbnail](https://pbs.twimg.com/tweet_video_thumb/HaEbdYTXsAAn9T_.jpg)  
Original URL: https://pbs.twimg.com/tweet_video_thumb/HaEbdYTXsAAn9T_.jpg

## Extracted Tip / Why Useful

- Update security operations and detection assumptions for high-density agentic attacks rather than rare, manual intrusions.
- Shift triage from single-alert queues toward identity-scoped and session-scoped correlation so rapid multi-step agentic pivots are investigated as one campaign.
- Re-evaluate detection recall and precision thresholds periodically because automated offensive frameworks scan wider surfaces and pivot faster than human operators.
- Treat agent skill registries and third-party tool packages as an active supply-chain attack surface, auditing skills before installing them into coding agents.

**Caveats:**
- The post shares a high-level mental model snippet rather than a full dataset or detection rule pack; teams still need to calibrate precision and recall against their own telemetry.
- The 5,000 fake skills figure comes from a community reply and was not independently verified in this run.

## Topics

- AI Security and Threat Detection
- Agentic Offensive Frameworks
- Security Operations and Detection Tuning
- Agent Supply Chain Security
