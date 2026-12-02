# Nix Instead of Docker/OCI Images for Fast Agent Environments

**Source:** [https://x.com/samuellhuber/status/2118401917835452684](https://x.com/samuellhuber/status/2118401917835452684)  
**Author:** @samuellhuber  
**Date:** 2026-11-05 (America/New_York)  
**Found in:** bookmarks and likes

## Original Text

> Anthropic is using nix in prod. Docker was too slow.
>
> https://www.youtube.com/watch?v=iPoL03tFBtU

## Thread Context

The post links a YouTube talk. The talk was not watched, so the Anthropic claim is the poster's, not verified here.

Thread fetch: conversation search returned 31 replies (the post shows 23 direct replies); 3 kept as useful. Only the first page of 25 was read.

## Useful Replies

- @samuellhuber ([link](https://x.com/samuellhuber/status/2118787525858717808)): experimenting with nix-snapshotter so environment templates come from Nix, not built OCI images.
- @__drs_ensor ([link](https://x.com/__drs_ensor/status/2119011876818563345)): Nix is a liability for fast CVE patching because one library change rebuilds the world, unless you graft the store and rebuild the OS image.
- @GeoffreyHuntley ([link](https://x.com/GeoffreyHuntley/status/2118804725957005785)): "patch the planet", says you can do unhinged things with this power.

## Extracted Tip / Why Useful

For agent sandboxes and environment templates, building and pulling OCI layers is slow. The author is patching his agent substrate to use Nix closures (with nix-snapshotter on Kubernetes) so environment templates do not need an OCI build and deploy or a load at job start.

A reply points to several "OCI-less Kubernetes with Nix" projects (Nix CSI, Uncontained, nix-snapshotter style tools).

**Caveats:**
- One reply argues Nix is a liability for security patching because patching one shared library means rebuilding everything, unless you graft the Nix store and rebuild the image.

## Links

- Talk linked in the post: https://www.youtube.com/watch?v=iPoL03tFBtU

## Topics

- Nix
- Containers
- Agent Sandboxes
- Kubernetes
- Supply Chain
