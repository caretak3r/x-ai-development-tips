# Software Factory in Five Layers: Intent, Agents, Codebase, Proof, Math (Lauren Tan's Repos)

**Source:** [https://x.com/0xCodez/status/2136936459206623630](https://x.com/0xCodez/status/2136936459206623630)  
**Author:** @0xCodez  
**Date:** 2026-12-26 (America/New_York)  
**Found in:** likes

## Original Text (excerpt)

> Lauren Tan shared her personal setup and 10 GitHub repos for building software factories overnight.
>
> it's a 5-layer system that sets you up with a fully autonomous team of agents and saves $10K/month:
>
> LAYER 1: INTENT. the agent says your goal back before it writes any code
> LAYER 2: AGENTS. one lead bot splits the work and never writes code
> LAYER 3: CODEBASE. make the wrong way impossible, so nobody has to catch it
> LAYER 4: PROOF. no video or screenshot, no merge
> LAYER 5: MATH. for the few things that can never break
>
> build it in this order:
> 1. turn every mistake into a lint rule
> 2. delete the old code agents copy from
> 3. let one agent prove its own work
> 4. only then add more agents
>
> start with step 4 and you just get slop faster.

### Repos listed in the post

01. [pstack: skill pack, 60 skills, start with /poteto-mode](https://github.com/cursor/plugins/tree/main/pstack)
02. [how: explains how your codebase works](https://github.com/poteto/how)
03. [noodle: run a team of agents from skills](https://github.com/poteto/noodle)
04. [brainmaxxing: memory in plain markdown](https://github.com/poteto/brainmaxxing)
05. [React Compiler: checks the Rules of React](https://github.com/facebook/react/tree/main/compiler)
06. [verification skill example: a map of everything a user can do in the app](https://github.com/poteto/verification-skill-example)
07. [Playwright: the agent clicks through the real app](https://github.com/microsoft/playwright)
08. [Bombadil: explores the UI on its own to find bugs](https://github.com/antithesishq/bombadil)
09. [TLA+: checks every state the system can reach](https://github.com/tlaplus/tlaplus)
10. [Lean: proves the algorithm is right](https://github.com/leanprover/lean4)

## Thread Context

- The post has 5 images and quotes a post by @0xMovez ([https://x.com/0xMovez/status/2133566261262995619](https://x.com/0xMovez/status/2133566261262995619)) about using AGENTS.md, a ticket queue and a persistent mode to get PRs overnight. The images were not transcribed for this note.
- All 54 posts in the conversation were read. The author's own replies are thanks only.
- A Grok reply in the thread ([https://x.com/grok/status/2137042994301677943](https://x.com/grok/status/2137042994301677943)) says Lauren Tan (@poteto) did open-source pstack, noodle and brainmaxxing and talks publicly about the other items, but did not package them as this 5-layer system; the layers, the 10-repo list and the "$10K/month" figure are the poster's framing.
- Related notes in this repo: [poteto restate-my-goals prompt](20260928-poteto-restate-my-goals-prompt.md), [AI software factory on Kubernetes](20261110-piotr_minkowski-ai-software-factory-k8s.md).

## Useful Replies

- **@Nate3AI** ([link](https://x.com/Nate3AI/status/2137071991245148236)): Installing 60 third-party skills unread is a supply-chain risk. Vet each one or write your own.
- **@readnwriteEng** ([link](https://x.com/readnwriteEng/status/2137046032932634852)): The proof layer would have saved them: an overnight batch "succeeded" 15 nights in a row with a missing API key, produced nothing, and nobody was alerted.
- **@hello_orbifield** ([link](https://x.com/hello_orbifield/status/2137049183706321307)): Would install layer 4 first. Passing tests meant little; screenshot or video proof caught the broken states the agent reported as done.
- **@MindnMachineLab** ([link](https://x.com/MindnMachineLab/status/2137142189109260393)): The bottleneck moves rather than disappears: from writing code to writing good tickets and reviewing PRs you did not watch being made.
- **@Fresh2death992** ([link](https://x.com/Fresh2death992/status/2137302130583036305)): Tried it this way and found it better to build an orchestrator for each piece.
- **@daredevilized** ([link](https://x.com/daredevilized/status/2137155951522419010)): Open question on when a mistake should become a lint rule versus a memory note (recurring twice, or one costly failure). No answer was posted.

## Media

Images are embedded from their original URLs. They were not saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Post image 1 (not transcribed)](https://pbs.twimg.com/media/HafsTcBXgAAxmKP.jpg)  
Original URL: https://pbs.twimg.com/media/HafsTcBXgAAxmKP.jpg

![Post image 2 (not transcribed)](https://pbs.twimg.com/media/HafsTciXcAAIfNI.jpg)  
Original URL: https://pbs.twimg.com/media/HafsTciXcAAIfNI.jpg

![Post image 3 (not transcribed)](https://pbs.twimg.com/media/HafsTcBWgAAC55W.jpg)  
Original URL: https://pbs.twimg.com/media/HafsTcBWgAAC55W.jpg

![Post image 4 (not transcribed)](https://pbs.twimg.com/media/HafsTcuWYAAAjyk.jpg)  
Original URL: https://pbs.twimg.com/media/HafsTcuWYAAAjyk.jpg

![Post image 5 (not transcribed)](https://pbs.twimg.com/media/HafsTcCWAAAnZYS.jpg)  
Original URL: https://pbs.twimg.com/media/HafsTcCWAAAnZYS.jpg

### Repository previews

[![cursor/plugins](https://opengraph.githubassets.com/1/cursor/plugins)](https://github.com/cursor/plugins/tree/main/pstack)  
Original URL: https://opengraph.githubassets.com/1/cursor/plugins

[![poteto/how](https://opengraph.githubassets.com/1/poteto/how)](https://github.com/poteto/how)  
Original URL: https://opengraph.githubassets.com/1/poteto/how

[![poteto/noodle](https://opengraph.githubassets.com/1/poteto/noodle)](https://github.com/poteto/noodle)  
Original URL: https://opengraph.githubassets.com/1/poteto/noodle

[![poteto/brainmaxxing](https://opengraph.githubassets.com/1/poteto/brainmaxxing)](https://github.com/poteto/brainmaxxing)  
Original URL: https://opengraph.githubassets.com/1/poteto/brainmaxxing

[![poteto/verification-skill-example](https://opengraph.githubassets.com/1/poteto/verification-skill-example)](https://github.com/poteto/verification-skill-example)  
Original URL: https://opengraph.githubassets.com/1/poteto/verification-skill-example

[![antithesishq/bombadil](https://opengraph.githubassets.com/1/antithesishq/bombadil)](https://github.com/antithesishq/bombadil)  
Original URL: https://opengraph.githubassets.com/1/antithesishq/bombadil

## Extracted Tip / Why Useful

- Build an agent "software factory" in order, from guardrails to scale:
  1. Turn every repeated mistake into a lint rule or check, so the wrong way is impossible rather than caught in review.
  2. Delete old code and patterns that agents would copy.
  3. Make a single agent prove its own work (screenshots, video, real browser runs with Playwright, UI exploration with Bombadil) before merging.
  4. Only then add more agents, with one lead agent that splits work and does not write code.
- Start each task by having the agent restate the goal before coding (intent), and keep lessons in plain markdown memory so they survive sessions.
- Reserve formal methods (TLA+ for state spaces, Lean for proofs) for the few parts that must never break.
- Skipping straight to many agents without the earlier steps "just gets slop faster".

**Caveats:**
- The 5-layer packaging and the cost savings claim are the poster's framing, not Lauren Tan's, per the Grok reply.
- Vet third-party skill packs before installing them; they run with your agent's permissions.
- Add alerting on empty or failed overnight runs; "success" without output is a common silent failure.

## Topics

- Software Factories and Coding Agents
- Agent Skills and Harness Engineering
- Verification and Proof of Work
- Lint Rules and Guardrails
- Formal Verification (TLA+, Lean)
