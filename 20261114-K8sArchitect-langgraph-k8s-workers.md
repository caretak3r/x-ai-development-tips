# Running Long-Running LangGraph Agents as Kubernetes Workers

**Source:** [https://x.com/K8sArchitect/status/2121620686716260466](https://x.com/K8sArchitect/status/2121620686716260466)  
**Author:** @K8sArchitect  
**Date:** 2026-11-14

## Original Text

> This tutorial shows how to run long-running LangGraph agents as Kubernetes workers using SQS, save progress to PostgreSQL, and scale based on queue length with KEDA
>
> ➤ https://...

## Extracted Tip / Why Useful

Pattern for deploying durable, scalable LangGraph agents on Kubernetes: SQS for queuing, Postgres for state, KEDA for autoscaling based on queue depth. Excellent reference for production agent infrastructure.

## Topics

- LangGraph
- Kubernetes Agents
- KEDA
- Durable Agents
- SQS / Queue-Based Scaling
