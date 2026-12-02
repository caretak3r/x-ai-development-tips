# autoplan: Mine the Agent for Design Options, Then Decide

**Source:** [https://x.com/onusoz/status/2092366925770702962](https://x.com/onusoz/status/2092366925770702962)  
**Author:** @onusoz  
**Date:** 2026-08-25 (America/New_York)  
**Found in:** likes

## Original Text

> *autoplan*
>
> This is one of my most used workflows in pi now
>
> While working with AI agents, there is a mechanical process by which I mine the agent for ideas. This reduces an open-ended feature design or bugfixing problem to a multiple choice question
>
> Basically, I keep asking paraphrases of the question "is this the best design?" 2-3 times, and then make the agent list them out, with a preference for practicality and simplicity
>
> "Is this the most elegant and long-term production ready solution?"
>
> "Is this the holy grail?"
>
> And then a decision gate which makes the model list all options while recommending a certain one, with a preference for practicality
>
> For example, while developing a plugin for pi or openclaw, asking the holy grail often causes the model to suggest changing the plugin/extension API like "The holy grail would be for pi to implement such an such API". The decision gate ...

*(Excerpt. Open the source link for the full post.)*

## Thread Context

@onusoz packaged the routine as a skill in osolmaz/pi-workflows; trigger it by saying "autoplan this".

Thread fetch: conversation search returned 0 replies (the post shows 12 direct replies); 0 kept as useful. Replies could not be fetched, so this note works from the post itself.

## Media

Images below are embedded from their original URLs. They could not be uploaded to this repo because the GitHub tool only pushes text; local copies exist for a later binary push.

![video thumbnail 1 from the post](https://pbs.twimg.com/amplify_video_thumb/2092360518040207360/img/sReaG76LwHtSnyip.jpg)  
Original video thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2092360518040207360/img/sReaG76LwHtSnyip.jpg

[![Social preview of osolmaz/pi-workflows](https://opengraph.githubassets.com/1/osolmaz/pi-workflows)](https://github.com/osolmaz/pi-workflows)  
Linked repo (not cloned or read): https://github.com/osolmaz/pi-workflows

## Extracted Tip / Why Useful

Reduce an open-ended design or bugfix problem to a multiple-choice question. Ask paraphrases of "is this the best design?" two or three times (for example "most elegant and long-term production-ready?" and "is this the holy grail?"), have the agent list the options, then use a decision gate that lists all options and recommends one with a bias toward practicality.

The gate matters: asking for the "holy grail" tends to produce suggestions to change the plugin API itself, and the gate curbs that.

**Caveats:**
- Not foolproof. He sometimes rejects all options, proposes his own, or reruns it.

## Topics

- Agent Workflows
- Prompt Engineering
- Design Review
- Skills
