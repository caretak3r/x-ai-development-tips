# Use Game Dev Terms Instead of "Push the Realism" When Prompting for Graphics

**Source:** [https://x.com/mikewty/status/2137124212347212060](https://x.com/mikewty/status/2137124212347212060)  
**Author:** @mikewty  
**Date:** 2026-12-27 (America/New_York)  
**Found in:** likes

## Original Text

> I've lost count of how many times I've asked Codex to "push the realism" 😂, here is what you should actually be doing👇
>
> Use pro game dev terminologies to communicate with AI as much as possible!
>
> Here are 5 terms that made a huge difference to my graphics, along with simplified versions of the prompts I used
>
> #1 Volumetric Lighting
> "Add volumetric lighting so sunlight breaks through gaps in the tree canopy, creating visible rays that gradually fade into the mist."
>
> #2 Physically Based Rendering (PBR)
> "Use PBR materials with realistic roughness, metallic and normal maps. Add subtle surface imperfections so materials react naturally to light."
>
> #3 Planar Reflections
> "Implement real-time planar reflections on the water. Reflect the surrounding architecture and vegetation with subtle distortion from the ripples."
>
> #4 Atmospheric Perspective
> "Gradually reduce contrast and saturation on distant buildings. Add a subtle blue haze to give the city a greater sense of depth and scale."
>
> #5 Cinematic Depth of Field (DOF)
> "Keep the character's eyes in sharp focus while naturally blurring the background, like a real camera with a wide aperture."
>
> I'm still experimenting with how close I can get to AAA-quality graphics in a browser.
>
> This is what future Earth looks like in Sera in Space, my third-person space opera action game.
>
> Built with Codex and Three.js. Running entirely in a browser 🤯

## Thread Context

- Single post with a 20 second gameplay video. All 45 posts in the conversation were read; the author replied to several commenters.
- The game is built with Codex and Three.js and runs in the browser.

## Useful Replies

- **@penpd2** ([link](https://x.com/penpd2/status/2137185168154558482)): The trick generalizes beyond games. "Push the realism" gives the model nothing to optimize, while a named technique comes with known parameters. Same in UI work: "visual hierarchy" beats "make it pop".
- **@penpd2** ([link](https://x.com/penpd2/status/2137191082114867670)): Each term works because it maps to something the model can change (lighting, materials, camera). Suggests testing by keeping the same scene and changing one term at a time.
- **@NullFrame_3D** ([link](https://x.com/NullFrame_3D/status/2137184480498786706)): Asking for "realism" usually just cranks contrast and glare. Would add ACES or AgX tone mapping and roughness breakup to the list.
- **@SangHuynhXuan** ([link](https://x.com/SangHuynhXuan/status/2137174381642354703)): Also ask for the frame cost of each effect, since planar reflections draw the scene a second time.
- **@mikewty** answering @Mikelarx ([link](https://x.com/mikewty/status/2137431743976370235)): While the agent works, open a second chat in the same project and ask how a pro developer would approach the next step, to learn the terminology as you go.
- **@mikewty** answering @JonathanHoltby ([link](https://x.com/mikewty/status/2137218738319712611)): Good image and video references alongside the right prompts matter too, and what works changes with each model version.

## Media

Images are embedded from their original URLs. They were not saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

### Gameplay video (thumbnail)

![Sera in Space gameplay video thumbnail](https://pbs.twimg.com/amplify_video_thumb/2137124140700303360/img/7A3KNPypmv9KazHk.jpg)  
Thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2137124140700303360/img/7A3KNPypmv9KazHk.jpg  
Video URL (20s MP4, not saved): https://video.twimg.com/amplify_video/2137124140700303360/vid/avc1/1920x1080/4GZdZvdg2soUebWi.mp4

## Extracted Tip / Why Useful

- Vague quality words ("more realistic", "push the realism") leave the model guessing. Name the specific technique you want and describe the visible effect in one sentence, for example volumetric lighting, PBR materials, planar reflections, atmospheric perspective or depth of field.
- The same idea applies outside graphics: use the domain's own vocabulary so each instruction maps to a concrete, changeable variable.
- Change one technique at a time on the same scene so you can see which term made the difference.
- If you do not know the vocabulary, ask a side chat how an expert would approach the next step, then use those terms in the main prompt.

**Caveats:**
- Effects have a performance cost in the browser. Ask the agent for the frame cost of each effect (planar reflections render the scene twice).
- Tone mapping (ACES or AgX) is a common missing piece when results look over-contrasted.

## Topics

- Prompt Engineering
- Coding Agents and Workflows
- Game Development and 3D Graphics (Three.js)
- Domain Vocabulary for Prompts
