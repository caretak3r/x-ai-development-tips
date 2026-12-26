# Self-Critique and Visual Verification Prompt Suffix for Long-Running Agent Builds

**Source:** [https://x.com/Voxyz_ai/status/2136507271966564771](https://x.com/Voxyz_ai/status/2136507271966564771)  
**Author:** @Voxyz_ai  
**Date:** 2026-12-25 (America/New_York)  
**Found in:** likes

## Original Text

> Next time you ask Claude for a game, paste this under your request. An Anthropic researcher adds it to a lot of their own 3D prompts, and it's how you get from the game on top to the one on the bottom:
>
> "I want this to be at the level of quality where someone who does this for a living would be impressed. You have as many hours as you need and I'd like you to take your time. I won't be around to answer questions so make the creative calls yourself.
>
> Start by studying references of the real thing and get a rough version working end to end. Then spend most of your time looking at what you made and improving it. Render it, zoom in, and compare it to your references. Check back-to-back frames for flicker and strange motion. If it's interactive, play with it like I would. Fix whatever looks worst and then look again.
>
> I'll notice small details like if one tree or the water in the background looks fake. If something still looks off after a few tweaks, it's fine to throw it out and rebuild it.
>
> When you think you're done, treat that as your first draft. Have a fresh subagent critique the frames like a picky expert would and then take another full pass.
>
> Use quick previews while you work and leave enough time for a really sharp final render. Look over that final version too and tell me what's still weak or what you couldn't check."
>
> Both started from the same line: "Build me a small browser game with Three.js: I drive a little car through a snowy mountain village at night." Claude wrote the top one in one go, in under six minutes. The bottom one took an hour with this added, and Claude spent it checking its own screenshots and fixing whatever looked worst.
>
> Start it before dinner, check on it after.

## Thread Context

- @Voxyz_ai compared two runs of the same Three.js browser game prompt: a 6-minute one-shot build versus a 1-hour run with the self-critique suffix appended, where Claude rendered screenshots, inspected them, and iterated on weak details.
- In follow-up replies, @Voxyz_ai shared two concrete measurements:
  - **Cost and token usage** ([2136510682761687325](https://x.com/Voxyz_ai/status/2136510682761687325)): Roughly 350K output tokens (~$25 at API pricing with prompt caching, or about 1% of weekly quota on a $200 subscription plan).
  - **Controlled time check** ([2136535508264329217](https://x.com/Voxyz_ai/status/2136535508264329217)): When given nearly 3 hours with only the plain one-line prompt, Claude stopped on its own at 24 minutes. The self-critique instructions were what kept the agent iterating; gameplay stayed roughly the same while most of the extra time went into visual polish.

## Useful Replies

- **@Miles4870999946** ([link](https://x.com/Miles4870999946/status/2136572758817718373)): Highlighted "play with it like I would" as the highest-leverage line and recommended handing the completed build to a fresh agent that did not write it so it catches usability and logic bugs the builder misses.
- **@Lion_GameDev** ([link](https://x.com/Lion_GameDev/status/2136608019068891242)): Pointed out that the simpler first version had more indie charm and looked more fun to play, warning that visual realism alone does not guarantee good game feel or design.
- **@claudeyslav** ([link](https://x.com/claudeyslav/status/2136595053095096491)): Flagged the quota/token burn risk of open-ended multi-hour autonomous loops.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

### Before vs After Comparison

![Before and after Three.js game comparison from @Voxyz_ai](https://pbs.twimg.com/media/HaYw3MRWkAA653j.jpg)  
Original URL: https://pbs.twimg.com/media/HaYw3MRWkAA653j.jpg

## Extracted Tip / Why Useful

- Append a structured verification-and-critique block to long-running UI, frontend, 3D, or interactive coding prompts so the agent does not stop at the first working draft. The key mechanics that drive quality gains are:
  1. Build a rough end-to-end version first, then spend most of the budget inspecting rendered output (screenshots, zoomed-in crops, consecutive frames, and live interaction).
  2. Explicitly give permission to throw away and rebuild components that still look wrong after a few tweaks.
  3. Treat "done" as Draft 1 and spawn a fresh subagent with clean context to critique the output before a final pass.
  4. Require an honest final self-report listing what is still weak or unchecked.

**Caveats:**
- Expect meaningful token spend (~350K output tokens / ~$25 API cost with caching in the author's 1-hour run); set a budget or iteration cap when running unattended.
- Visual self-critique primarily improves aesthetics and rendering bugs; it does not automatically improve core mechanics, product taste, or user delight unless you also define concrete functional/playability criteria.

## Topics

- Prompt Engineering and Context Engineering
- Coding Agents and Workflows
- Visual Self-Verification and Subagent Critique
- Frontend and 3D Generation
