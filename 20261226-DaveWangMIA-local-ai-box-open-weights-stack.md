# Local AI Box and Open-Weights Stack Checklist

**Source:** [https://x.com/DaveWangMIA/status/2136823375032954902](https://x.com/DaveWangMIA/status/2136823375032954902)  
**Author:** @DaveWangMIA  
**Date:** 2026-12-26 (America/New_York)  
**Found in:** likes

## Original Text

> PSA if you need to squeeze in a 2026 business tax deduction: buy a local AI box before Dec 31 and download every uncensored open source model you can fit on it.
> 
> Closed-source labs are only going one direction (more refusals, more censorship)
> 
> Meanwhile Congress is literally working overtime to force KYC for open source downloads or even outright ban open source ...
> 
> Once the weights are sitting on your own drive, nobody can nerf them, rate-limit you, etc.
> 
> Here's what you do:
> 
> (1) Buy a real local box:
> - NVIDIA DGX Spark (128GB memory, full CUDA)
> - Apple Mac Studio (128GB up to 512GB M5)
> 
> (2) Install the local stack:
> - Ollama or LM Studio for text
> - ComfyUI for image and video
> 
> Grab the abliterated (uncensored) models
> - Text: Muse Glimmer 1.5 abliterated
> - Text: Qwen 4 abliterated
> - Image: Qwen-Image 2.1 abliterated
> - Video: Wan 2.2
> 
> Easiest way to install the local stack is to send this Tweet to Claude Code or Codex or Grokbot desktop app and it'll handle downloading
> 
> btw - If you want my full guide to self-hosted GPUs and open-source compute, I write a (free) 616 page ebook: https://www.davewang.ai/resources/private-compute-playbook

## Thread Context

- Single post, no author continuation. The author's linked guide (https://www.davewang.ai/resources/private-compute-playbook) was not read for this note.
- The tax angle is the author's framing. Nothing in the thread verifies the tax claims, and this note does not give tax advice.

## Useful Replies

- **@denonccs** ([link](https://x.com/denonccs/status/2136998711926350139)): A Mac Studio ordered now will not ship until February and will not be charged or invoiced until then, so it would not count as a purchase this year.
- **@hailports** ([link](https://x.com/hailports/status/2136835239683223702)): Depreciation schedules make buying a DGX for a tax break messier than it sounds.
- **@nathansecnotes** ([link](https://x.com/nathansecnotes/status/2137077935572172824)): The box only earns its price if the data really has to stay on-premises; otherwise you are paying for hardware to run models you could rent.
- **@DeptofCountry** ([link](https://x.com/DeptofCountry/status/2136922249945092357)): If the goal is only preserving weights, a 10 to 20 TB hard drive is enough; the expensive box is only needed to run them.
- **@somewheresy** ([link](https://x.com/somewheresy/status/2136984591760081166)): Pointed to a one-install local stack with a private relay. The link is a t.co short link that was not resolved here.

## Media

Images are embedded from their original URLs. They were not saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Image attached to the @DaveWangMIA post](https://pbs.twimg.com/media/HaeE1whbEAAf-Pv.jpg)  
Original URL: https://pbs.twimg.com/media/HaeE1whbEAAf-Pv.jpg

## Extracted Tip / Why Useful

- A minimal local stack, as listed in the post: a high-memory box (NVIDIA DGX Spark with 128GB and full CUDA, or a Mac Studio with 128GB to 512GB), Ollama or LM Studio for text models, and ComfyUI for image and video. The post names abliterated (refusal-removed) variants of open-weight models and Wan 2.2 for video.
- Keeping weights on your own disk protects against later removals, rate limits or policy changes on hosted models.
- Decide based on data locality first (repliers' point): if data does not need to stay in the room, renting GPUs may be cheaper. If you only want to archive weights, buy storage, not compute.

**Caveats:**
- The political and regulatory claims in the post are the author's opinion and are not verified here.
- Check ship and invoice dates and depreciation rules before buying for a tax reason.
- Abliterated models remove safety refusals; treat their output and any agent using them with matching care.

## Topics

- Local Models
- Inference Hardware
- Open Weights
- Self-Hosting
