# Spec vs Papers Audit Prompt: Find P0s From Diverging Best Practices

**Source:** [https://x.com/goodalexander/status/2130739950207316355](https://x.com/goodalexander/status/2130739950207316355)  
**Author:** @goodalexander  
**Date:** 2026-12-09 (America/New_York)  
**Found in:** likes

## Original Text

> the best LLM hack I know is this:
>
> "Look up the best academic papers related to this specification document and identify where the spec diverges from best practices. Afterwards audit the codebase and confirm any p0 or p1s resulting from non conformance with best practices"

## Thread Context

A single post with no media. The conversation search returned 34 posts. The author clarified what "best" means and where the approach is weaker, and several replies added guardrails against hallucinated citations.

## Useful Replies

- @goodalexander ([link](https://x.com/goodalexander/status/2130755971282534486)): "best" is measured by P0 yield, meaning how likely the agent is to catch something catastrophic.
- @goodalexander ([link](https://x.com/goodalexander/status/2130744069940990364)): trading is different, because academic papers there have built-in adverse selection outside portfolio optimization and risk management.
- @deeponailabs ([link](https://x.com/deeponailabs/status/2130743274478649841)): ask it to quote the paper section, or it invents citations.
- @Kurt0ne ([link](https://x.com/Kurt0ne/status/2130764096337518815)): do not ask the model to find papers, since it will hallucinate citations. Give it the real papers in context.
- @Rk1ngggg ([link](https://x.com/Rk1ngggg/status/2130760496575926509)): findings need evidence anchors: quote the spec line, the code path, and a failing test or static analysis hit, or the audit becomes confident speculation.
- @abyssroku ([link](https://x.com/abyssroku/status/2130746503396475094)): careful, it will also find a paper supporting whatever the spec already says.
- @proximalcoast ([link](https://x.com/proximalcoast/status/2130756586071044293)): P0/P1 triage is weak from a model that cannot run the test suite.
- @kain ([link](https://x.com/kain/status/2130762821982199841)) disagreed: the model may overfit to unvetted material, many best practices are already in the weights, and a better setup may be a small set of agents that pull and distill papers into a vetted reference first. @jrosenfeld13 ([link](https://x.com/jrosenfeld13/status/2130794378763571395)) argued the opposite, that the agent learns in context what is relevant and that new or niche practices are not in the weights.
- @dev0xx_ ([link](https://x.com/dev0xx_/status/2130742897008099776)): on their projects it tends to over-change everything, so they stick to small controlled steps.
- @zoomer_tate ([link](https://x.com/zoomer_tate/status/2130765988052476081)) uses research search tools such as [Consensus](https://consensus.app) or Exa to find the papers.

## Media

None.

## Extracted Tip / Why Useful

A two-stage audit prompt for finding serious bugs that come from a weak spec, not just from bad code:

1. Compare the specification against the research literature and list where it diverges from best practices.
2. Audit the codebase for P0 and P1 issues caused by those divergences.

Refined with what the thread added:

- **Supply the papers yourself** or use a real research search tool, instead of trusting the model to recall them.
- **Require quotes and anchors** for every finding: the paper section, the spec line, the code path, and ideally a failing test or static analysis hit.
- **Let the agent run tests** so P0/P1 calls are checked, not guessed.
- **Watch for confirmation bias.** The model can find a paper that backs whatever the spec already says.
- **Report, do not rewrite.** Ask for a findings list and fix in small controlled steps, since one reply saw it rework the whole project.

**Caveats:**
- The author rates it by how often it catches catastrophic issues, but shares no numbers.
- In fields where published research is unreliable (the thread mentions trading), papers can mislead.
- Replies are split on whether pulling in papers helps or makes the model overfit to unvetted material.

## Topics

- Prompt Engineering
- Code Review and Auditing
- Specs and Requirements
- Coding Agents
- Hallucination Mitigation
