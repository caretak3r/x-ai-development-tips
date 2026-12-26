# Multi-Pass Code-as-Animation Prompt with Shared Timeline and Numeric Audio Verification

**Source:** [https://x.com/pradeepXkapoor/status/2136258125313548640](https://x.com/pradeepXkapoor/status/2136258125313548640)  
**Prompt Reply:** [https://x.com/pradeepXkapoor/status/2136258126500499821](https://x.com/pradeepXkapoor/status/2136258126500499821)  
**Author:** @pradeepXkapoor  
**Date:** 2026-12-24 (America/New_York)  
**Found in:** likes

## Original Text

Root post:

> Opus 5.6 has incredible taste!
>
> Prompt added

Key execution sections from the prompt reply ([2136258126500499821](https://x.com/pradeepXkapoor/status/2136258126500499821)):

> Prompt:
> You are the director, animator and sound designer of one short film. Make it entirely in code, with surreal visuals and vivid colours, absolutely detailed and event rich. S tier only.
>
> FILM: "THE ORCHARD OF MOONS" (about 26 s, 1080p, 60 fps, with sound)
> ...
> Quality bar
> 1. Any paused frame is a poster: clear focal point, three depth layers, big shapes that read at thumbnail size, a limited palette with one accent. No empty areas or bare planes.
> 2. Detail at three scales wherever the lens is sharp: silhouette, form, and small touches such as stitching, moss, ropes and chipped paint.
> 3. Something new begins every two or three seconds, each thing caused by the one before, growing to one jaw-dropping turn at about two thirds.
> 4. Surreal but physical: the impossible obeys weight, contact, splash and shadow.
> 5. Motion flows: actions overlap and carry their speed through. The camera never stops dead or jerks. Feet do not slide.
> 6. Real acting: the traveller notices, hesitates, reaches, stumbles and looks up. The face is mostly hidden, so the body does the work.
> 7. Sound made for the picture: ambience, a sound for every visible event, and a small tender score that lifts at the turn.
>
> How to work
> 1. Write a brief plan: timeline with exact times, camera path, palette hexes, at least 8 hidden details. Keep the event times in one place, used by both picture and sound. Prove the moonlight look first (moving point lights, glowing moon with painted craters, coloured shade) in a still.
> 2. Block everything roughly and check the whole timeline as a contact sheet and a preview before detailing. Fix story, scale and camera now.
> 3. Detail, light and animate in passes. After each pass look at full-size frames as well as sheets, and at closely spaced frames (0.1 s apart) of every important action. Judge harshly against the bar: name the three weakest things in the film and fix them. Do at least five such rounds. Do not settle for the first version that works.
> 4. Create the score and sound effects; check peaks, clicks and sync numerically.
> 5. Render the final film with sound, then check the final file itself, including sections at full size. If anything falls below the bar, fix it and render again.
>
> Report back: the length, the event timeline, the hidden details, and honestly what is still weakest.

## Thread Context

- @pradeepXkapoor shared a 26-second 1080p/60fps animated short film generated entirely in code by Opus 5.6, along with the full director-style prompt in the immediate reply.
- In a reply ([2136509110367769024](https://x.com/pradeepXkapoor/status/2136509110367769024)), the author noted it did not take many tries to reach the final output.

## Useful Replies

- **@FlybyartistAI** ([link](https://x.com/FlybyartistAI/status/2136472662805479854)): Suggested a hybrid workflow for 3D character work: generate base meshes with Tripo3D and clean them up in Claude, noting Claude still struggles with realistic faces.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

### Video Thumbnail

![Video thumbnail for The Orchard of Moons from @pradeepXkapoor](https://pbs.twimg.com/amplify_video_thumb/2136219225744396288/img/jUDpjpSeSTRx5DJn.jpg)  
Original URL: https://pbs.twimg.com/amplify_video_thumb/2136219225744396288/img/jUDpjpSeSTRx5DJn.jpg

## Extracted Tip / Why Useful

- For complex generative media or procedural code artifacts, pair a concrete domain rubric with a staged "How to work" protocol:
  1. **Single source of truth for timing:** Keep event timestamps in one shared structure consumed by both video and audio generators so sync does not drift.
  2. **Look-dev still before animation:** Prove lighting, palette, and shader look in a single still frame before rendering sequences.
  3. **Contact-sheet blocking:** Render a rough full-timeline contact sheet first to fix composition, scale, and camera motion cheaply.
  4. **Forced critique rounds with micro-sampling:** Require at least 5 critique passes inspecting full-size frames plus closely spaced frames (0.1 s apart) on key actions, naming the top 3 weakest elements each pass.
  5. **Numeric verification for audio and final artifact checks:** Verify audio peaks, clicks, and timestamp sync programmatically, then inspect the final muxed output file directly.

**Caveats:**
- Multi-pass visual/audio rendering prompts take substantial wall-clock time and tokens; test the contact-sheet and look-dev steps at low resolution before committing to 1080p/60fps renders.
- Character faces and intricate organic meshes remain weak spots in pure code-generated 3D (hiding faces or combining external mesh generators with code cleanup helps).

## Topics

- Prompt Engineering and Context Engineering
- Coding Agents and Workflows
- Generative Media and Procedural Animation
- Iterative Self-Critique Loops
