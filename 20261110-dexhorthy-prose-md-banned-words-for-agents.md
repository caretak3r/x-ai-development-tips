# prose.md and Banned Word Lists to Cut AI Writing Tics

**Source:** [https://x.com/dexhorthy/status/2120303838813188195](https://x.com/dexhorthy/status/2120303838813188195)  
**Author:** @dexhorthy  
**Date:** 2026-11-10 (America/New_York)  
**Found in:** bookmarks and likes

## Original Text

> @AlexReibman gstack had a good banned words list and @0xblacklight contributed this prose.md which i like - not holistic but mix it in. https://github.com/humanlayer/skills/blob/main/plugins/rpi/skills/rpi/references/prose.md

## Thread Context

dexhorthy replied to AlexReibman, who asked for a skill that mixes a Hemingway-style editor, a spellchecker and a detector for weird AI phrases (for example "smoking gun", "load-bearing", "it's not X, it's Y").

Thread fetch: conversation search returned 28 replies (the post shows 3 direct replies); 3 kept as useful. Only the first page of 25 was read.

## Useful Replies

- @ethanwalkerman ([link](https://x.com/ethanwalkerman/status/2120558031767576839)): Banned lists catch the usual suspects for a while, then the model finds a new phrasing. Highlighting sentences and rewriting them yourself keeps the tics from creeping back.
- @rocksnackz ([link](https://x.com/rocksnackz/status/2120579991830491505)): Try truncating output, for example tell the model to keep things under 100 words.
- @brianrey_x ([link](https://x.com/brianrey_x/status/2120593715731517627)): Idea: a small model fine-tuned to rewrite text more naturally, or one model to generate and another to rewrite. Notes a benchmark exists for this.

## Media

Images below are embedded from their original URLs. They could not be uploaded to this repo because the GitHub tool only pushes text; local copies exist for a later binary push.

[![Social preview of humanlayer/skills](https://opengraph.githubassets.com/1/humanlayer/skills)](https://github.com/humanlayer/skills)  
Linked repo (not cloned or read): https://github.com/humanlayer/skills

## Extracted Tip / Why Useful

Keep a banned-words list (dexhorthy says gstack has a good one) and mix in the prose.md reference from the humanlayer skills repo. He notes it is not holistic, so treat it as one input.

From the thread: banned lists only work for a while, because the model finds a new way to say the same thing. Pair a list with a length limit on output and with human rewriting of the flagged sentences.

**Caveats:**
- The thread shows no single fix. Several people disagreed on which model writes least like AI, and an anti-slop skill that was recommended got criticized for having sloppy copy of its own.

## Links

- prose.md: https://github.com/humanlayer/skills/blob/main/plugins/rpi/skills/rpi/references/prose.md
- Original question by @AlexReibman: https://x.com/AlexReibman/status/2120302938048569501

## Topics

- Prompt Engineering
- Skills
- Writing Quality
- Agent Output
