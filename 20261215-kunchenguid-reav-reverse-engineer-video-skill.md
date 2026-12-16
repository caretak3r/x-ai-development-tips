# REAV: An Agent Skill That Reverse Engineers Any Video Into a Recipe

**Source:** [https://x.com/kunchenguid/status/2132881795163336759](https://x.com/kunchenguid/status/2132881795163336759)  
**Liked post:** [https://x.com/kunchenguid/status/2132881802096472309](https://x.com/kunchenguid/status/2132881802096472309)  
**Author:** @kunchenguid  
**Date:** 2026-12-15 (America/New_York)  
**Found in:** likes  
**Repository:** [kunchenguid/reav](https://github.com/kunchenguid/reav)

## Original Text

> holy shit - i actually made it work!
>
> REAV skill: Reverse Engineer Any Video
>
> below is from a one-shot prompt: "/reav look at the apple iphone 18 pro launch video on youtube and make a similar one to announce yourself"

The liked post in the same thread:

> the skill is open sourced here: https://github.com/kunchenguid/reav
>
> i made it because i suck at making production quality videos. when i see a good video, i can't even name what's good about it, not to say making one
>
> but REA inspired me to make this

The repository describes itself as an "Agent skill that reverse engineers any video - its hook, pacing, edit, camera, look, text and sound - with timecoded evidence, and writes a recipe to make one like it." The repository code was not read.

## Thread Context

The author's thread has five posts:

1. The one-shot result above, with a 40 second demo video.
2. What the skill did: it broke down the Apple video ([Introducing the new iPhone 18 Pro](https://www.youtube.com/watch?v=Q3zwkxqh1t0)), extracted its core artistic choices, showed an interactive artifact to explain them, and then wrote a recipe for making similar videos.
3. How the video was built: the agent used Blender to create 3D scenes and image and voice models to create assets, then put them together. A summary of how it was made is in the repo at [docs/launch-film](https://github.com/kunchenguid/reav/tree/main/docs/launch-film).
4. How the skill was built: live during a 2 hour coding session in his [latest video](https://x.com/kunchenguid/status/2131960149325783486). He first tried GPT 6.3 Astra and "watched it struggle," then switched to Fable and iterated to success. After the video he evaluated the skill against multiple video samples and spent about a day tweaking the process. He suggests pointing the skill at a good example video you want to draw inspiration from.
5. The open source link (the liked post).

Author replies add: making the demo took "about 30 minutes" (reply to @nicdunz), and he gave up on GPT after its first iteration because Fable "just knows what i mean" while Astra "requires so much steering" (replies to @chipbk11 and @_halshin). He said he was not aware of similar projects when told about them. The conversation had 77 posts when read.

## Useful Replies

- @pongsarut ([link](https://x.com/pongsarut/status/2132891257517342788)): a popular existing skill does something similar: [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) ("Reverse-engineer any video, shot by shot: filmed, AI-generated or coded, and how to remake"). The author said he would check whether REAV overlaps or has unique parts.
- @kongkongun ([link](https://x.com/kongkongun/status/2133044643872858252)): trust the breakdown step more than the Blender output. If the skill misreads the hook or pacing, every 3D scene inherits the error, while a wrong asset is cheap to swap once the timing is right.
- @PreethamRe68238 ([link](https://x.com/PreethamRe68238/status/2133012553089646923)): check consistency by running the same prompt about five times before trusting it. No answer was given in the thread.
- @has_sdd ([link](https://x.com/has_sdd/status/2132941344456741197)): rendering these videos in reasonable time needs a lot of RAM.
- @_halshin ([link](https://x.com/_halshin/status/2132898958062284973)): reports good first drafts using Fable 5.2 with hyperframes for video work.
- @sergeev_srg ([link](https://x.com/sergeev_srg/status/2132918607260864829)) and @ruthranbaskar ([link](https://x.com/ruthranbaskar/status/2133145203230019882)) asked how it picks a rendering tool and whether it pulls frames and timing or only a script and shot list. Neither question was answered in the thread.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files. The full videos were not downloaded.

![Thumbnail of the one-shot REAV announcement video](https://pbs.twimg.com/amplify_video_thumb/2132881756508590081/img/0rjI-yHXrjttLWAA.jpg)  
Thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2132881756508590081/img/0rjI-yHXrjttLWAA.jpg  
Video URL: https://video.twimg.com/amplify_video/2132881756508590081/vid/avc1/1280x720/HgIMz2vgtm9HMtes.mp4

![The interactive breakdown of the Apple launch video](https://pbs.twimg.com/media/HZmDMkebYAABhFX.jpg)  
Original URL: https://pbs.twimg.com/media/HZmDMkebYAABhFX.jpg

![Summary of how the launch film was made](https://pbs.twimg.com/media/HZmEFksaEAAfpkv.jpg)  
Original URL: https://pbs.twimg.com/media/HZmEFksaEAAfpkv.jpg

[![kunchenguid/reav repository preview](https://opengraph.githubassets.com/1/kunchenguid/reav)](https://github.com/kunchenguid/reav)  
Preview image URL: https://opengraph.githubassets.com/1/kunchenguid/reav

[![JuneYaooo/rea-video repository preview](https://opengraph.githubassets.com/1/JuneYaooo/rea-video)](https://github.com/JuneYaooo/rea-video)  
Preview image URL: https://opengraph.githubassets.com/1/JuneYaooo/rea-video

## Extracted Tip / Why Useful

- **Learn a craft by having the agent reverse engineer a good example.** Instead of describing what you want, point the agent at a strong reference (here a product launch video), have it name the artistic choices with timecoded evidence, then write a reusable recipe and build from that recipe.
- **Ask for an explanation artifact, not just the output.** The skill produced an interactive artifact that taught the author what made the video good before generating anything.
- **Agents can compose real tools for media work:** Blender for 3D scenes plus image and voice models for assets, assembled into a finished video.
- **Build skills by evaluating them on several samples.** The author got a working version in a live session, then spent about a day testing against multiple videos and tuning the process.
- **Model choice matters for visual work.** The author found Fable needed far less steering than GPT 6.3 Astra for this task.

**Caveats:**
- The demo is a single one-shot result. Run-to-run consistency was not shown; test the same prompt several times.
- Errors in the breakdown step (hook, pacing) carry into every generated scene, so review the breakdown before generating.
- A similar existing skill (rea-video) predates this one; compare before adopting.
- Rendering can need a lot of RAM.

## Topics

- Agent Skills
- Multimodal Agents and Video Generation
- Reverse Engineering by Example
- Skill Evaluation
- Model Comparison
