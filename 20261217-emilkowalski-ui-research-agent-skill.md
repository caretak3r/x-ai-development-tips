# /ui-research: An Agent Skill That Researches Real UI Patterns Before Implementation

**Source:** [https://x.com/emilkowalski/status/2133541558259515411](https://x.com/emilkowalski/status/2133541558259515411)  
**Author:** @emilkowalski  
**Date:** 2026-12-17 (America/New_York)  
**Found in:** bookmarks, likes  
**Skill page:** [https://aiforui.dev/skills/ui-research](https://aiforui.dev/skills/ui-research)  
**GitHub repository:** [emilkowalski/skills](https://github.com/emilkowalski/skills)

## Original Text

> New skill: /ui-research
>
> As the models get better at implementation, it's time to take care of the more difficult problems: what to build in the first place.
>
> This skill researches a problem area for you, looks at the existing patterns, and help you make an informed decision.

## Thread Context

- In the immediate reply ([link](https://x.com/emilkowalski/status/2133541630116614490)), @emilkowalski links the skill documentation at [https://aiforui.dev/skills/ui-research](https://aiforui.dev/skills/ui-research).
- Per the skill page, `/ui-research` is installed with `npx skills@latest add emilkowalski/skills --skill ui-research` and is designed for UI problems that other products have already solved well (such as command menus, undo flows, inline table editing, or text highlighting).
- The skill instructs the agent to:
  - Inspect 4 to 6 references, including at least one outside your product category and at least one open-source implementation.
  - Audit each reference against a consistent checklist: states, keyboard, touch, motion, and copy.
  - Cite the source of every finding (for example, whether it was read in source code, documented, or seen in a screenshot) rather than guessing from memory.
  - End with one concrete recommendation tailored to your project, and optionally produce a handoff prompt for an implementation agent.
- In a reply about his skill-authoring habit ([link](https://x.com/emilkowalski/status/2133585522077630663)), @emilkowalski notes a simple rule: if he does a workflow often, he turns it into a skill for ease of use.

## Useful Replies

- @liyownsmile ([link](https://x.com/liyownsmile/status/2133916399223603333)): Highlights a core rule from the skill ("Memory tells you where to look, never what you saw"), noting that agents otherwise fabricate specifics like menu timing from memory instead of measuring or checking real sources.
- @smnaymurrahman ([link](https://x.com/smnaymurrahman/status/2133561948461838556)): Suggests extending pattern research beyond the happy path to inspect failure states (empty, offline, no permission), since products differentiate most in edge and error states.
- @MonsterJane2 ([link](https://x.com/MonsterJane2/status/2133546955389477042)): Suggests having the handoff prompt also record which reference lost and why, so the implementation agent receives the trade-offs alongside the winning recommendation.
- @StayrealLoL ([link](https://x.com/StayrealLoL/status/2133822722686030263)): Points out that usage frequency constraints (first-run screen vs daily power-user screen vs once-a-month settings page) should be captured before scanning patterns so the recommendation fits the specific product rather than the generic category.
- @Wiiqvf ([link](https://x.com/Wiiqvf/status/2133755307331629404)): Warns about scope creep after good research surfaces 10 patterns; recommends forcing the output down to one core interaction and one fallback before writing code so the agent does not build a committee-designed UI.
- @sargampr ([link](https://x.com/sargampr/status/2133580928425353640)) and @RDeepl ([link](https://x.com/RDeepl/status/2133873787871613259)): Raise the caveat that researching existing patterns can push you toward copying everyone else unless you also ask where the common pattern fails users or when to intentionally break it.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files. The full video was not downloaded.

![Thumbnail of the /ui-research demo video](https://pbs.twimg.com/amplify_video_thumb/2133541418186440704/img/Ij1rLqjZTJbV8goN.jpg)  
Thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2133541418186440704/img/Ij1rLqjZTJbV8goN.jpg  
Video: https://x.com/emilkowalski/status/2133541558259515411/video/1 (not downloaded)

[![emilkowalski/skills repository preview](https://opengraph.githubassets.com/8ff6df2ca8a4e9ed48abf52db5a8d144713d86c855d22e4bfab4630640ec8200/emilkowalski/skills)](https://github.com/emilkowalski/skills)  
Preview image URL: https://opengraph.githubassets.com/8ff6df2ca8a4e9ed48abf52db5a8d144713d86c855d22e4bfab4630640ec8200/emilkowalski/skills

[![/ui-research skill page preview](https://aiforui.dev/og/skills/ui-research.png)](https://aiforui.dev/skills/ui-research)  
Preview image URL: https://aiforui.dev/og/skills/ui-research.png

## Extracted Tip / Why Useful

- Separate UI research from implementation: before letting a coding agent generate UI for a solved interaction (command menus, inline editing, highlighting, undo), run a dedicated research step that inspects 4 to 6 real references (including one outside your category and one open-source implementation).
- Force evidence and structure into the research pass: evaluate every reference across states, keyboard, touch, motion, and copy, and require explicit provenance (read in source, documented, screenshot) so the agent cannot hallucinate competitor behavior from memory.
- End the research step with a single opinionated recommendation and a focused handoff prompt for the coding agent, explicitly naming what to skip so scope does not balloon.
- Borrow the reply improvements when running UI research: state your usage-frequency constraints up front, inspect failure states (empty, offline, permission errors), and include which patterns you rejected and why in the handoff prompt.

**Caveats:**
- Researching common patterns can bias designs toward imitation; explicitly ask where the standard pattern breaks down for your users before adopting it.
- Rich research can trigger scope creep or analysis paralysis if you do not constrain the final spec to a minimal core interaction plus fallback.

## Topics

- Coding Agents and Agent Skills
- UI and Frontend Engineering
- Context Engineering and Handoff Prompts
- Developer Tooling and Workflows
- Product and Interaction Design
