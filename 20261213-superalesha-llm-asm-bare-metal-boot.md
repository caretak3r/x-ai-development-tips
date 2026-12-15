# llm.asm: Boot an LLM Straight From a USB Stick on Bare Metal, No OS or CUDA

**Source:** [https://x.com/superalesha/status/2132171529647526190](https://x.com/superalesha/status/2132171529647526190)  
**Author:** @superalesha  
**Date:** 2026-12-13 (America/New_York)  
**Found in:** likes

## Original Text

> I plugged a 16 GB USB stick into a real PC with an RTX 3090 and booted Qwen3.5-9B straight from BIOS at 105.4 tok/s without Linux, Windows, or CUDA.
>
> No VM. No QEMU. No Proxmox. Just a real physical machine where I filmed the entire boot on my phone.
>
> Our 704 KB UEFI x86-64 assembly binary in llm.asm boots directly off the flash drive, loads Qwen3.5-9B (5.3 GB Q4_K_M) into memory, and wakes up the physical GPU through NVIDIA R610 GSP firmware without an OS or libcuda.
>
> You can type on a real USB keyboard directly on bare metal, get 105.4 tok/s with a 64K context window, and watch a live nvtop GPU HUD right on the monitor.

(Excerpt. The post opens and closes with the author's reaction to the result.)

## Thread Context

The author's first reply links the code: "Full source code, USB image packer, xHCI keyboard driver, and bare-metal UEFI assembly stack (MIT)" at [https://github.com/alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) ([link](https://x.com/superalesha/status/2132171572672614406)). The repository code was not opened for this note.

Author answers in the replies:
- Other models are supported; the choice of Qwen3.5-9B was about the USB stick size. Support depends on the model architecture, not the specific model ([link](https://x.com/superalesha/status/2132174666760651062)).
- Slow USB 3.0 is the only bottleneck; everything else is close to instant ([link](https://x.com/superalesha/status/2132174187452318185)).
- The USB stick is not needed after boot. Everything lives in RAM and VRAM and is gone on reboot ([link](https://x.com/superalesha/status/2132177744461168691)).
- It runs as a standalone thing you can launch before booting into any Linux distro ([link](https://x.com/superalesha/status/2132181038625599554)).
- The model can interact with the application layer, but the author restricted its access to its own runtime ([link](https://x.com/superalesha/status/2132234276104176083)).

This builds on the same author's earlier raw machine code inference work, see [20261126-superalesha-raw-x86-llm-inference.md](20261126-superalesha-raw-x86-llm-inference.md).

The conversation had well over 100 replies; the search returned the newest 125 and the author's own replies. Most other replies were reactions, explanations for non-technical readers, or token promotions.

## Useful Replies

- @uotiop69 ([link](https://x.com/uotiop69/status/2132673147446919409)): pushback that booting from a USB stick is not new (Ubuntu has a live mode that runs without installation). The difference in this project is that there is no OS or CUDA stack at all.
- @Pete694200 ([link](https://x.com/Pete694200/status/2132647250878689543)): plain explanation: normally programs run on an operating system that talks to the hardware; here the model runs directly on the hardware in machine code.

## Media

The video thumbnail and the repository preview image could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files, so they are embedded from their original URLs. The full video was not downloaded.

![Thumbnail of the bare-metal boot video](https://pbs.twimg.com/ext_tw_video_thumb/2132171313384931328/pu/img/Jv5tRH5G0T0gtFnO.jpg)  
Thumbnail URL: https://pbs.twimg.com/ext_tw_video_thumb/2132171313384931328/pu/img/Jv5tRH5G0T0gtFnO.jpg  
Video URL: https://video.twimg.com/ext_tw_video/2132171313384931328/pu/vid/avc1/1280x720/uqi7m0lgM4P87t_9.mp4?tag=12

[![alesha-pro/llm.asm repository preview](https://opengraph.githubassets.com/1/alesha-pro/llm.asm)](https://github.com/alesha-pro/llm.asm)  
Preview image URL: https://opengraph.githubassets.com/1/alesha-pro/llm.asm

## Extracted Tip / Why Useful

- **LLM inference does not strictly need an OS or the CUDA userspace.** A 704 KB UEFI assembly binary can load a 5.3 GB Q4_K_M model and drive an NVIDIA GPU through its GSP firmware, reported at 105.4 tok/s for Qwen3.5-9B on an RTX 3090 with 64K context.
- **Model support is per architecture.** Supporting a new architecture is the work; swapping models of a supported architecture is easy.
- **The boot medium only matters at load time.** After boot everything is in RAM and VRAM, so USB speed affects startup only, and nothing persists across reboots.
- **Useful as a reference** for minimal, appliance-style inference and for understanding how much of a normal stack is overhead.

**Caveats:**
- Speed numbers are the author's own demo on one machine; no independent benchmark appeared in the replies read.
- This is an experiment, not a production serving setup. The author deliberately limited what the model can access.

## Topics

- Local Models
- Inference Performance
- Bare-Metal and Low-Level Systems
- GPU Drivers and Firmware
