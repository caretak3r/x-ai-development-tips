# LOP3-NET: Compiling a Neural Net Directly Into NVIDIA GPU L1 Instruction Cache

**Source:** [https://x.com/superalesha/status/2133610834027020325](https://x.com/superalesha/status/2133610834027020325)  
**Author:** @superalesha  
**Date:** 2026-12-17 (America/New_York)  
**Found in:** likes  
**GitHub repository:** [alesha-pro/weird-silicon (03-lop3-net)](https://github.com/alesha-pro/weird-silicon/tree/main/03-lop3-net)

## Original Text

> Insane. 7.76 BILLION images per second on one RTX 3090 using ZERO bytes of VRAM for weights.
>
> I compiled a neural net straight into NVIDIA GPU machine instructions. Building on difflogic, LOP3-NET bakes 6,493 trained 3-input logic gates directly into NVIDIA SM86 LOP3.LUT opcodes in the 128 KiB L1 instruction cache.
>
> Zero weight memory loads. No register spills. And 0.0% DRAM traffic for weights (the only thing touching DRAM is your input data).
>
> It hits 7.76B images/sec on Fashion-MNIST (8.73B/sec on MNIST, bit-exact vs PyTorch across 100,000 votes) and leaves 99% of GPU memory bandwidth untouched so you can run an LLM at the same time with no slowdowns.
>
> The big picture: instead of reading weights from slow memory, the neural net becomes raw machine code inside the fastest cache on your chip. That makes small vision models absurdly fast and invisible when sharing a GPU with a big LLM.
>
> Full MIT code and cuobjdump SASS dumps in the reply.

## Thread Context

- In the immediate continuation reply ([link](https://x.com/superalesha/status/2133610878432068038)), @superalesha links the MIT-licensed repository ([alesha-pro/weird-silicon/tree/main/03-lop3-net](https://github.com/alesha-pro/weird-silicon/tree/main/03-lop3-net)) containing the CUDA compiler, benchmarks, and raw `cuobjdump -sass` dumps showing 6,493 `LOP3.LUT` instructions, 0 weight `LDG` loads, and 0 `STL/LDL` register spills.
- Extra RTX 3090 numbers from @superalesha: 25.7x to 119.8x faster than C++ cuBLAS FP16 MLPs (still 3.20B/sec on cold >300 MB DRAM streaming), while keeping 98.8% to 100.3% of the bandwidth of a concurrent 256 MB LLM stream compared to 62.4% with an FP16 MLP.
- Accuracy trade-off noted by @superalesha: fitting inside the 128 KiB L1 I-cache cap puts Fashion-MNIST accuracy at 84.63% (3% to 5% behind bigger FP16 MLPs) and MNIST at 93.30%.
- In replies to questions on capacity ([link](https://x.com/superalesha/status/2133614226333892989)), @superalesha notes that L1 instruction cache is 128 KiB and this model barely fits with basically zero headroom left. On input feeding ([link](https://x.com/superalesha/status/2133636828859416862)), he acknowledges that actually reading MNIST from disk at ~6 TB/s is a separate bottleneck.

## Useful Replies

- @felopi32 ([link](https://x.com/felopi32/status/2133780410442391883)): Independently reproduced the benchmark on an RTX 3070, reporting peak 3,925 M/s (106x cuBLAS FP16), cold-DRAM 86x, LLM co-execution retention 98.5% vs 81.3% for FP16, and `dmon` MEM 0% vs 68%.
- @_kvnloo ([link](https://x.com/_kvnloo/status/2133783004468113799)): Raises a key co-execution caveat: asks whether the co-execution test is just a `float4` memory loop and whether 255 registers per thread plus 114 KiB of L1 I-cache would actually compete with a real LLM decode kernel sharing the same SM.
- @rom1504 ([link](https://x.com/rom1504/status/2133634310053736643)) and @sleep_deprivado ([link](https://x.com/sleep_deprivado/status/2133664192427430039)): Point out that real-world throughput is still bounded by how fast input images can be read from disk, network, or DRAM.
- @jadachr1s ([link](https://x.com/jadachr1s/status/2133785237016514616)): Suggests an architectural extension: instead of replicating the same small model across every SM, place a different specialist model on each of the 82 SMs on an RTX 3090 (or combine them via majority vote) to use ~10.5 MiB of aggregate L1 I-cache with no extra DRAM weight traffic.
- @sebuzdugan ([link](https://x.com/sebuzdugan/status/2133922688578269383)): Notes that zero bytes of VRAM for weights does not remove the hard instruction cache ceiling as gate counts grow.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files. The full video was not downloaded.

![Thumbnail of the LOP3-NET demo video](https://pbs.twimg.com/ext_tw_video_thumb/2133610564618510337/pu/img/xyISJve-G4HNPTSN.jpg)  
Thumbnail URL: https://pbs.twimg.com/ext_tw_video_thumb/2133610564618510337/pu/img/xyISJve-G4HNPTSN.jpg  
Video: https://x.com/superalesha/status/2133610834027020325/video/1 (not downloaded)

[![alesha-pro/weird-silicon repository preview](https://opengraph.githubassets.com/cb9a8bb8a9a04f15ade2794d2f85baa7373b406673e7f92f084fcf4723e204f8/alesha-pro/weird-silicon)](https://github.com/alesha-pro/weird-silicon/tree/main/03-lop3-net)  
Preview image URL: https://opengraph.githubassets.com/cb9a8bb8a9a04f15ade2794d2f85baa7373b406673e7f92f084fcf4723e204f8/alesha-pro/weird-silicon

## Extracted Tip / Why Useful

- For tiny, ultra-high-throughput classifiers or auxiliary models co-located on a GPU running a memory-bandwidth-bound LLM, compiling differentiable logic gate networks (building on difflogic) straight into GPU `LOP3.LUT` opcodes eliminates weight VRAM traffic by storing the model inside the L1 instruction cache.
- Inspect the compiled SASS with `cuobjdump -sass` to verify there are zero weight `LDG` loads and zero `STL/LDL` register spills when targeting L1 instruction cache residency.
- When co-executing an auxiliary model alongside an LLM on the same GPU, eliminating DRAM weight reads lets the small model avoid starving the LLM's memory bandwidth (reported at 98.8% to 100.3% retention on RTX 3090 and 98.5% on RTX 3070 against a concurrent memory stream).
- If you need more capacity than one SM's 128 KiB L1 I-cache, consider partitioning distinct specialist models across SMs (as suggested in replies) rather than spilling weights back to DRAM.

**Caveats:**
- Hard capacity ceiling: 128 KiB L1 I-cache per SM leaves almost no headroom past ~6,500 3-input gates, trading away 3% to 5% accuracy on Fashion-MNIST (84.63%) and limiting this to small models (MNIST/Fashion-MNIST scale).
- Peak 7.76B images/sec assumes inputs are already resident; cold >300 MB DRAM streaming drops throughput to 3.20B/sec, and real pipelines remain bounded by disk, network, or host-to-device I/O.
- Co-execution numbers measured against a synthetic memory bandwidth stream may not reflect SM register-file (255 regs/thread) and I-cache contention against a real LLM decode kernel on the same SM.

## Topics

- Inference and Serving
- GPU Kernel Optimization and SASS
- Differentiable Logic Gate Networks
- Local Models and Multi-Model Co-Execution
- Memory Bandwidth Optimization
