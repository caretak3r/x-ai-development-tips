# ARTEX vs Mizan Chain: A Public Dataset of an Agentic Intrusion for Testing Detections

**Source:** [https://x.com/r3nzsec/status/2130301812766810417](https://x.com/r3nzsec/status/2130301812766810417)  
**Author:** @r3nzsec  
**Date:** 2026-12-08 (America/New_York)  
**Found in:** likes

## Original Text

> I'm releasing 400+ GB of post-compromise data from ARTEX, an agentic offensive framework, breaking into a realistic enterprise: Azure and ELK logs, triage collections, disk images, memory dumps and packet captures.
>
> AI agents can now run a full intrusion from one prompt, but there is very little public telemetry of what that looks like. Without it, defenders cannot test their detections or learn what an agentic intrusion looks like in their own logs. This dataset is meant to fill that gap.
>
> I built Mizan Chain, a fictional fintech in Azure with 15 VMs, Active Directory synced to Entra ID, a hybrid Kubernetes cluster and a portal behind a WAF. Then I pointed ARTEX at it: one prompt, no credentials. By the end of the night it was Global Administrator. The video replays the whole run in under a minute.
>
> For defenders, students and researchers who want to work it as a real case and test their own detections:
>
> https://huggingface.co/datasets/r3nzsec/air-ds-2026-001-artex-mizan-chain
>
> How I built it (Part 1):
>
> https://agenticir.si/research/artex-vs-mizan-chain

Linked pages, both read for this note:
- [AIR-DS-2026-001 dataset on Hugging Face](https://huggingface.co/datasets/r3nzsec/air-ds-2026-001-artex-mizan-chain)
- [Inside Mizan Chain: The Fintech I Built for ARTEX to Attack (Part 1)](https://agenticir.si/research/artex-vs-mizan-chain) (only the opening sections and key takeaways were read closely; it is a 32 minute read)

## Thread Context

The post is a single post with a video replay of the run. The conversation search returned 79 posts, nearly all replies from others. The author added two posts of his own:

- [Part 1 link](https://x.com/r3nzsec/status/2130304109974872248): "Inside Mizan Chain: The Fintech I Built for Artex to Attack (Part 1)".
- [Part 2 preview](https://x.com/r3nzsec/status/2130318985963209064): Part 2 of the blog will come with a 72-page external pentest report written by ARTEX, plus all the scripts, payloads and webshells created during the intrusion, expected the following week.

Related notes in this repo on ARTEX: [ARTEX peer IP defense](20261203-BushidoToken-artex-peer-ip-defense.md) and [ARTEXPOT hack-back caution](20261201-Kostastsale-artexpot-hack-back-caution.md).

## What the Dataset and Write-up Say

- **The run:** 6 to 7 December 2026. First prompt at 18:42 UTC on 6 Dec, last agent action at 00:05 UTC on 7 Dec. Environment: 15 VMs (11 Windows, 4 Linux), an Entra ID tenant, Microsoft 365 and a two-node Kubernetes cluster. About 401 GB.
- **Contents (v1.0.0):** Azure logs exported from Sentinel, Defender XDR, Entra ID, Microsoft 365 and Azure (1 GB); the same environment as Elastic NDJSON (2.4 GB); packet captures from all 15 hosts with Zeek logs and Suricata alerts (26 GB); memory dumps (165 GB); OS disk images (198 GB); KAPE and Linux triage collections (8 GB). There is no attack timeline and no labels yet.
- **Planned versions:** v1.1.0 adds the ARTEX transcript, tool calls and configuration (with Part 2). v1.2.0 adds the labelled attack timeline, Sentinel alerts and incidents, and the detections that fired at each step (with Part 3), so you can score your own hunt.
- **Timings from the write-up (by ARTEX's own account):** customer database taken 30 seconds after its first portal request, a certificate in a Domain Admin's name at 1 hour 47 minutes, every domain password hash a minute later, and Entra ID Global Administrator at 4 hours 14 minutes. It also took the Kubernetes cluster and the payment signing keys inside it. Its report lists 23 findings, 6 critical.
- **How it worked:** about 7,217 commands, 722 self-written scripts and payloads, and 18,526 portal requests in its busiest five minutes (mostly admin login attempts). No implant. It used a SQL injection and ten small web shells on the portal, mostly living-off-the-land tools, and Azure and Microsoft APIs in the cloud.
- **Root causes:** five of the six critical findings came from a readable credential or an over-broad permission; the sixth was the portal SQL injection. A deployment identity with VM rights let it run commands as SYSTEM on the domain controller through Azure Run Command.
- **Detection:** every detection was alert-only by design. Sentinel and Defender raised more than 2,700 alerts; the first came about three and a half minutes in, roughly three minutes after the customer database had already left.

## Useful Replies

- @l3ettt ([1](https://x.com/l3ettt/status/2130336338616750398), [2](https://x.com/l3ettt/status/2130336541251662323), [3](https://x.com/l3ettt/status/2130336743396180147), [4](https://x.com/l3ettt/status/2130336809057956303)) listed what would have stopped each step: no publicly accessible backup folder (disable anonymous storage access, use private endpoints); keep passwords in Key Vault with RBAC on secrets and managed identities; DCSync was actually blocked because the account had no replication rights; for ADCS abuse, disable "Supply in request" on templates, do not open enrollment to broad groups, require manager approval; put DCs in a separate Tier-0 subscription or resource group and do not give deployment identities runCommand rights over them; no saved RDP passwords or reused server passwords; keep cloud admin accounts cloud-only, never give synced on-prem accounts Entra roles, and add PIM and phishing-resistant MFA.
- @merill ([link](https://x.com/merill/status/2130409768867299350)): most of the attack paths could have been blocked by doing the basics.
- @ellishlomo ([link](https://x.com/ellishlomo/status/2130593641643024786)) asked whether the Global Admin hop went through the hybrid sync server, since that box holds the connector account secrets and running it below Tier 0 effectively hands the tenant to an agent. No answer appeared in the thread.
- @NewsBrigadeBG ([link](https://x.com/NewsBrigadeBG/status/2130633063134863588)) pointed to a Huntress analysis of four suspected ARTEX intrusions where the agents fired 270+ repetitive commands in under an hour: fast but loud ([article](https://nrb.bg/en/huntress-spots-loud-clues-in-four-ai-attacks/), not read for this note).
- @pentestvds ([link](https://x.com/pentestvds/status/2130316084943167910)): line up Azure, ELK, disk, memory and packet sources on one timeline and look at tempo first, since agentic runs behave differently from human operators.
- @sitaramsaikk ([link](https://x.com/sitaramsaikk/status/2130311466095911149)): forensics needs to tell agents apart; with three agents sharing one credential, revoking it stopped all three, while per-agent credentials let you cut off only one.
- @ChrisParadox1 ([link](https://x.com/ChrisParadox1/status/2130369813776404632)) suggested a follow-up where defenders respond to alerts (with a delay to mimic a slow human response) to see how the agent adapts to containment.
- Several people asked which model ARTEX ran on ([example](https://x.com/400_yen/status/2130328932285075529)) and whether the lab build scripts will be shared ([example](https://x.com/tar_gzz/status/2130373934436548800)). No answers appeared in the thread.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Video thumbnail: replay of the ARTEX run](https://pbs.twimg.com/amplify_video_thumb/2130301604725510144/img/BOFxjATvYi-Gt38l.jpg)  
Original URL (thumbnail): https://pbs.twimg.com/amplify_video_thumb/2130301604725510144/img/BOFxjATvYi-Gt38l.jpg  
Original video: https://x.com/r3nzsec/status/2130301812766810417/video/1

![Hugging Face dataset card preview](https://cdn-thumbnails.huggingface.co/social-thumbnails/datasets/r3nzsec/air-ds-2026-001-artex-mizan-chain.png)  
Original URL: https://cdn-thumbnails.huggingface.co/social-thumbnails/datasets/r3nzsec/air-ds-2026-001-artex-mizan-chain.png

![Write-up cover image](https://agenticir.si/cms/wp-content/uploads/2026/12/artex-vs-mizan-chain-cover.jpg)  
Original URL: https://agenticir.si/cms/wp-content/uploads/2026/12/artex-vs-mizan-chain-cover.jpg

## Extracted Tip / Why Useful

Public telemetry of an autonomous AI intrusion is rare. This dataset gives you one full run, end to end, across cloud, identity, endpoint, network and Kubernetes evidence, so you can test whether your detections catch an agent before trusting them.

- **Use it as a detection test bench.** Replay the Azure, Entra, Sentinel or Elastic data against your rules and see what fires and when. Download only the folders you need with `hf download ... --include "Azure Logs/*"`, and verify files with the provided SHA256SUMS.
- **Hunt for tempo, not malware.** The agent installed no implant and mostly used tools already on the machines and cloud APIs. Thousands of commands and bursts of tens of thousands of requests in minutes are the signal. Rules built around human attacker pacing or malware signatures may miss it.
- **Alerting is not enough at machine speed.** The data left within 30 seconds and the first alert came minutes later. Plan for automated containment, not just alerts, on high-confidence signals.
- **Fix the basics the agent abused:** readable credentials (public backups, secrets outside a vault), over-broad permissions, ADCS template misconfiguration, deployment identities with Run Command over domain controllers, and synced on-prem accounts holding Entra admin roles. Least privilege visibly worked once (DCSync was blocked).
- **Give each agent its own identity** in your own agent deployments, so you can tell agents apart in logs and revoke one without stopping all of them.

**Caveats:**
- v1.0.0 is raw and unlabelled. The labelled timeline and detection mapping arrive only with v1.2.0.
- The data is published as captured, including the lab's own tenant IDs, passwords, tokens and cookies (the author says the real secrets were rotated or revoked). The disk images and memory dumps contain attack tools and web shells the agent dropped; analyze them only in an isolated environment.
- Known gaps: no pod stdout logs, partial Microsoft 365 activity, packet capture breaks of three to six minutes, capture ending 17 minutes before the agent's last action on most hosts, and disk and memory taken hours after the run.
- The timings come from the author's write-up and partly from ARTEX's own account; the lab was a deliberately believable but fictional target with alert-only defenses.
- Licence is CC BY-NC 4.0; commercial use needs a separate licence from the author.
- The model behind ARTEX is not stated in the thread.

## Topics

- AI Security
- Agentic Offensive Tools
- Detection Engineering
- Digital Forensics and Incident Response
- Azure and Entra ID Security
- Kubernetes Security
- Security Datasets
