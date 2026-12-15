# Replace Agent Chat With a Ranked Inbox of Decisions

**Source:** [https://x.com/SavannahFeder/status/2132331189365268659](https://x.com/SavannahFeder/status/2132331189365268659)  
**Author:** @SavannahFeder  
**Date:** 2026-12-13 (America/New_York)  
**Found in:** likes

## Original Text

> we've finally cracked multiplayer for agents, and it looks nothing like slack.
>
> the breakthrough was killing chat
>
> chat doesn't scale past ~6 threads, treats everything as equal priority, buries critical context, etc.
>
> so we replaced it with a ranked inbox of decisions.
>
> agents run in the background until they need your judgment, then show up ranked by priority with only the context needed to make a decision.
>
> when you need a teammate in an agent thread, just tag them.
>
> the thread moves to their inbox, and you can also send anything for review: prototypes, designs, videos, docs
>
> nobody has to leave where they love to work.
>
> the app pulls in terminal sessions, syncs with slack, and runs on existing claude code/codex/antigravity subs.

## Thread Context

This is a product announcement. The author's follow-up says it is built at Dream, with multiplayer in early beta at [https://getdreaminbox.com/](https://getdreaminbox.com/?ref=multiplayer) ([link](https://x.com/SavannahFeder/status/2132343473395408903)). The product site was not read for this note.

Author answers in the replies:
- It is designed like an email inbox: the agent pings you when it needs you, you usually hit enter to approve a suggested answer, or reply in text. Agent-to-agent communication is being worked on, but sharing artifacts with teammates comes first ([link](https://x.com/SavannahFeder/status/2132339490345931260)).
- It predicts your next step about 90% of the time, so most actions are one keypress; processing 10 agents often takes under 2 minutes ([link](https://x.com/SavannahFeder/status/2132349114239328662), [link](https://x.com/SavannahFeder/status/2132343198999818713)).
- You can set rules and principles for what deserves your attention ([link](https://x.com/SavannahFeder/status/2132337271932371354)).
- It was built for single-player first; chat does not scale past a handful of threads solo or in a team ([link](https://x.com/SavannahFeder/status/2132333130262745201)).
- Teammates do not need to adopt it; they can comment without an account, and Slack messages are pulled in ([link](https://x.com/SavannahFeder/status/2132345667104432245)).

## Useful Replies

- @heysamir_ ([link](https://x.com/heysamir_/status/2132513441277513979)): built a similar feed in their own app where agents post updates against objectives ("missions") and the human sends commands or asks for detail. Chat stays embedded and transient, for real-time discussion only, not ongoing work.
- @DaveAtTidy ([link](https://x.com/DaveAtTidy/status/2132466197698363518)): caution: at scale, the last thing you want is more attention items with heavy context switching dumped on you at a high rate.

## Media

The video thumbnail could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files, so it is embedded from its original URL. The full video was not downloaded.

![Thumbnail of the product demo video](https://pbs.twimg.com/amplify_video_thumb/2132327757887799296/img/mix0PpmIByJvXVTH.jpg)  
Thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2132327757887799296/img/mix0PpmIByJvXVTH.jpg  
Video URL: https://video.twimg.com/amplify_video/2132327757887799296/vid/avc1/1920x1200/eilpjhH9WRS2Ci4b.mp4

## Extracted Tip / Why Useful

- **When you run many agents, chat threads stop scaling** (the author puts the limit around 6). Treat human attention as the bottleneck.
- **Have agents run in the background and surface only decisions,** ranked by priority, each with just the context needed to decide.
- **Pre-fill the likely answer** so most decisions are a single approve, with free text as the fallback.
- **Let users set rules for what deserves attention,** and route a thread to a teammate by tagging them instead of copying context into another tool.
- The same pattern can be built in-house as an objectives feed with transient chat, as one reply describes.

**Caveats:**
- These are a founder's claims about her own product (for example the 90% next-step prediction and the sub-2-minute figure); they were not independently checked.
- A reply warns that an inbox can still flood you; the value depends on ranking and filtering.

## Topics

- Multi-Agent Orchestration
- Human-in-the-Loop Approval
- Agent UX and Developer Tooling
- Attention Management
