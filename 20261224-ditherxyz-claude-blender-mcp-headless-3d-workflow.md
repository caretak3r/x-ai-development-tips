# Claude + Blender 3D Workflow: Headless bpy vs MCP, parts.json Gap Checks, and Art-Director Prompts

**Source:** [https://x.com/ditherxyz/status/2136229468687503637](https://x.com/ditherxyz/status/2136229468687503637)  
**Prompt Reply:** [https://x.com/ditherxyz/status/2136236461133316533](https://x.com/ditherxyz/status/2136236461133316533)  
**Quoted Guide Post:** [https://x.com/ditherxyz/status/2135843391292510690](https://x.com/ditherxyz/status/2135843391292510690)  
**X Article:** [https://x.com/i/article/2135837158757761025](https://x.com/i/article/2135837158757761025)  
**Author:** @ditherxyz  
**Date:** 2026-12-24 (America/New_York)  
**Found in:** likes  
**Related Repo (from replies):** [rtmandreyev/construct](https://github.com/rtmandreyev/construct)

## Original Text

Post ([2136229468687503637](https://x.com/ditherxyz/status/2136229468687503637)):

> you type "make it look realistic" and then cry that opus 5.6 is trash at 3d
>
> i typed the same lazy shit. got a cardboard village and a second samurai stuck in a t-pose
>
> then i wrote the prompt like an art director: scanned materials, wet stone, fog, 35mm camera, and made it tear apart its own test frames
>
> bottom: first prompt
> top: final prompt
>
> same model, same walk, same camera
>
> now i'd play that shit
>
> full workflow is below

Prompt reply ([2136236461133316533](https://x.com/ditherxyz/status/2136236461133316533)):

> PROMPT
>
> Connect Blender via MCP and transform this scene into an ultra-realistic AAA third-person samurai game inspired by Ghost of Tsushima. Prioritize visual fidelity. Replace primitive geometry with detailed assets, use 4K-8K scanned PBR materials from Poly Haven, micro-displacement, ambient occlusion, edge wear, surface imperfections, layered dirt, moss and physically accurate wet reflections. Build a deserted feudal Japanese village with weathered timber, dense vegetation, stone pathways, torii gates and warm paper lanterns. Add volumetric fog, dynamic rain, puddle ripples, wind-reactive foliage and falling maple leaves. Use a highly detailed rigged samurai, realistic cloth simulation, natural locomotion and foot IK. Implement a smooth 35mm over-the-shoulder gameplay camera with subtle inertia. Cycles, 256 samples, adaptive sampling, OIDN, AgX, cinematic color grading, indirect lighting, contact shadows, subtle motion blur, 1440p, 60 FPS. Render test frames, critique every unrealistic detail and iteratively refine the scene. Eliminate flat lighting, repetitive textures, plastic materials and procedural-looking geometry.

## Thread Context

- @ditherxyz paired the samurai scene before/after demo with a full Claude + Blender guide published as an X Article ([2135843391292510690](https://x.com/ditherxyz/status/2135843391292510690)). Key technical takeaways from the guide:
  - **Live MCP vs headless `bpy`:** Live MCP (Claude Desktop or Claude Code via `blender_mcp` on port 9876) is convenient for interactive learning and small edits, but requests time out after 300 s and changes stay unsaved until you save in Blender. Running Blender headlessly as a Python package (`bpy` with Python 3.13) keeps the entire 3D model in versioned text files so you can rebuild from zero, tweak one parameter, and avoid GUI timeouts.
  - **Model routing (`opusplan`):** Give Opus 5.6 (91.4% BenchCAD with tools, $4/$20 per M tokens) the error-propagating steps: reading references, writing `parts.json`, building geometry, and judging renders. Give Sonnet 5.6 (82.0% BenchCAD, $2/$10) execution of approved plans, variants, renames, exports, and batch renders. Escalate to Opus if Sonnet misses the same part twice.
  - **`CLAUDE.md` project rules:** Lock coordinates/units (centimeters, Z up, ground Z = 0), keep every dimension in `parts.json` (never hardcoded in Python), enforce 3 stages (`grey`, `bevel`, `final`), and require Claude to report three things after every render: gap count, triangle count, and the **worst problem it can see** (asking "does it look good?" gets sycophantic yeses).
  - **Programmatic gap checker (`parts.json`):** Every part in `parts.json` carries an `"on"` field naming the part it touches. A bounding-box contact script compares each part against its `"on"` target (e.g., `GAP handle -> post_l 20.0 mm`) because renders hide 1 mm floating gaps.
  - **Scaling to full scenes:** Split code by responsibility (`textures`, `scene`, `render`, `final`), build objects in isolated files before placing them, check camera motion on tiny 384 px frames first (~1.6 s/frame), save every frame individually to resume after crashes, repair localized flaws with cropped region renders, and pull free assets/textures from Poly Haven instead of modeling everything from scratch.
  - **Troubleshooting and safety:** Only run one Blender MCP add-on at a time (both official and community add-ons bind port 9876). Blender MCP executes arbitrary Python inside Blender with no sandbox, so always work on copies of `.blend` files, keep private folders separate, and never run untrusted `.blend` files or scripts through it.

## Useful Replies

- **@0xHeliosMind** ([link](https://x.com/0xHeliosMind/status/2136550260105470122)): Confirmed the frame self-critique loop works in real projects: when building a statue under a wet veil, cloth clipped through the head twice, and Opus spotted the defect in its own test frames and redid it without human prompting.
- **@theholy_hermit** ([link](https://x.com/theholy_hermit/status/2136584190569128136)): Recommended [rtmandreyev/construct](https://github.com/rtmandreyev/construct) as an alternative tooling option for this workflow.
- **@itsberliner** ([link](https://x.com/itsberliner/status/2136528553575637384)): Expressed skepticism that the "before" clip was genuinely a fair baseline rather than an intentionally degraded prompt.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

### Samurai Scene Video Thumbnail

![Samurai scene comparison video thumbnail from @ditherxyz](https://pbs.twimg.com/amplify_video_thumb/2136229354321444864/img/YsLqT3Wavadv7ZVS.jpg)  
Original URL: https://pbs.twimg.com/amplify_video_thumb/2136229354321444864/img/YsLqT3Wavadv7ZVS.jpg

### Guide Article Cover Image

![Claude + Blender guide cover image from @ditherxyz](https://pbs.twimg.com/media/HaQEq06WIAA-Fwi.jpg)  
Original URL: https://pbs.twimg.com/media/HaQEq06WIAA-Fwi.jpg

### Linked Repository Preview

[![rtmandreyev/construct repository preview](https://opengraph.githubassets.com/1/rtmandreyev/construct)](https://github.com/rtmandreyev/construct)  
Preview image URL: https://opengraph.githubassets.com/1/rtmandreyev/construct

## Extracted Tip / Why Useful

- Replace vague quality words ("make it look realistic") with concrete domain parameters (scanned PBR materials, lighting model, lens focal length, render engine/color management, and explicit anti-patterns to eliminate) plus an iterative "render, critique, refine" loop.
- For serious agent-driven 3D or CAD work, prefer headless code-first builds (`bpy` + declarative `parts.json` + automated geometric invariant checks like bounding-box gap detection) over live GUI MCP sessions, and put invariant checks plus "name the worst problem" in `CLAUDE.md` so the agent catches floating geometry and proportion errors before applying materials.

**Caveats:**
- Bounding-box gap checks are conservative approximations for curved or tilted parts; zero reported gap only means "probably touching" and still needs a close-up visual check.
- Blender MCP allows arbitrary Python execution on your machine with no built-in data guardrails; isolate project directories and back up `.blend` files.
- The author noted in the guide's honest notes that the Opus/Sonnet split was based on Anthropic's published scores/pricing rather than running the full scene on Sonnet, and that the prompts were cleaned up after the build. The `rtmandreyev/construct` repo code was not inspected during this run.

## Topics

- AI Agents and MCP Tooling
- Prompt Engineering and Context Engineering
- Coding Agents and Workflows
- 3D Generation and Blender Automation
- AI Security and Local Tool Safety
