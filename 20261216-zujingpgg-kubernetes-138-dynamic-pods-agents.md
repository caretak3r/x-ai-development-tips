# Kubernetes 1.38 Dynamic Pods: Reuse a Running Pod for Short Agent Tasks

**Source:** [https://x.com/zujingpgg/status/2133338394428399829](https://x.com/zujingpgg/status/2133338394428399829)  
**Quoted post:** [https://x.com/kubernetesio/status/2133264264211169605](https://x.com/kubernetesio/status/2133264264211169605)  
**Author:** @zujingpgg  
**Date:** 2026-12-16 (America/New_York)  
**Found in:** likes (the quoted @kubernetesio release post was also liked)  
**Release blog:** [Kubernetes v1.38: The Lotus of the Heart](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)

## Original Text

The post is in Chinese. English translation:

> Kubernetes v1.38 actually changed the old "Pods are immutable" rule for AI agents?
>
> Before, once a Pod was created its spec was locked, so an AI agent running a short task had to go through scheduling, networking and initialization all over again.
>
> Now K8s v1.38 ships Dynamic Pods (Alpha): you can add and remove containers in a running Pod, and even mount emptyDir, ConfigMap and Secret dynamically.
>
> The official blog even names AI agents directly: do not rebuild the Pod every time you take a short job, just reuse the existing environment.
>
> It also brings a whole AI infrastructure bundle: in-place Pod resize goes Stable, DRA can partition GPUs (no more holding a whole card), and ML topology-aware scheduling goes Beta.

The quoted @kubernetesio post links the v1.38 release blog.

## What the Release Blog Says

Checked against the official blog:

- **Alpha: Dynamic Pods.** A new `pods/dynamic` subresource. With the `DynamicContainers` feature gate, Kubernetes lets you add and remove regular containers in eligible running Linux Pods. The `DynamicNodeLocalEphemeralVolumes` feature gate extends this to node-local ephemeral volumes such as `emptyDir`, `configMap` and `secret`. The blog names AI agents that start new containers for short-lived tasks as the motivating workload. (KEP #5972 and KEP #6395.)
- **Stable: Pod-level resources and in-place Pod-level resize.** Set a shared CPU, memory and hugepages budget in `spec.resources` and change requests and limits without recreating the Pod. Enabled by default on Linux nodes. The blog says to read about the swap behavior change first if nodes use `LimitedSwap`.
- **Stable: DRA partitionable devices.** Drivers can advertise ways to partition a physical device such as a GPU. Workloads request a whole device or a partition, and the scheduler prevents conflicting partitions. The `DRAPartitionableDevices` gate is locked on.
- **Beta: Workload-aware scheduling.** Topology-aware scheduling, the CompositePodGroup API, reusable scheduling APIs for workload controllers, and Job integration (`spec.scheduling`) graduate to Beta. It remains opt-in.

## Thread Context

The thread had 65 replies when read (all pages fetched), mostly in Chinese. Many are reactions. The author replied to @chrissick that agents have become first-class citizens from 1.38 on, and to @Jaciezyt that a single local machine and a multi-tenant cloud are different scenarios. The @kubernetesio post had 7 posts in its thread; @Jusplex asked why anyone needs Dynamic Pods when a Deployment can roll out a new Pod, and @WanDeFoo answered that it exists to serve AI agents.

## Useful Replies

Translated from Chinese unless noted.

- @CHMU369 ([link](https://x.com/CHMU369/status/2133424027821855133)): short agent tasks are slowed by image pulls and cold start, not the few seconds of scheduling. Without pre-warmed images Dynamic Pods saves little. Once the spec is mutable, assumptions in rolling updates, HPA and auditing must be rechecked. Ephemeral containers have been stable since 1.25 and already cover debugging.
- @odone63907213 ([link](https://x.com/odone63907213/status/2133401430962880689)): reusing the Pod saves the scheduling seconds, but the expensive part is the runtime inside the container starting from zero (image pulled, dependencies installed).
- @Kyle9mqa ([link](https://x.com/Kyle9mqa/status/2133427666661560595)): a tool call that runs for tens of seconds can spend longer in cold start than in work. The production question is resource accounting: if added containers do not go through scheduling again, do CPU and memory requests and limits still mean anything?
- @C_C_W_U ([link](https://x.com/C_C_W_U/status/2133442164520808856)): test isolation with two tasks. The first writes a random marker into a shared directory; after the container swap, the second lists the directory. If it sees the marker, decide which tasks are allowed to share that environment.
- @DeaglePc ([link](https://x.com/DeaglePc/status/2133356246443188508)): reusing one Pod for back-to-back tasks means cleaning up temp files and zombie processes left by the previous task.
- @zhushen12580 ([link](https://x.com/zhushen12580/status/2133446931317915976)): a newly added emptyDir can be mounted into the new task container, but existing containers' volumeMounts still cannot change; the two switches are separate. The reply has an image that the thread fetch did not return, so it is not included here.
- @AIToolHunterCN ([link](https://x.com/AIToolHunterCN/status/2133399767216709847)): dynamic Secret mounts decouple credential lifetime from the Pod. Write platform rules for who removes the Secret when a task ends and when it expires, or convenience turns into standing access.
- @brioche869 ([link](https://x.com/brioche869/status/2133442124205183247), English): agent identity and the workload identity layer both need to change to reuse a Pod.
- @wy_rover ([link](https://x.com/wy_rover/status/2133378092773343650)) and @chenbodev ([link](https://x.com/chenbodev/status/2133373948461224444)): isolation and audit need to be rethought, GitOps drift becomes a concern, and Alpha is not for production.
- @xu_paco ([link](https://x.com/xu_paco/status/2133377477846421696)): the need existed before agents; in-place resize and Pod restart work were the groundwork, and agents sped up the launch.
- @chrissick ([link](https://x.com/chrissick/status/2133367111405957599)): still too heavy; lightweight sandboxes are more practical for agents. @Jaciezyt ([link](https://x.com/Jaciezyt/status/2133481413685207211)) added that seatbelt or bwrap plus a proxy is enough, and the author answered that local single-user and cloud multi-tenant are different cases.
- @spar_raj ([link](https://x.com/spar_raj/status/2133488165466083521), English, on the @kubernetesio post): leader election recovery without restarting the controller manager will save many cache rebuilds. This item was not checked against the blog.

## Media

The source post and the quoted @kubernetesio post have no images or videos. No GitHub repositories are linked.

## Extracted Tip / Why Useful

- Kubernetes 1.38 adds an Alpha path to reuse a warm Pod for agent tasks: add and remove containers and node-local ephemeral volumes through `pods/dynamic`, behind the `DynamicContainers` and `DynamicNodeLocalEphemeralVolumes` feature gates, on eligible Linux Pods.
- Measure where your agent task latency actually goes before adopting it. Several replies say image pull and runtime start dominate, not scheduling, so pre-warmed images may matter more.
- If you reuse Pods across tasks, treat the Pod as shared state: test for leftover files with a marker test, clean up processes, and decide which tasks may share an environment.
- Treat dynamically mounted Secrets as a credential lifecycle problem: define removal and expiry when the task ends, and revisit workload identity if several tasks share one Pod.
- For AI infrastructure in the same release: DRA partitionable devices (GPU partitions) and in-place Pod-level resize are Stable; workload-aware scheduling, including topology-aware scheduling, is Beta and opt-in.

**Caveats:**
- Dynamic Pods is Alpha and off by default. Replies recommend keeping it out of production.
- Resource accounting for added containers, audit, rolling update and HPA behavior with a mutable spec were raised as open questions in the thread, not answered.
- For single-user local agents, replies suggest lighter sandboxes (seatbelt, bwrap plus a proxy) may be enough.

## Topics

- Kubernetes
- AI Agent Infrastructure
- Agent Sandboxing and Isolation
- GPU Scheduling and DRA
- Secrets and Workload Identity
