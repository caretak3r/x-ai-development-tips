# Prototype First, Write the Design Doc After

**Source:** [https://x.com/copyconstruct/status/2131251915631821152](https://x.com/copyconstruct/status/2131251915631821152)  
**Author:** @copyconstruct  
**Date:** 2026-12-10 (America/New_York)  
**Found in:** likes

## Original Text

> For new projects, I go straight to prototyping multiple ideas.
>
> Once I've played with the prototypes, know all the tradeoffs, and have good benchmarks, I write a design doc.
>
> LLMs are way better at coding than writing a design doc, which often needs extensive manual edits from me

## Thread Context

A single post with no media. The conversation search returned 14 posts. The author answered a few follow-up questions about when requirements get set, and the other replies were mostly agreement or short questions.

## Useful Replies

- @copyconstruct ([link](https://x.com/copyconstruct/status/2131256695079014826)), asked when the spec and assumptions get defined: going in, they know the hard constraints and the general why, how and what. Prototyping teaches them the problem and the practical considerations, which then lets them refine and negotiate the hard requirements with stakeholders.
- @copyconstruct ([link](https://x.com/copyconstruct/status/2131263744370212882)): there are "hard hard constraints" (not negotiable) and "hard constraints" (negotiable). People often mistake negotiable ones for non-negotiable ones.
- @Vikas_Rathii ([link](https://x.com/Vikas_Rathii/status/2131257833249464583)): the doc is a record of tradeoffs already learned, and the model was not there for the prototyping. Feeding it the benchmark results first might close some of the gap.
- @yossiamar_cto ([link](https://x.com/yossiamar_cto/status/2131339130520973580)): the design doc now records decisions made after the prototypes instead of guesses made before them, and reviews get shorter because the tradeoffs are already measured.
- @iRehmanAhmad ([link](https://x.com/iRehmanAhmad/status/2131341228147118293)): an LLM-written design doc sounds confident long before it is correct, and the edit pass is where the actual thinking happens.
- @RubanBhatia ([link](https://x.com/RubanBhatia/status/2131259688465617172)) described the opposite order that also works for them: plan heavily first, then let coding agents run long tasks with strong verification and context.

## Media

None.

## Extracted Tip / Why Useful

Now that code is cheap to produce with agents, flip the usual order for new projects.

- **Build several prototypes first.** Use agents to try multiple approaches quickly and learn the real tradeoffs.
- **Benchmark them.** Get numbers before committing to a design.
- **Write the design doc last,** as a record of decisions and measured tradeoffs, not a set of guesses.
- **Start with the hard constraints you already know,** and use what the prototypes teach you to renegotiate the requirements that turn out to be negotiable.
- **Expect to edit the doc by hand.** The author finds LLMs much better at coding than at writing design docs. If you do have a model draft it, give it the prototype findings and benchmark results, since it did not see the experiments.

**Caveats:**
- This is one engineer's workflow for new projects. A reply notes that planning first and then letting agents run also works when verification and context are strong.
- No examples of the resulting design docs were shared in the thread.

## Topics

- Coding Agents
- Software Design and Design Docs
- Prototyping
- Benchmarking
- Best Practices
