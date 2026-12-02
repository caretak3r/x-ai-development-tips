# Kubernetes 1.37: Rootless Kubelet Reaches Beta

**Source:** [https://x.com/kubesimplify/status/2092605483475697898](https://x.com/kubesimplify/status/2092605483475697898)  
**Author:** @kubesimplify  
**Date:** 2026-08-26 (America/New_York)  
**Found in:** likes

## Original Text

> v1.37 feature we keep re-reading: rootless kubelet is beta.
> A kubelet that does not run as root.
>
> User namespaces doing the heavy lifting.
>
> If you've ever written a CIS benchmark exception for a node agent, you know exactly why this matters.

## Thread Context

Short post about a Kubernetes 1.37 feature.

Thread fetch: conversation search returned 0 replies (the post shows 0 direct replies); 0 kept as useful.

## Extracted Tip / Why Useful

Rootless kubelet is beta in Kubernetes 1.37. User namespaces do the heavy lifting. If you have ever written a CIS benchmark exception for a node agent, this is the change that removes it. Worth planning for node security on GPU and AI clusters.

**Caveats:**
- Last sentence is an inference. Check the 1.37 release notes for the exact feature gate and limits.

## Topics

- Kubernetes
- Node Security
- Hardening
- AI Infra
