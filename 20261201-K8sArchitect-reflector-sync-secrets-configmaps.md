# Reflector: Sync Secrets and ConfigMaps Across Namespaces

**Source:** [https://x.com/K8sArchitect/status/2127788820372308452](https://x.com/K8sArchitect/status/2127788820372308452)  
**Author:** @K8sArchitect  
**Date:** 2026-12-01 (America/New_York)  
**Found in:** likes

## Original Text

> Reflector watches Kubernetes Secrets and ConfigMaps, then keeps approved copies in other namespaces automatically synchronized through resource annotations
>
> ➜ https://ku.bz/CXTTWn5w_

## Thread Context

The short link resolves to the GitHub repo [emberstack/kubernetes-reflector](https://github.com/emberstack/kubernetes-reflector), described there as a "custom Kubernetes controller that can be used to replicate secrets, configmaps and certificates" (MIT license, about 1,700 stars when read). The repo's code was not fetched, only its public summary.

Thread fetch: the conversation search returned only the original post; there were no replies.

## Useful Replies

None.

## Media

The post has no images. Repository preview, embedded from its original URL because the GitHub tool only pushes text:

[![emberstack/kubernetes-reflector](https://opengraph.githubassets.com/1/emberstack/kubernetes-reflector)](https://github.com/emberstack/kubernetes-reflector)  
Original image URL: https://opengraph.githubassets.com/1/emberstack/kubernetes-reflector

## Extracted Tip / Why Useful

When several namespaces need the same Secret or ConfigMap (a registry pull secret, a TLS certificate, shared config), Reflector lets you mark the source object with annotations that approve which namespaces may receive it, and it keeps the copies in sync when the source changes. This avoids hand-copying secrets and drift between copies.

**Caveats:**
- Copying a Secret into more namespaces widens who can read it. Keep the allowed namespace list tight. The exact annotation names are in the repo README, which was not read here.

## Topics

- Kubernetes
- Secrets Management
- Platform Engineering
- Controllers
