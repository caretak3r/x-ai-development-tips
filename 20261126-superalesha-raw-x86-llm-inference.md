# Raw x86-64 Machine Code LLM Inference (Beating llama.cpp)

**Source:** [https://x.com/superalesha/status/2126041962272690479](https://x.com/superalesha/status/2126041962272690479)  
**Author:** @superalesha  
**Date:** 2026-11-26

## Original Text

> Claude Opus 5.5 and Gemini 4 Neon just hand-wrote Qwen3-0.6B inference engines in RAW x86-64 machine code and BOTH beat llama.cpp.
>
> Zero compilers. Zero assemblers. Just raw hex piped into xxd -r -p.
>
> Opus squeezed it into 7,331 bytes. Neon hit 188.93 tok/s (+81.4%).
>
> Both models 

*(Related earlier post about baking Qwen3-0.6B into a 24KB pure assembly OS that boots and runs faster than native Linux llama.cpp)*

## Extracted Tip / Why Useful

Demonstration of extreme optimization: frontier models generating raw x86-64 machine code inference engines that outperform llama.cpp, and even a full custom OS binary under 25KB. Interesting for low-level inference optimization, educational purposes, and exploring what models can do with assembly-level code generation.

## Topics

- LLM Inference Optimization
- Assembly / Machine Code
- Local Models
- Extreme Compression / Bare Metal
