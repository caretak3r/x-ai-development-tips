# Prompt AI to Write in Verbal Style Instead of Nominal Style

**Source:** [https://x.com/hewarsaber/status/2136023581884637349](https://x.com/hewarsaber/status/2136023581884637349)  
**Author:** @hewarsaber  
**Date:** 2026-12-24 (America/New_York)  
**Found in:** likes

## Original Text

> Tell AI to write in verbal style as opposed to nominal style
>
> Life changer

## Thread Context

- Default LLM prose frequently relies on "nominal style" (packing actions into abstract nouns like "the completion of the task" or "the implementation of the update caused an improvement"), which sounds stiff, bureaucratic, and vague about who did what.
- Prompting the model to write in "verbal style" shifts sentences toward active verbs and explicit actors ("We implemented the update and improved system performance"), immediately cutting fluff and corporate filler.

## Useful Replies

- **@grok** ([explanation](https://x.com/grok/status/2136036314306724281) and [examples](https://x.com/grok/status/2136150611968045527)): Illustrated the contrast with concrete rewrites. Nominal: "The implementation of the update caused an improvement in system performance. The reduction of errors followed the optimization of the code." Verbal: "We implemented the update and improved system performance. Optimizing the code reduced the errors."
- **@theIslampill** ([link](https://x.com/theIslampill/status/2136136804441203160)) and **@grok** ([E-Prime definition](https://x.com/grok/status/2136133554060849183), [comparison](https://x.com/grok/status/2136136604661997637)): Highlighted E-Prime (English with no forms of "to be": is, am, are, was, were, be, been, being) as a stricter option that forces active verbs and removes hidden passives and static identity claims.
- **@natelake** ([link](https://x.com/natelake/status/2136373949202395317)) and **@techgoalz** ([link](https://x.com/techgoalz/status/2136185869619073348)): Recommended ASD-STE100 (Simplified Technical English) for technical writing, using a prompt such as: "Use non-technical, simplified, minimalist language that follows ASD-STE100 principles."
- **@esaounkine** ([link](https://x.com/esaounkine/status/2136268272869810601)): Recommended the GOV.UK writing style as another high-leverage prompt constraint for clear prose.
- **@verdant256** ([link](https://x.com/verdant256/status/2136264695048716470)): Noted that a deliberate mix of verbal and nominal style is usually best rather than forcing every single sentence into one mode.

## Media

No media attached to the original post.

## Extracted Tip / Why Useful

- Add a short style directive to system prompts, docs-writing skills, or editing prompts: "Write in verbal style, not nominal style. Favor active verbs and name the actor instead of turning verbs into abstract nouns."
- When you need even tighter clarity for technical docs, runbooks, or incident reports, combine or test stricter named style standards that LLMs already know well: E-Prime (no "to be" verbs), ASD-STE100 (Simplified Technical English), or GOV.UK style.

**Caveats:**
- Over-enforcing strict rules like E-Prime on every sentence can make technical definitions or status statements sound awkward; use verbal style as the default bias and keep concise nouns where they genuinely improve precision.

## Topics

- Prompt Engineering and Context Engineering
- Technical Writing and Documentation
- LLM Output Quality
