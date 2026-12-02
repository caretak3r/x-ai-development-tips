# Prompt: Recover My Program's Minimal Semantic Model

**Source:** [https://x.com/infinterenders/status/2119676620680339490](https://x.com/infinterenders/status/2119676620680339490)  
**Author:** @infinterenders  
**Date:** 2026-11-09 (America/New_York)  
**Found in:** bookmarks and likes

## Original Text

> this prompt is already god tier. here's the elaborate version : 
>
> "Recover my program's minimal semantic model.
>
> 1. State: every value that changes what the user sees
> 2. Transitions: what commutes, what's idempotent, what's order-dependent
> 3. Dependencies: what must be true before each effect fires
>
> Then find:
> → nondeterminism in awaits, retries and event order
> → invariants enforced by hope
> → one fact stored in two places, drifting
> → work that never reaches the screen
>
> Last, split my refactors into "provably equivalent" and "trust me". For each "trust me", give the smallest input that breaks it."
>
> your app already has a formal semantics. you just haven't met it

## Thread Context

It extends an earlier post by @steveruizok: "find all of the implicit state machines in my app". The author gives the longer version below.

Thread fetch: conversation search returned 13 replies (the post shows 10 direct replies); 2 kept as useful.

## Useful Replies

- @kr4chinin ([link](https://x.com/kr4chinin/status/2121204520520986869)): @kr4chinin built a skill from this post called /recover-semantic-model (link in the reply).
- @alexlee20122022 ([link](https://x.com/alexlee20122022/status/2119796773074194800)): Says "invariants enforced by hope" is the first thing to check when a codebase starts surprising you, because a rule nobody wrote down is the first to break.

## Extracted Tip / Why Useful

Ask the agent to recover the program's minimal semantic model: (1) State, every value that changes what the user sees; (2) Transitions, what commutes, what is idempotent, what is order-dependent; (3) Dependencies, what must be true before each effect fires.

Then ask it to find nondeterminism in awaits, retries and event order; invariants enforced by hope; one fact stored in two places and drifting; and work that never reaches the screen.

Finally ask it to split your refactors into "provably equivalent" and "trust me", and for each "trust me" to give the smallest input that breaks it.

**Caveats:**
- It is a review prompt, not a proof. Treat its "provably equivalent" claims as hypotheses and check them with tests.

## Links

- Quoted post by @steveruizok: https://x.com/steveruizok/status/2116552016218710389

## Topics

- Prompt Engineering
- Code Review
- State Machines
- Refactoring
- Agents
