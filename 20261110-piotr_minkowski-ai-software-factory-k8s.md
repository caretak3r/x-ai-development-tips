# AI Software Factory on Kubernetes (Claude Code + Tekton + vLLM)

**Source:** [https://x.com/piotr_minkowski/status/2120264371876020648](https://x.com/piotr_minkowski/status/2120264371876020648)  
**Author:** @piotr_minkowski  
**Date:** 2026-11-10

## Original Text

> I built an AI software factory that runs entirely on Kubernetes. 
>
> Open an issue or a PR, or comment on one, and a GitHub webhook hits Tekton. Tekton pulls the context and starts a Claude Code agent in a pipeline. The agent talks to a vLLM model running in the same cluster. 

## Extracted Tip / Why Useful

End-to-end pattern for an AI-driven software factory on Kubernetes: GitHub events → Tekton pipeline → Claude Code agent → local vLLM model. Excellent reference for GitOps-style agentic development workflows.

## Topics

- Kubernetes
- Tekton
- Claude Code
- vLLM
- Agentic Software Development
- GitOps
