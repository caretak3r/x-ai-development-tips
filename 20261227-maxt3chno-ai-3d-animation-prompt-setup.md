# Seven Setup Tips for AI-Generated 3D Character Animation

**Source:** [https://x.com/maxt3chno/status/2137178032917930148](https://x.com/maxt3chno/status/2137178032917930148)  
**Author:** @maxt3chno  
**Date:** 2026-12-27 (America/New_York)  
**Found in:** likes

## Original Text

> Don't repeat these mistakes with AI 3D animations
>
> left = bad prompt
> right = proper setup
>
> doesn't matter if it's Astra 6.3, Opus 5.6, Neon, or Fable... weak setup = broken hands + wasted quota
>
> 7 tips that fixed it:
>
> 1 - have the AI research locomotion biomechanics before generating keyframes
> 2 - define gait parameters for each movement, including cadence, stride length, and torso lean
> 3 - set anatomical limits for joint rotation, wrist deviation, and elbow flexion
> 4 - use IK for foot planting and hip-driven FK for leg recovery
> 5 - implement pelvis-torso counter-rotation and head stabilization
> 6 - add timing offsets between shoulders, elbows, and wrists for natural follow-through
> 7 - require automated checks for foot sliding, joint snapping, and animation loop continuity

## Thread Context

- Single post with a side-by-side comparison video. About 50 replies were read (more exist). Many replies say the "proper setup" result still looks off.

## Useful Replies

- **@amadeusbuilds** ([link](https://x.com/amadeusbuilds/status/2137489044347162679)): Add an eighth step: make the agent look at its own frames before it says it is done. They have Claude render stills and answer "do the feet touch the floor? do the hands touch what they hold?"
- **@HornyZerg** ([link](https://x.com/HornyZerg/status/2137408948525203541)) and others: The improved version still looks wrong to them, so do not expect production-quality animation from prompting alone.

## Media

The video was not downloaded. Its thumbnail is embedded from the original URL because the GitHub tool available to this job only pushes text files.

![Video thumbnail: bad prompt vs proper setup](https://pbs.twimg.com/amplify_video_thumb/2137177737185873920/img/dFTg9aaCjtOxnYS0.jpg)  
Original URL: https://pbs.twimg.com/amplify_video_thumb/2137177737185873920/img/dFTg9aaCjtOxnYS0.jpg  
Video: https://x.com/maxt3chno/status/2137178032917930148/video/1

## Extracted Tip / Why Useful

- For procedural or agent-written animation code, give the model domain research and hard constraints first: biomechanics, gait parameters per movement, joint limits, IK for planted feet with FK for swing, pelvis and torso counter-rotation, and staggered timing across the arm chain.
- Make quality checkable: automated tests for foot sliding, joint snapping, and loop continuity, plus a visual self-check where the agent renders stills and answers concrete contact questions.

**Caveats:**
- Repliers judged the improved result as still weak. These tips reduce obvious errors but do not replace animation skill.

## Topics

- Prompt Engineering
- Game Development and 3D Animation
- Agent Self-Verification
