# Two-Monorepo Platform Architecture for the Agent Era

**Source:** [https://x.com/zekramu/status/2127147493507166628](https://x.com/zekramu/status/2127147493507166628)  
**Author:** @zekramu  
**Date:** 2026-11-29 (America/New_York)  
**Found in:** likes

## Original Text

> the ideal platform architecture rly should be based around just 2 monorepos:
>
> - one with all your microservices
> - one with all your deployment/gitops/IaC
>
> Both with:
> - precommit with custom lint rules, rego policy checks, formatting
> - CI with change detection to run different layers of checks and isolate to checking just changeset.
> - caching for local and remote builds (nix, bazel, buck2, etc)
> - utility tools to help agents go faster/make repo changes w/o search
>
> Internal artifact store proxies the two monorepos for sw supply chain management.
>
> Automatic continuous promotion via git from apps monorepo to infra monorepo.

## Thread Context

Part of a thread where zekramu argues Kubernetes is the right set of primitives for an agentic world and platform engineering is about to peak.

Thread fetch: conversation search returned 27 replies (the post shows 26 direct replies); 3 kept as useful. Only the first page of 25 was read.

## Useful Replies

- @zekramu ([link](https://x.com/zekramu/status/2127164666292195423)): ideal but hard, because pre-commit and CI must stay fast and CD can have trouble with git history; worth it if you have the people.
- @heart_2243 ([link](https://x.com/heart_2243/status/2127208645247053840)): agrees with about 90 percent; a separate infra repo is a common Kubernetes pattern and YAML is easy to generalize.
- @zekramu ([link](https://x.com/zekramu/status/2127211524943171918)): distributed tooling splits the leverage of the platform team.

## Extracted Tip / Why Useful

Use two monorepos: one for all microservices, one for deployment, GitOps and IaC. Both get: pre-commit with custom lint rules, Rego policy checks and formatting; CI with change detection so checks run only on the changeset; local and remote build caching (Nix, Bazel, Buck2); and utility tools so agents can change the repo without searching.

Add an internal artifact store proxying both repos for supply-chain management, and automatic continuous promotion via git from the apps repo to the infra repo.

**Caveats:**
- Replies add the cost: making pre-commit and CI fast is hard, and CD scaling can run into git history size (solvable, Google does it). Some argue a separate infra repo is already the common Kubernetes pattern.

## Links

- Parent post: https://x.com/zekramu/status/2127124831892340985

## Topics

- Platform Engineering
- Kubernetes
- GitOps
- Monorepo
- Agents
