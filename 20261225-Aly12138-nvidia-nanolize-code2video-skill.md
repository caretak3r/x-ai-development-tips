# NVIDIA Nanolize nano-code2video Skill: Coding Agents Make Films in Code

**Source:** [https://x.com/Aly12138/status/2136671594755854497](https://x.com/Aly12138/status/2136671594755854497)  
**Author:** @Aly12138  
**Date:** 2026-12-25 (America/New_York)  
**Found in:** likes

## Original Text (translated from Chinese, excerpt)

> NVIDIA open sourced a project called Nanolize, with a skill called nano-code2video. Once installed, coding agents like Claude Code and Codex can make films by writing code.
>
> For example, for a sci-fi shot of a spaceship flying toward Earth, the AI builds the 3D scene, designs the ship, places the lights, controls the camera, and renders the animation.
>
> The best part is editing afterward. Ship too fast? Change the speed parameter. Earth not realistic enough? Adjust materials and lighting. Want another angle? Move the camera. The whole video project is source code, can be versioned with Git, and scenes and models can be reused.
>
> NVIDIA ran 23 paired comparisons of the same model with and without the skill. On average: 51.4% less code, 68.7% fewer agent session tokens, 53.2% lower generation cost.
>
> It supports Blender, Three.js, GLSL, C++ and works with Claude Code, Codex, Gemini and Cursor.
>
> NVIDIA also open sourced a full multi-agent film production system. One Apollo 11 short, 3 minutes 52 seconds long, logged 14,271 agent runs, about $14,700 in model calls, and over 500 GPU hours.

Links in the post: https://github.com/NVlabs/nanolize and https://nanolize.github.io/nanolize-code2video-page/ (the comparison page, not read for this note).

## Thread Context

- Single post with no author continuation. The numbers above are as stated in the post and were not checked against the project page.

## Useful Replies (translated where in Chinese)

- **@sll6lu** ([link](https://x.com/sll6lu/status/2136914947250749505)): Run a skill like this in an isolated environment first. With many scripts, fonts and ffmpeg dependencies, rendering on your machine does not mean it reproduces on another; pinning versions matters more than the prompt.
- **@DimmensCK** ([link](https://x.com/DimmensCK/status/2136709020337815604)): For reproducible shots, record the Blender version, render settings, random seeds and external assets along with the code. Open source code does not mean the referenced fonts, textures and music are free to use; check licenses before publishing.
- **@warrendary** ([link](https://x.com/warrendary/status/2136681837682680188)): The savings in the 23 comparisons and the scale of the Apollo short (14,271 agent runs, about $14,700) are very different; a full film is still expensive.
- **@oo4oke** ([link](https://x.com/oo4oke/status/2136675738841485551)): The real win is editability, since timing, camera and trajectories are parameters. Realistic people and complex physics are still better handled by video generation models.

## Linked Repository

- [NVlabs/nanolize](https://github.com/NVlabs/nanolize): GitHub description "Start nano. Stay nano. Nano code2video." (Python, topics include ai-agents, claude-code, code2video, codex, coding-agents). The repository code was not fetched.

![Social preview for NVlabs/nanolize](https://opengraph.githubassets.com/1/NVlabs/nanolize)  
Original URL: https://opengraph.githubassets.com/1/NVlabs/nanolize

## Media

Images are embedded from their original URLs. They were not saved into media/ in this repo because the GitHub tool available to this job only pushes text files. The post has no images of its own.

## Extracted Tip / Why Useful

- Treat generated video as a code artifact: have the coding agent write the scene, lighting and camera as code so every change is a parameter edit that can be diffed and versioned, instead of regenerating a clip from a prompt.
- A purpose-built skill can cut code size and token use a lot for the same model (per the reported comparisons).
- For reproducibility, pin tool versions (Blender, ffmpeg, fonts) and record render settings and seeds; run new skills in a sandbox first.

**Caveats:**
- Full films with the multi-agent system are costly (about $14,700 and 500+ GPU hours for a 3:52 short, per the post).
- Code animation fits product demos, data explainers and stylized scenes better than realistic humans or complex physics.
- Check licenses of fonts, textures and music used by generated projects.

## Topics

- Agent Skills
- Coding Agents
- Code-Generated Video
- Reproducibility
