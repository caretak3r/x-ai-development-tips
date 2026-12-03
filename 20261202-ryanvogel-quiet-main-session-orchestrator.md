# Quiet Main Session Over a Noisy Orchestrator

**Source:** [https://x.com/ryanvogel/status/2128290510133444669](https://x.com/ryanvogel/status/2128290510133444669)  
**Author:** @ryanvogel  
**Date:** 2026-12-02 (America/New_York)  
**Found in:** bookmarks, likes

## Original Text

> this is my new workflow for working with agents to reduce noise
>
> the main session (that I interact with) has full access to all sub sessions and only gets notified when a response is needed so it stays extremely clean and not noisy

## Thread Context

The post has a 52 second demo video. In a reply to @afifsohaili ([link](https://x.com/ryanvogel/status/2128307153882476663)) the author explains the layering:

> the main session is a thin layer over the orchestrator, the orchestrator gets all the noise (subagents returning, automated reminders,etc) the main session gets passed up stuff that only I (the human) needs to see that way I can sit down and easily knock everything out

He then posted a 132 second video with "some reasoning on why this works" ([link](https://x.com/ryanvogel/status/2128309830775374302)), quoting the original post.

Thread fetch: the conversation search returned 76 posts. The two videos were not watched for this note, so anything said only in the videos is not captured here.

## Useful Replies

- @afifsohaili ([link](https://x.com/afifsohaili/status/2128306420479299968)): runs one fewer layer, with the main session acting as the orchestrator, and asks how to steer subagents since subagents in opencode cannot receive user input; in his setup he asks in the main thread and it relays messages.
- @alexjgarram ([link](https://x.com/alexjgarram/status/2128476213295427739)): tells every agent in its system prompt to use the question tool almost exclusively, so a hook catches those questions and sends a notification; only important things reach the human.
- @kcosr ([link](https://x.com/kcosr/status/2128311719155962311)): uses a top-level agent that summarizes all completions and orchestrates the whole system, with ordinary subagents per thread.
- @olafurns ([link](https://x.com/olafurns/status/2128433882538090623)): runs multiple orchestrators and uses an inbox (@plannotator) to talk to one main session.
- @wrdkva ([link](https://x.com/wrdkva/status/2128453957395665400)): reports that even with subagent depth set to 2 in an opencode server, subagents could not start their own subagents. No fix was given in the posts read.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![thumbnail of the 52s demo video](https://pbs.twimg.com/amplify_video_thumb/2128290481436045312/img/bJ_KrFG4YUoH-lR0.jpg)  
Original video thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2128290481436045312/img/bJ_KrFG4YUoH-lR0.jpg  
Original video: https://video.twimg.com/amplify_video/2128290481436045312/vid/avc1/1920x1080/nKlqQRb74btCj5sk.mp4

![thumbnail of the 132s follow-up video](https://pbs.twimg.com/amplify_video_thumb/2128309521156112384/img/S9kx7DKl9DRERkN1.jpg)  
Original video thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2128309521156112384/img/S9kx7DKl9DRERkN1.jpg  
Original video: https://video.twimg.com/amplify_video/2128309521156112384/vid/avc1/1920x1080/CIhbCLOGLJZt7KqP.mp4

## Extracted Tip / Why Useful

Put a thin, quiet session between yourself and your agent fleet:
- Layer 1, the main session: the only one you talk to. It can see every sub session but only surfaces items that need a human decision or answer.
- Layer 2, the orchestrator: absorbs the noise, such as subagents returning, automated reminders and status chatter.
- Layer 3, the subagents: do the work.
- You can then sit down once and clear the queue of real questions instead of watching every stream.
- A simple way to get the same effect: tell agents to ask the human only through a dedicated question tool, and hook that tool to a notification.

**Caveats:**
- Some harnesses limit nesting (one reply reports opencode subagents could not spawn their own subagents), and subagents may not accept direct user input, so steering has to go through the parent session.

## Topics

- Multi-Agent Systems
- Agent Orchestration
- Human-in-the-Loop
- Developer Workflow
- Coding Agents
