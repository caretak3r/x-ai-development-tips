# AI-Assisted 3D Game Character Pipeline: Concept Art to Video Reference to Rigged Low-Poly Model

**Source:** [https://x.com/luccacerf/status/2137929927890792648](https://x.com/luccacerf/status/2137929927890792648)  
**Author:** @luccacerf  
**Date:** 2026-12-29 (America/New_York)  
**Found in:** likes

## Original Text

> 7 Hack steps to build a Undead Dog game character
> I'm giving all my secrets here, Let's share knowledge!

The steps themselves are only in the attached 67 second video. The video was reviewed for this note and its on-screen text is summarized below.

## What the Video Shows

The video presents seven sections, each with a title card:

1. **Art** (Nano Banana 3): one character design, "redrawn from four sides" (front, right, back, left). Visible prompt excerpt: "A hungry overexcited undead grave hound. Enormous skull head... glowing teal eyes, one floppy leathery ear and the other one missing..."
2. **Video** (Muse Video 2): "He acts for ten seconds. That is my motion reference."
3. **3D** (Tripo H3.5): mesh reduced from "399,040 triangles, straight from the generator" to "9,998 triangles, ready for a phone".
4. **Texture**: "Baked in Blender, painted in code" (roughness and color maps shown).
5. **Rig**: "39 bones, my own leg solver". "Bone stays stiff. Only cloth, mane and spine bend."
6. **Animation**: "Reference on the left. On the right, every pose is keyed in code." Animation principles called out: anticipation ("Chest down. tail up. then he goes."), arcs ("His nose draws one clean curve."), follow through ("Ear, tag and tail land after him."). "Ten clips, checked against the 12 principles of animation": idle, walk, bite, double bite, leap, hit, spawn, death, victory, scratch.
7. **In game**: "Now he fights in Realm Rivals". Final tool list: "Nano Banana 3, Muse Video 2, Tripo H3.5, Blender, Python, three.js, Claude Code".

## Thread Context

- The author's earlier post in the same conversation is only the video; no written step list was posted.
- In replies the author tagged @tripoai, said the game is a work in progress, and in a related post ([link](https://x.com/luccacerf/status/2137882515151138831)) said he will share the full animation workflow and a "skill" for creating characters and animations later. That skill was not published at the time of this note.
- Several repliers asked for the exact Nano Banana 3 art style prompt and the cost; the author did not answer those in the replies read.

## Useful Replies

- **@antonionduarte** ([link](https://x.com/antonionduarte/status/2137934317149942086)): Suggests making motion extraction more deterministic. Generate the reference video, then ask the video model for a second version with colors stripped, a black and white background, and a red skeleton overlaid on the model. With good contrast, a tool could then extract the movement from frames and rebuild it in code. The replier says they have not tried this yet. The author replied he will try it.
- **@luccacerf** ([link](https://x.com/luccacerf/status/2138260913786618211)), in the related workflow thread: Apply Disney's 12 principles of animation, and swap complex face animation for a simpler fixed face, because animating eyes and mouth is "a loop sem fim com pouco retorno" (an endless loop with little return).

## Media

The thumbnail is embedded from its original URL because the GitHub tool available to this job only pushes text files.

![Video thumbnail from @luccacerf](https://pbs.twimg.com/amplify_video_thumb/2137929601779138560/img/r1ewWNqlWvcAYxKU.jpg)  
Original URL: https://pbs.twimg.com/amplify_video_thumb/2137929601779138560/img/r1ewWNqlWvcAYxKU.jpg  
Video (67s, not saved): https://video.twimg.com/amplify_video/2137929601779138560/vid/avc1/1920x1080/rdEq3fvSwAjqeRQh.mp4

## Extracted Tip / Why Useful

- A workable AI-assisted asset pipeline for indie games: generate a four-view turnaround of one design with an image model, generate a short video of that design acting as a motion reference, turn the design into a 3D mesh with a 3D generator, then decimate it hard (about 400k to about 10k triangles) for mobile.
- Do the parts that need control in Blender and in code: bake textures in Blender, write your own rig and leg solver, and key every animation pose in code against the reference video, with an agent like Claude Code doing the coding.
- Keep the rig small (39 bones here) and decide what bends and what stays rigid.
- Check each animation clip against the 12 principles of animation (anticipation, arcs, follow through) instead of judging by eye only.
- Possible next step from the replies: render a high-contrast skeleton version of the reference video so motion can be extracted by a script instead of keyed by hand.

**Caveats:**
- Tool names and numbers are as shown in the video; costs and the exact prompts were not shared.
- The promised workflow write-up and skill were not available yet, so prompt details are missing.

## Topics

- Generative AI for Game Assets
- Image, Video, and 3D Generation Pipelines
- Coding Agents (Claude Code) for Animation and Rigging
- Game Development
