# Taste and Design Decisions Log Prompt to Avoid Agent Slop

**Source:** [https://x.com/trq212/status/2136923689232855137](https://x.com/trq212/status/2136923689232855137)  
**Author:** @trq212  
**Date:** 2026-12-26 (America/New_York)  
**Found in:** likes (the original post, and a quote post by @andrewmichaelio: [https://x.com/andrewmichaelio/status/2136935202543096019](https://x.com/andrewmichaelio/status/2136935202543096019))

## Original Text

> a prompt I've been liking to avoid slop:
>
> while implementing this, keep a running list of the taste and design decisions you run into that weren't in my prompt. Output them for me at the end, along with the other options you considered for each one.

@andrewmichaelio quoted it with "all you need are these two prompts" and a screenshot of a post by @alexalbert__ that reads:

> Pro tip: add this line to your prompt to make the explainer videos Opus 5.6 generates much better
>
> "Assume the viewer has no context and will only watch the video quickly once. Stick to 2-3 ideas and explain them like you're talking to a friend. Save any punchy lines for a few big moments."
>
> really helps Claude with theory of mind of the viewer

## Thread Context

- The post is a single prompt with no author continuation. The thread has a large number of replies; this note reviewed roughly the first 75 of them (the X search returned more pages that were not read).
- @andrewmichaelio's quote post pairs it with the @alexalbert__ line above, which is about explainer videos rather than code. The original @alexalbert__ post was only seen as a screenshot, so its own URL and replies were not read.

## Useful Replies

- **@BenQianCn** ([link](https://x.com/BenQianCn/status/2137181226045956209)): Flag decisions that are expensive to reverse (navigation, data model) before implementing them, and leave small ones (fonts) for the final summary.
- **@lakedeworld1** ([link](https://x.com/lakedeworld1/status/2137141680650465510)): Paste the rejected options into CLAUDE.md afterward so the same choice does not come back next session.
- **@JulianCabezasT** ([link](https://x.com/JulianCabezasT/status/2137133592484442362)): Save the approved decisions into a short project brief and reuse it, so the list gradually becomes your design system.
- **@HelloMjp** ([link](https://x.com/HelloMjp/status/2137180957799297339)): With Opus 5.6, asked the agent to go further and produce an interactive artifact for steering or overriding each decision.
- **@vnareyko** ([link](https://x.com/vnareyko/status/2137177599927624081)): Also has the agent ask questions with options during the work, so taste choices are made by the human rather than only reviewed afterward.
- **@_shyampoudel** ([link](https://x.com/_shyampoudel/status/2137118419585733023)): Kept an append-only decisions.md next to plan.md to log every agent decision on a hackathon project.
- **@daredevilized** ([link](https://x.com/daredevilized/status/2137149163251126447)): Open question on whether to cap a long list to decisions that changed the design or keep every small choice.
- **@punt_ai** ([link](https://x.com/punt_ai/status/2137163202806865978)): Pushback against baking prompts like this into a harness by default; keep the harness light and add this per task.

## Media

Images are embedded from their original URLs. They were not saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

### @andrewmichaelio screenshot of the @alexalbert__ tip

![Screenshot of @alexalbert__ explainer video prompt tip](https://pbs.twimg.com/media/Hafq99oWwAA5M-t.jpg)  
Original URL: https://pbs.twimg.com/media/Hafq99oWwAA5M-t.jpg

## Extracted Tip / Why Useful

- Most agent "slop" comes from defaults the model picks silently. Ask the agent to log every taste or design decision that your prompt did not specify, and to list the alternatives it considered for each. Reviewing that list is faster than reverse engineering the diff.
- Refinements from the replies:
  1. Split the list: surface hard-to-reverse decisions (data model, navigation, architecture) before building, and report cheap ones at the end.
  2. Persist the outcome. Put approved choices in a project brief, and rejected ones in CLAUDE.md or AGENTS.md, so the next session does not repeat them.
  3. For richer control, have the agent ask multiple-choice questions during the work, or render the decision list as an interactive artifact you can override.
- For generated explainer videos, the paired @alexalbert__ line helps the model aim at a viewer with no context: stick to 2 or 3 ideas, talk like to a friend, and save punchy lines for a few moments.

**Caveats:**
- The list can get long on UI work; decide whether to cap it at decisions that changed the result.
- Some repliers argue against adding this to every prompt or to a harness by default. Use it per task.

## Topics

- Prompt Engineering and Context Engineering
- Coding Agents and Workflows
- Design Review of Agent Output
- Decision Logs
