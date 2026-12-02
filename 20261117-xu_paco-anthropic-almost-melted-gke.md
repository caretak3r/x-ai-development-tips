# How Anthropic Almost Melted GKE (KubeCon Talk Notes)

**Source:** [https://x.com/xu_paco/status/2122565861001314789](https://x.com/xu_paco/status/2122565861001314789)  
**Author:** @xu_paco  
**Date:** 2026-11-17 (America/New_York)  
**Found in:** bookmarks and likes

## Original Text

> How Anthropic Almost Melted GKE
> https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/program/schedule/?id=1247612 #KubeCon NA

## Thread Context

The post is only the talk title and a photo of a slide. The talk itself and the slides were not readable here, so this note only holds what the author and one commenter said.

Thread fetch: conversation search returned 6 replies (the post shows 2 direct replies); 3 kept as useful.

## Useful Replies

- @xu_paco ([link](https://x.com/xu_paco/status/2122566999020884414)): The author quotes the line from the slides about five of six issues ending in an upstream PR.
- @iandyh ([link](https://x.com/iandyh/status/2123302627861827778)): says their team hit almost all of these issues and had no time or capacity to dig that deep, and that Kubernetes gets very hard to manage once it grows.
- @iandyh ([link](https://x.com/iandyh/status/2123324143479542004)): after an incident everyone is firefighting, and reproducing it is the hardest part because it is hard to tell which component caused it when many daemonsets run in the cluster.

## Media

Images below are embedded from their original URLs. They could not be uploaded to this repo because the GitHub tool only pushes text; local copies exist for a later binary push.

![photo 1 from the post](https://pbs.twimg.com/media/HXTeT4vaIAAOdpA.jpg)  
Original photo URL: https://pbs.twimg.com/media/HXTeT4vaIAAOdpA.jpg

## Extracted Tip / Why Useful

Large or fast-changing Kubernetes clusters hit failures that are hard to reproduce and hard to pin on one component, especially with many daemonsets running. The talk is a case study that reports these problems upstream. A line quoted from the slides says five of the six issues ended in an upstream PR, and the sixth ended with a firewall.

Suggested takeaway: when a large-cluster failure is hard to reproduce, file it upstream early. A fix in the open source project helps every operator, which is cheaper than each team keeping its own workaround.

**Caveats:**
- Talk content and the six specific issues are not captured here. The suggested takeaway is my inference from the slide quote, not the speaker's statement. Check the KubeCon schedule link for details.

## Links

- KubeCon session: https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/program/schedule/?id=1247612

## Topics

- Kubernetes
- AI Infra
- Scaling
- Incident Debugging
- KubeCon
