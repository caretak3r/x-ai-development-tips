# Jev as a Prose Linter: Yes/No Rule Checks for Writing

**Source:** [https://x.com/hammer_mt/status/2130780257620005027](https://x.com/hammer_mt/status/2130780257620005027)  
**Author:** @hammer_mt  
**Date:** 2026-12-09 (America/New_York)  
**Found in:** likes

## Original Text

> Jev as a code linter for knowledge work

The post is a single screenshot (below). The author's first reply ([link](https://x.com/hammer_mt/status/2130781353667109361)) links the write-up: [Kate-lint: linting prose like code (Every Frontier)](https://frontier.every.to/experiments/kate-lint-linting-prose-like-code). Only the page's summary and opening could be read; the rest of the page did not come through.

## Thread Context

Kate-lint is an Every experiment: "A prose linter that checks drafts against Kate's 153 editing rules, using code for mechanical rules and Jev's yes/no probabilities for judgment calls." The rules come from Kate Lee, Every's editor in chief, whose editing had already been turned into an AI editor skill. The question the experiment asks is whether linting writing while you write, the way programmers get a red squiggle from a code linter, produces drafts that break fewer rules and read better.

The screenshot shows how one judgment rule is checked. Jev is asked a yes/no question about a single sentence: "Does this sentence break the house editing rule below, so that Kate (Every's editor in chief) would change it?", followed by the sentence and the rule text (here SG-025, Independent vs Dependent Clauses). Jev returns a probability of yes (0.60), which is compared with a per-rule bar (0.50), so the sentence is flagged. A panel shows all nine judgment questions for that sentence on a later run, each with its own bar. The rules are grouped into nine tiers.

The conversation search returned 21 posts, including several replies from the author.

## Useful Replies

- @hammer_mt ([link](https://x.com/hammer_mt/status/2130866136057061432)), asked for a repo: it is very specific to Every, but you can give your own rules to Claude and ask it to use Jev as a code linter for writing.
- @aritro_bh ([link](https://x.com/aritro_bh/status/2130802361824346321)): the same sentence scored 0.60 and then 0.57 on a later run. That is close enough to the 0.50 bar that the flag could flip between runs.
- @wpenman ([link](https://x.com/wpenman/status/2130798025203240963)) argued the flag in the screenshot looks wrong for the stated rule ("In fact" is not a clause, and removing the commas would hurt readability). @hammer_mt ([link](https://x.com/hammer_mt/status/2130798756903682153)) replied that it still needs tuning by the editors and is meant to demonstrate the idea.
- @jonbaldie ([link](https://x.com/jonbaldie/status/2130976524992176597)) asked whether extra context beyond the passage is needed for the judgment. @hammer_mt ([link](https://x.com/hammer_mt/status/2130999449035944234)): they expect to tune it by adding examples.
- @hammer_mt ([link](https://x.com/hammer_mt/status/2130807936247091576)): the goal is for writing to arrive with fewer edits to make.
- @jeremiahw ([link](https://x.com/jeremiahw/status/2130785974640881698)): this works because the hard part, writing down your definitions of good, was already done.

## Media

The screenshot could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files, so it is embedded from its original URL.

![Kate-lint flag: the yes/no question Jev was asked, its P(yes) of 0.60 against a 0.50 bar, and nine rule scores for the sentence](https://pbs.twimg.com/media/HZINSG4XsAAC7zz.jpg)  
Original URL: https://pbs.twimg.com/media/HZINSG4XsAAC7zz.jpg

## Extracted Tip / Why Useful

You can lint any written work against a style guide the way a code linter checks code, by splitting rules into two kinds.

- **Mechanical rules go in code.** Things like the Oxford comma or punctuation placement can be checked deterministically.
- **Judgment rules become one yes/no question per sentence per rule.** Ask the model whether this sentence breaks this rule so that the editor would change it, include the rule text with examples, and read back a probability instead of a free-text opinion.
- **Give each rule its own threshold.** Flag only when the probability passes that rule's bar, and show the exact question and score when a flag is inspected, so a writer can see why it fired.
- **Run it while writing, not only at the end,** so fixes are cheap, like a red squiggle in an editor.
- **Tune with examples.** The author says rules still need tuning by the editors and plans to add examples.

The same pattern applies to agent output review: turn a written standard (such as AGENTS.md rules or a review checklist) into per-item yes/no checks with thresholds.

**Caveats:**
- Scores near the bar are unstable across runs (0.60 then 0.57 against a 0.50 bar), so borderline flags can flip. Consider bars with margin or averaging several runs.
- A reply argues the example flag in the screenshot is a wrong call for the stated rule, and the author agrees it still needs tuning.
- The posts do not explain what Jev is beyond returning yes/no probabilities, and the full write-up could not be read.

## Topics

- LLM as Judge
- Evals
- Prompt Engineering
- Writing and Editing Tools
- Developer Tooling
