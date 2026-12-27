# 20 AI Engineering Concepts Card Set (Agent Swarms to Model Routing)

**Source:** [https://x.com/Av1dlive/status/2136905265006141468](https://x.com/Av1dlive/status/2136905265006141468)  
**Author:** @Av1dlive  
**Date:** 2026-12-26 (America/New_York)  
**Found in:** likes

## Original Text

> i am begging you to learn these 20 ai engineering concepts before 2027:

The post itself is 20 image cards, one per concept. Each card has a diagram, "The idea", "What to know" points, free resources, and a paper reference.

## The 20 Concepts (read from the card titles)

1. Agent Swarms
2. Persistent Agents
3. Formal Verification: Lean 4, TLA+, Z3
4. Graders & Meta-Verification
5. Computer Use Agents (CUA)
6. Cross-Session & A2A Coordination
7. Agent Sandboxes
8. Test-Time Compute Scaling
9. Agent Evals & Trajectory Grading
10. RLVR, GRPO & Process Reward Models
11. Continual Learning
12. Software Factories (Dark Factories)
13. Harness Engineering
14. Spec-Driven / Brief Engineering
15. Graph & Loop Engineering
16. Agent Skills (SKILL.md)
17. Self-Improving Memory & Distillation
18. Long-Horizon Reliability
19. Context Engineering & Compaction
20. Model & Token Routing

Card 1 (Agent Swarms) was read in full:

- The idea: many specialized agents run in parallel under a coordinator. Workers pull tasks from a shared board, and a merge or arbitration step combines their results.
- What to know: fan out only independent work; the shared board is the contract (each task needs an owner, a status and a result format so two workers do not claim the same job); plan for swarm failure modes (stragglers, duplicate work, conflicting answers and runaway cost need timeouts, dedupe, arbitration and a budget).
- Resources listed: "How we built our multi-agent research system" (Anthropic Engineering), "AutoGen: multi-agent conversation framework" (Microsoft Research), "Building effective agents" (Anthropic Engineering). Paper: AutoGen, Wu et al. (2023).

For cards 2 to 20 only the title and the first lines of "The idea" were read (for example: harness engineering improves reliability by changing the scaffolding, not the base model; context engineering treats the context window like RAM, with prefix caching and selective eviction; model routing sends easy high-volume work to cheap models and hard judgment to frontier models). Open the original images for the full text.

## Thread Context

- No author continuation. The thread has only a few replies.

## Useful Replies

- **@starmexxx** ([link](https://x.com/starmexxx/status/2136936306932343029)): Singled out "the shared board is the contract" as the reason most swarms turn into duplicate work.
- **@chand_sinha_** ([link](https://x.com/chand_sinha_/status/2137112721997128181)): Called model and token routing the most important and least known layer.
- **@grok** ([link](https://x.com/grok/status/2136964967517638678)): Suggested "The Hitchhiker's Guide to Agentic AI" by Haggai Roitman (described as free on arXiv) as a reading that covers most of the list. Not verified here.

## Media

Images are embedded from their original URLs. They were not saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

### Card 1: Agent Swarms

![Agent Swarms card from @Av1dlive](https://pbs.twimg.com/media/HafP5_jbUAA2GdF.jpg)  
Original URL: https://pbs.twimg.com/media/HafP5_jbUAA2GdF.jpg

### All 20 card images (original URLs)

1. Agent Swarms: https://pbs.twimg.com/media/HafP5_jbUAA2GdF.jpg
2. Persistent Agents: https://pbs.twimg.com/media/HafP5_jbUAE2KzK.jpg
3. Formal Verification: Lean 4, TLA+, Z3: https://pbs.twimg.com/media/HafP5_maoAAxfPj.jpg
4. Graders & Meta-Verification: https://pbs.twimg.com/media/HafP5_naEAAJSQA.jpg
5. Computer Use Agents (CUA): https://pbs.twimg.com/media/HafP5_obYAAQ5_Z.jpg
6. Cross-Session & A2A Coordination: https://pbs.twimg.com/media/HafP6DpbwAA_u2K.jpg
7. Agent Sandboxes: https://pbs.twimg.com/media/HafP6DpaIAAqIN3.jpg
8. Test-Time Compute Scaling: https://pbs.twimg.com/media/HafP6DsakAAoar8.jpg
9. Agent Evals & Trajectory Grading: https://pbs.twimg.com/media/HafP6Dua0AEek_6.jpg
10. RLVR, GRPO & Process Reward Models: https://pbs.twimg.com/media/HafP6DtaQAEHOQ4.jpg
11. Continual Learning: https://pbs.twimg.com/media/HafP6D0boAASHkm.png
12. Software Factories (Dark Factories): https://pbs.twimg.com/media/HafP6DxbcAAG9nO.png
13. Harness Engineering: https://pbs.twimg.com/media/HafP6DybAAIEFk5.jpg
14. Spec-Driven / Brief Engineering: https://pbs.twimg.com/media/HafP6D0aQAAbx1q.png
15. Graph & Loop Engineering: https://pbs.twimg.com/media/HafP6DzaYAAMeJ5.jpg
16. Agent Skills (SKILL.md): https://pbs.twimg.com/media/HafP6EEaYAM7uMV.jpg
17. Self-Improving Memory & Distillation: https://pbs.twimg.com/media/HafP6HlbkAA1HXY.jpg
18. Long-Horizon Reliability: https://pbs.twimg.com/media/HafP6Hka8AE3xgM.jpg
19. Context Engineering & Compaction: https://pbs.twimg.com/media/HafP6HkboAAZLUZ.png
20. Model & Token Routing: https://pbs.twimg.com/media/HafP6HlakAAn7rA.jpg

## Extracted Tip / Why Useful

- Use this as a checklist of the vocabulary behind current agent systems. The practical thread through most cards is: put reliability in the harness (shared task boards, sandboxes, deterministic graders, bounded retry loops, explicit specs with acceptance checks) rather than hoping a bigger model fixes it.
- For multi-agent work specifically: only fan out tasks that do not depend on each other, give every task an owner, status and result format, and budget for stragglers and conflicting answers.

**Caveats:**
- This is a primer, not a source. Follow each card's listed resources for depth.

## Topics

- Agents and Multi-Agent Systems
- Harness Engineering
- Evals and Verification
- Context Engineering
- Learning Resources
