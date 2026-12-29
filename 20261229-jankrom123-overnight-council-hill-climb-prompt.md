# Overnight Autonomous Prompt With a Review Council and Hill Climbing Loop

**Source:** [https://x.com/jankrom123/status/2137807115720765486](https://x.com/jankrom123/status/2137807115720765486)  
**Author:** @jankrom123  
**Date:** 2026-12-29 (America/New_York)  
**Found in:** likes

## Original Text (excerpt)

> copy and paste this prompt into codex to make your games look, feel, and sound WAYYY better. will burn through your tokens...
>
> "I'm going to sleep. You have the night... Your objective is to take this game to an absolutely ridiculous level of hyperrealism, photorealism, immersion, visual fidelity, and gameplay quality...
>
> First, thoroughly understand the entire codebase, the game, its artistic direction, and its intended experience. Then study real-world reference photography, footage, physics, and the highest-quality examples of this genre. Identify every single thing that subconsciously tells the human brain that it's looking at a video game. Systematically eliminate those things...
>
> MANDATORY COUNCIL OF THREE: Spawn three independent subagents to act as an extremely critical review council. 1. A world-class AAA graphics engineer, cinematographer and photorealism specialist. 2. A world-class physics, animation, gameplay and immersion specialist. 3. A brutally critical creative director, technical director and performance optimization specialist. All three must independently evaluate the actual running game across EVERY category. They must inspect real screenshots, gameplay recordings, runtime behavior and performance measurements... score each category individually from 1-10... No grading on a curve... Every criticism must be specific, actionable and supported by evidence.
>
> MANDATORY ITERATIVE HILL CLIMBING: 1. Run the game and capture the current baseline. 2. Have all three council members independently critique it. 3. Identify the biggest remaining gaps... 4. Generate multiple competing solutions... 5. Implement and test the most promising solutions. 6. Capture new screenshots and gameplay from identical conditions. 7. Compare the results side by side against the previous best version and real-world references. 8. Retain improvements, revert regressions and optimize performance. 9. Have the council independently reassess the new version. 10. Repeat.
>
> If you reach a local maximum, deliberately explore radically different approaches... Maintain a best-known working version throughout the process. Do not simply read the code and assume something looks good. RUN IT. LOOK AT IT. PLAY IT. LISTEN TO IT. MEASURE IT... Do not hide shortcomings behind excessive bloom, fog, darkness, motion blur, depth of field, film grain or cinematic post-processing... Never fabricate approval or claim a result you haven't verified...
>
> When I wake up, I want a fully playable, stable, optimized build, before-and-after comparisons..."

The full prompt (with the per-category list) is in the source post.

## Thread Context

- Single post with no technical follow-up from the author. About 36 posts in the conversation were read (more exist). Most replies are people saying they will try it or showing results as images.

## Useful Replies

- **@DavidBSmit** ([link](https://x.com/DavidBSmit/status/2137831122927259777)): Reports that recently the model made their game worse with prompts like this compared with a week earlier. Results vary by model and version.

## Media

No images or videos in the post. Reply screenshots of results were not captured because they carry no technique detail.

## Extracted Tip / Why Useful

- Reusable structure for long unattended agent runs, beyond games:
  1. Understand the codebase and goals, then gather real references.
  2. Spawn independent critic subagents with distinct roles that must judge the running artifact, score per category with evidence, and avoid score inflation.
  3. Loop: baseline capture, critique, competing fixes, implement, recapture under identical conditions, side-by-side compare, keep wins and revert regressions.
  4. Keep a best-known working version at all times, escape local maxima with a different approach, and never claim unverified results.
  5. Ask for before-and-after evidence in the final handoff.
- Ban cheap ways of hiding problems (for games: heavy bloom, fog, darkness, motion blur).

**Caveats:**
- The author warns it burns a lot of tokens. Without a stable baseline and revert discipline, long autonomous runs can make things worse.

## Topics

- Prompt Engineering
- Long-Running Autonomous Agents
- Multi-Agent Review and Hill Climbing
- Game Development and Graphics
