# Bloodshot: Code-First Film Studio for AI Coding Agents

**Source:** [https://x.com/Layton_Gott/status/2136687239270736023](https://x.com/Layton_Gott/status/2136687239270736023)  
**Author:** @Layton_Gott  
**Date:** 2026-12-25 (America/New_York)  
**Found in:** likes

## Original Text

> the team behind OpenCode just open sourced an entire film studio for AI coding agents...
> 
> it's called Bloodshot and it's written in Blood.
> 
> - 3D modeling
> - physics simulations
> - character animation
> - motion graphics
> - path tracing
> - video editing
> - sound mixing
> 
> your entire film compiles into a single ~5MB executable with zero third-party runtime dependencies.
> 
> and since every frame renders independently, you could theoretically render a 30 second video at 24fps across 720 different machines simultaneously.
> 
> MIT licensed as well btw.
> 
> https://github.com/anomalyco/bloodshot

## Thread Context

- The author replied that Blender is better for this use in both quality and speed ([link](https://x.com/Layton_Gott/status/2136866176705683613)), that he uses it for 3D modeling rather than video editing so far ([link](https://x.com/Layton_Gott/status/2136857567272026551)), and that in his tests Blood is much faster than Rust at some things and much slower at others ([link](https://x.com/Layton_Gott/status/2136858269624988042)).
- On Windows he opens Ubuntu and runs it under Linux ([link](https://x.com/Layton_Gott/status/2136874830360416618)).
- The thread has many replies; roughly the first 75 were reviewed.

## Useful Replies

- **@Zooming0101** ([link](https://x.com/Zooming0101/status/2137140937365061981)): The value is that a film becomes diffable. With independently rendered frames you can re-render only frames a commit touched, bisect the commit that broke a shot, and put frame hashes in CI so a refactor that changes pixels fails the build.
- **@raythurnvoid** ([link](https://x.com/raythurnvoid/status/2136931014257807743)): Tried it; it could not replace Blender and the rest of the stack, but is a promising project.
- **@stas_sorokin_** ([link](https://x.com/stas_sorokin_/status/2136899699776856548)): The hard part is keeping existing physics intact as new edits land, citing 3DGameAgentBench results (25 of 53 builds passing). Not verified here.

## Linked Repository

- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot): GitHub description "A code-first film studio written in Blood" (language shown as C, default branch dev). The repository code was not fetched.

![Social preview for anomalyco/bloodshot](https://opengraph.githubassets.com/1/anomalyco/bloodshot)  
Original URL: https://opengraph.githubassets.com/1/anomalyco/bloodshot

## Media

Images are embedded from their original URLs. They were not saved into media/ in this repo because the GitHub tool available to this job only pushes text files. The post has no images of its own.

## Extracted Tip / Why Useful

- A code-first media pipeline fits coding agents: scenes are text the agent can edit, diff and review, and independent frame rendering allows parallel renders across machines.
- Borrow the CI idea from the replies for any agent-generated visual output: hash rendered frames and fail the build when an unrelated change alters them.

**Caveats:**
- The author and testers say Blender is still better for heavy 3D quality and speed.
- Blood is a new language; expect rough edges, and Windows users may need Linux or WSL.

## Topics

- Coding Agents
- Code-Generated Video
- Developer Tooling
- Rendering
