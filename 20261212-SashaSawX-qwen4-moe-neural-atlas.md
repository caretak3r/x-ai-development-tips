# Qwen4-35B-A3B Neural Atlas: Follow One Token Through a Mixture-of-Experts Model in 3D

**Source:** [https://x.com/SashaSawX/status/2131923400427753764](https://x.com/SashaSawX/status/2131923400427753764)  
**Author:** @SashaSawX  
**Date:** 2026-12-12 (America/New_York)  
**Found in:** likes

## Original Text

> The hype posts on Astra 6.3 got me curious and so I wanted to make a little three.js visualisation for myself and decided Qwen4-35B-A3B's architecture would be a good candidate.
>
> Click here to follow one token through the entire neural network of the LLM yourself - https://t.co/jt04xfvX8U
>
> Follow the thread for further thoughts and details:

The link resolves to [https://sashasaw.github.io/qwen-atlas/](https://sashasaw.github.io/qwen-atlas/) ("Neural Atlas · Qwen4 in 3D").

## Thread Context

The post has a 50 second demo video. The author continued in three posts:

- Astra 6.3 does impressive things, but many parts outside the model help it get there. With reverse engineering and decompilation trending, the author wonders how much of that can be brought over to local models.
- The author has been building educational video pipelines, locally and hosted, using AI to generate simple 2D HTML5 animations, and the accurate three.js visuals got them thinking about adding 3D.
- With local models getting good at building HTML for quick reports and animations, 3D interactive models on personal hardware may follow.

What the atlas page shows (read from the page): Qwen4-35B-A3B with 35B core parameters and 3B active, 40 layers, 256 experts per layer with 8 routed experts plus 1 shared. The decoder stack is listed as 30 Gated DeltaNet layers and 10 sparse attention layers. A token inspector shows the token ID, its 2,048-dimension vector, and the top-10 next-token probabilities on a recorded inference of "The quick brown fox" (for example "jumps" 51.3%, "jumped" 36.2%), with a note that greedy decoding picks the top score. The author said in a reply that it covers only Qwen for now. Several replies asked whether it is open source; no answer with a repo link appeared in the conversation.

## Useful Replies

- @MaximIJ97 ([link](https://x.com/MaximIJ97/status/2132470234376229171)): asked whether the viewer highlights the expert with the top routing weight or the biggest contribution. Replaying the bundled recording, on the first output coordinate a lower-weight expert made the largest absolute routed contribution in 241 of 400 token-layer cases.
- @kuldeep_youxai ([link](https://x.com/kuldeep_youxai/status/2132203624235475414)): running Qwen4 35B-A3B in Chrome on a 12 GB card, the first pass streams experts from disk at 3.27 tok/s; the same prompt again ran at 52.35 tok/s with 8,960 cache hits and 0 misses. Expert reuse across repeated prompts matters a lot for offloaded MoE inference.
- @sebuzdugan ([link](https://x.com/sebuzdugan/status/2132059000510284159)): a single-token trace explains routing but misses expert contention when requests arrive together.
- @nelsondsouzaa ([link](https://x.com/nelsondsouzaa/status/2132130247277527510)): idea: put a second model next to it and watch the same token take a different path.
- @LeviTurk ([link](https://x.com/LeviTurk/status/2132147798506402286)): pointed to another visualization that covers quantization and attention in detail ([post](https://x.com/LeviTurk/status/2131290011542712479); not read for this note).
- @exp_ix_ ([link](https://x.com/exp_ix_/status/2132398995704082911)) and @pijcab ([link](https://x.com/pijcab/status/2132277101004751307)): for beginners, the Hugging Face LLM course ([https://huggingface.co/learn/llm-course/chapter1/1](https://huggingface.co/learn/llm-course/chapter1/1)) plus the docs, reference papers, and blogs shipped with models.

## Media

The video thumbnail could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files, so it is embedded from its original URL. The full video was not downloaded.

![Thumbnail of the 50 second demo video of the 3D Qwen4 atlas](https://pbs.twimg.com/amplify_video_thumb/2131922219886387200/img/VQFVBbfPe4WDlfQF.jpg)  
Thumbnail URL: https://pbs.twimg.com/amplify_video_thumb/2131922219886387200/img/VQFVBbfPe4WDlfQF.jpg  
Video URL: https://video.twimg.com/amplify_video/2131922219886387200/vid/avc1/1670x1080/JAzMPrRLRJsznulO.mp4

## Extracted Tip / Why Useful

- **Use the atlas to learn how a modern MoE LLM works:** step a token through embedding, the hybrid Gated DeltaNet and sparse attention stack, expert routing, and the LM head, and see the next-token probabilities.
- **Routing weight is not the same as contribution.** One reply's replay found a lower-weight expert often made the biggest contribution, so do not read the top-weighted expert as the one doing the work.
- **For local MoE inference with experts offloaded to disk, caching dominates speed.** A reply measured about 16x faster generation on a repeated prompt once the experts were cached.
- **Single-token views hide serving effects** such as expert contention under concurrent load.
- **Local models can now build these explainers.** The author builds HTML and three.js visuals with AI for educational content.

**Caveats:**
- The atlas uses a recorded inference, not a live run. No source repo link was found.
- Reply numbers are single reports from the repliers' own setups.

## Topics

- LLM Architecture and Mixture of Experts
- Interpretability and Visualization
- Local Models
- Inference Performance
- Learning Resources
