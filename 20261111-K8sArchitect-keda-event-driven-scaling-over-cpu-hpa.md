# Replace CPU-Based HPA with KEDA for Event-Driven Workloads

**Source:** [https://x.com/K8sArchitect/status/2120534770467635639](https://x.com/K8sArchitect/status/2120534770467635639)  
**Author:** @K8sArchitect  
**Date:** 2026-11-11 (America/New_York)  
**Found in:** bookmarks and likes

## Original Text

> This case study shows how a team replaced CPU-based HPA scaling with KEDA, using request rate, connection pressure, and queue depth to scale event-driven workloads before they overload
>
> ➜ https://ku.bz/93WBc_br6

## Thread Context

Short post linking to a case study. The linked article was not opened, so the details below come only from the post text.

Thread fetch: conversation search returned 0 replies (the post shows 0 direct replies); 0 kept as useful.

## Extracted Tip / Why Useful

CPU is a lagging signal for workloads driven by events or requests. The case study replaced CPU-based HPA scaling with KEDA and scaled on request rate, connection pressure and queue depth, so workloads scale out before they overload.

For AI serving and agent workers this fits well: queue depth or in-flight requests usually shows pressure earlier than CPU does.

**Caveats:**
- The last sentence is an inference from the post, not something the post states. The case study itself was not read.

## Links

- Case study link (short URL from the post): https://ku.bz/93WBc_br6

## Topics

- Kubernetes
- KEDA
- Autoscaling
- AI Infra
