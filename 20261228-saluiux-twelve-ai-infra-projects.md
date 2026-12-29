# Twelve AI Infrastructure Projects That Prove You Can Run Models on Kubernetes

**Source:** [https://x.com/saluiux/status/2137511384443482161](https://x.com/saluiux/status/2137511384443482161)  
**Author:** @saluiux  
**Date:** 2026-12-28 (America/New_York)  
**Found in:** likes

## Original Text

> Go through AI Infrastructure Engineer roles.
>
> Almost every one asks for the same thing: proof you can run Kubernetes, not only a notebook.
>
> Here are 12 AI infrastructure projects that will make your resume stand out:
>
> - Model server on one rented GPU with vLLM, with a page showing tokens per second
> - Load test that finds the exact number of users where your server falls over
> - Kubernetes cluster that replaces a crashed model server before users notice
> - Autoscaler that adds GPUs when the queue grows and drops to zero at night
> - Terraform setup that builds the whole stack with one command and deletes it with another
> - Dashboard for GPU memory, temperature, queue length and errors, with one alert worth waking up for
> - Gateway that sends easy requests to a small model and hard ones to a big one
> - Training job you kill halfway that picks up from its last checkpoint
> - Release system that gives a new model 5% of traffic and rolls back when errors rise
> - GPU queue that splits one cluster fairly between three teams
> - Cost report showing dollars per million tokens for every model you run
> - Failure day: kill a node, fill a disk, cut the network, then write down what happened
>
> Pick 2 or 3. Keep them running for a week. Write about what broke and how you fixed it. That's your resume.

## Thread Context

- Single post. The conversation search returned no replies at the time of this note.
- The claim about what job postings ask for is the author's own observation; no source was given.

## Useful Replies

None found.

## Media

No images or videos.

## Extracted Tip / Why Useful

- A practical checklist for AI serving and platform skills: vLLM serving with throughput metrics, load testing to the breaking point, self-healing on Kubernetes, queue-based GPU autoscaling with scale to zero, one-command Terraform create and destroy, GPU observability with a single meaningful alert, small-or-big model routing, checkpoint resume, canary release with automatic rollback, fair GPU sharing across teams, cost per million tokens, and chaos drills.
- The advice is to build only 2 or 3, run them for a week, and write up failures and fixes. The write-up is the evidence.

## Topics

- Kubernetes and AI Infrastructure
- Inference and Serving (vLLM)
- MLOps, Observability, and Cost
- Careers and Hiring
