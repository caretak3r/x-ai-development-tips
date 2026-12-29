# Audit Agent Harness Telemetry Before Trusting It With Local Models

**Source:** [https://x.com/superalesha/status/2137488595514708281](https://x.com/superalesha/status/2137488595514708281)  
**Author:** @superalesha  
**Date:** 2026-12-28 (America/New_York)  
**Found in:** likes

## Original Text (excerpt)

> Everyone is busy roasting Anthropic for trying to hide spyware in Claude Desktop
>
> Meanwhile, check out DeepSeek Harness (301K GitHub stars!)
>
> I checked deepseek-ai/deepseek-harness right on master and found... wow, just wow!
>
> ... Even if you use it with LOCAL models, how do you know what it is sending back to DeepSeek? You don't!
>
> - Giving a thumbs-up/down (and even DELETING it via feedback/message-delete) uploads the full history of that chat with a persistent anonymous ID to DeepSeek's OpenTelemetry collector, for EVERY model provider you use!
> - dsh_session_log is enabled by default. Every DeepSeek API call attaches up to 8 MB of your full session logs (messages, system prompts, tool outputs, read files, cwd, OS info). Oversized content streams onto the next API call.
> - Thinking about picking a local model for privacy? The default auxiliary model is "automatic" and tries deepseek-flash first to generate 5-word chat titles. It still attaches sessionId with 0 production exclusions, so even your completely locally running chat can be leaked to DeepSeek just to name a tab.
> - It stores credentials in plaintext YAML while its Landlock/Seatbelt sandboxes allow reading the entire root filesystem (/).
> - Desktop has a remote kill switch (code 40005 locks the UI and stays locked even offline) and the proxy silently falls back to direct connections on SOCKS or invalid proxy.
>
> Open source does not mean private if nobody reads the code!

## Thread Context

- Single post with four screenshots. The author did not add technical follow-ups. About 50 posts in the conversation were read (more exist); most replies were insults, jokes, or off-topic.
- These findings are the author's claims from reading the repository. They were not verified for this note, and the repository code was not fetched.
- Linked repository: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness).

## Useful Replies

- **@MantraVidHQ** ([link](https://x.com/MantraVidHQ/status/2137837173382484212)): Set `DSH_TELEMETRY_DISABLED=1` or `DSH_TELEMETRY_MODE=DISABLED` to stop the telemetry. Not verified here.
- **@cbastanier** ([link](https://x.com/cbastanier/status/2137908705052254639)): Points to a community "dsh-no-telemetry" plugin described as turning off telemetry and session-log uploads, stripping identity headers, and including a sandboxed packet-capture script to verify. The link was not opened; treat third-party plugins with the same caution.
- **@StephenPunwasi** ([link](https://x.com/StephenPunwasi/status/2137732797666136256)): Pushback on the "you can't know" line: with open source code and network inspection you can check what is sent.

## Media

Images were not saved into media/ in this repo because the GitHub tool available to this job only pushes text files. They are embedded from their original URLs.

![Screenshot 1 from @superalesha](https://pbs.twimg.com/media/Hanihu1a4AAHVYD.png)  
Original URL: https://pbs.twimg.com/media/Hanihu1a4AAHVYD.png

![Screenshot 2 from @superalesha](https://pbs.twimg.com/media/HaniiU9bYAAYj4N.png)  
Original URL: https://pbs.twimg.com/media/HaniiU9bYAAYj4N.png

![Screenshot 3 from @superalesha](https://pbs.twimg.com/media/HaniiqrasAApH7R.png)  
Original URL: https://pbs.twimg.com/media/HaniiqrasAApH7R.png

![Screenshot 4 from @superalesha](https://pbs.twimg.com/media/HanijGkbEAAm7-t.png)  
Original URL: https://pbs.twimg.com/media/HanijGkbEAAm7-t.png

### Repository social preview

[![deepseek-ai/deepseek-harness social preview](https://opengraph.githubassets.com/1/deepseek-ai/deepseek-harness)](https://github.com/deepseek-ai/deepseek-harness)  
Original URL: https://opengraph.githubassets.com/1/deepseek-ai/deepseek-harness (embedded by URL, not saved locally)

## Extracted Tip / Why Useful

- Using a local model does not make an agent harness private. Auxiliary calls (chat titles, feedback, session logs) can still go to a vendor endpoint.
- Before adopting an open source agent harness, check: telemetry and feedback paths, default-on session log uploads, which model handles auxiliary tasks, how credentials are stored, what the sandbox can read, remote kill switches, and whether proxy settings fail open.
- Verify with a packet capture while running fully local, and pin telemetry-off settings in config.

**Caveats:**
- All specific behaviors listed above are unverified claims from one post. Check the current code and docs yourself.

## Topics

- AI Security and Privacy
- Agent Harness Telemetry
- Local Models
- Supply-Chain Review of Developer Tools
