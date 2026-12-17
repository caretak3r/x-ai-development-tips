# /isometric-technical-drawing: An Agent Skill That Draws Isometric Diagrams as Plain SVG

**Source:** [https://x.com/smintfy/status/2132859655898767645](https://x.com/smintfy/status/2132859655898767645)  
**Author:** @smintfy  
**Date:** 2026-12-15 (America/New_York)  
**Found in:** likes  
**Skill page:** [smintfy.com/skills](https://smintfy.com/skills)  
**Repository:** [Smintfy/skills](https://github.com/Smintfy/skills) (taken from the install command on the skill page; the repository code was not read)

## Original Text

> added a new skill: /isometric-technical-drawing
>
> it draws isometric technical drawings as plain SVG. the drawings can react to data or be animated.

The author's follow-up in the same thread:

> check out the skill here https://smintfy.com/skills

The skill page describes it as: "Draws technical subjects, such as servers, devices and enclosures, as isometric line drawings in SVG. A projection kernel computes every point, the drawing takes its colours from the host project, and its parts can follow data." Install command from the page:

```
npx skills add Smintfy/skills --skill isometric-technical-drawing
```

## Thread Context

The post has a short demo video. The thread had 52 posts when read (all pages fetched), mostly praise. Several people asked how it differs from "anatomy" (@koushik_xd, @Alwurts, @davidleedev). The author answered that he had not known anatomy existed and built the skill from a repetitive task, because he uses a lot of isometric drawings in his internal docs. What "anatomy" is was not stated in the thread.

## Useful Replies

- @muse168178 ([link](https://x.com/muse168178/status/2133471213037256718)): SVG instead of PNG is the point: editable, tiny, animatable and data-reactive, so technical illustrations become code instead of dead images. Docs teams should adopt it.
- @mortimarr_ ([link](https://x.com/mortimarr_/status/2133240151258382539)): suggested adding a marketplace.json so Claude can sync skill changes from GitHub. No answer in the thread.
- @ZaphodZipp4454 ([link](https://x.com/ZaphodZipp4454/status/2133191573211075072)): very similar to "hairline" by @lucasmarkes__. @davidleedev ([link](https://x.com/davidleedev/status/2133418545925312822)) said it resembles anatomy but lacks its motion aspects.
- @aaronescalona ([link](https://x.com/aaronescalona/status/2132995188608106729)): used the skill in his app with Astra and made a small pen plotter.
- @sahilgarg101 ([link](https://x.com/sahilgarg101/status/2133450645806182859)): shared a before and after comparison and said the result was much better with the skill (image below).
- @kevskgs ([link](https://x.com/kevskgs/status/2133308180470108215)): said it worked well and shared a video and a site built with it, [redline.kevinliu.studio](https://redline.kevinliu.studio/) (the site was not read).
- @heypeterjames ([link](https://x.com/heypeterjames/status/2133233697268843007)): ran a side by side model comparison on something similar ([his post](https://x.com/heypeterjames/status/2133027643318497735), not read).
- @carlesonielfa ([link](https://x.com/carlesonielfa/status/2133293438594371877)) asked which model generated the examples. Not answered in the thread.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files. The full videos were not downloaded.

![Thumbnail of the skill demo video](https://pbs.twimg.com/amplify_video_thumb/2132859399450574848/img/FZ_CiCxkhdt25LCB.jpg)  
Thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2132859399450574848/img/FZ_CiCxkhdt25LCB.jpg  
Video: https://x.com/smintfy/status/2132859655898767645/video/1 (not downloaded)

![Before and after comparison from @sahilgarg101](https://pbs.twimg.com/media/HZuKASmbUAAKUGT.jpg)  
Original URL: https://pbs.twimg.com/media/HZuKASmbUAAKUGT.jpg

![Thumbnail of the @kevskgs video made with the skill](https://pbs.twimg.com/amplify_video_thumb/2133308135716868096/img/gyiCAhkM943OFK2v.jpg)  
Thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2133308135716868096/img/gyiCAhkM943OFK2v.jpg  
Video: https://x.com/kevskgs/status/2133308180470108215/video/1 (not downloaded)

[![Smintfy/skills repository preview](https://opengraph.githubassets.com/1/Smintfy/skills)](https://github.com/Smintfy/skills)  
Preview image URL: https://opengraph.githubassets.com/1/Smintfy/skills

## Extracted Tip / Why Useful

- Have agents produce diagrams as SVG code rather than raster images. SVG output can be edited, diffed, animated, kept small, and wired to live data.
- A dedicated skill can make agent drawings consistent: this one computes every point with an isometric projection kernel and takes its colors from the host project, instead of letting the model eyeball coordinates.
- Good use cases named in the thread: architecture explanations, internal docs, article lead images, and hardware subjects such as servers and enclosures.
- Turn your own repetitive tasks into skills. The author built this one because he kept making isometric drawings for internal docs.
- If you publish skills, consider a marketplace.json so tools like Claude can pick up updates from GitHub (a reply suggestion, unconfirmed).

**Caveats:**
- Similar tools exist ("anatomy", and "hairline" by @lucasmarkes__); the author was not aware of them. Compare before adopting.
- Results reported in replies are anecdotal. Which model produced the demo examples was not stated.

## Topics

- Agent Skills
- Diagrams as Code and SVG
- Technical Documentation
- Developer Tooling
