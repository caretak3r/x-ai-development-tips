# NVIDIA Nanolize: Test-Firewalled Coding-Agent Harness for Rewriting Codebases to Half the Size

**Source:** [https://x.com/paonx_eth/status/2135015346402951380](https://x.com/paonx_eth/status/2135015346402951380)  
**Author:** @paonx_eth  
**Date:** 2026-12-21 (America/New_York)  
**Found in:** likes  
**Code:** [NVlabs/nanolize](https://github.com/NVlabs/nanolize)

## Original Text

> Holy f*ck, NVIDIA just open-sourced a tool that rewrites your code at half the size...
>
> https://github.com/NVlabs/nanolize
>
> Your own Claude or Codex rebuilds it from scratch, and everything you keep works exactly like before. Sorry Karpathy..

## Thread Context

- The post includes 7 detailed slides breaking down NVIDIA Research's Apache 2.0 coding-agent harness `NVlabs/nanolize`, which works with Claude Code, Codex, and Gemini.
- **How the 6-stage pipeline works (Slide 7):**
  1. **Discover:** Maps the repository into a tree of capabilities.
  2. **Select scope:** You tick which capabilities stay (core + dependencies by default), or run unattended with `scope=all unattended=on`.
  3. **Freeze contract:** Original behavior, tests, and baseline outputs are frozen before rewriting starts.
  4. **Rewrite (with test firewall):** A fresh author agent starts in an empty workspace with no access to the tests and no git history, writing to a `nano` branch inside `nanolize-runs/<repo>/`. Your original checkout is untouched and nothing is auto-merged.
  5. **Verify and repair:** Every retained frozen check runs across the firewall; failures get up to 6 repair rounds. Optional `performance=on` triggers performance repairs on slower candidates, and `carry=auto` keeps device kernels verbatim.
  6. **Deliver:** Produces a result branch plus `README_NANO.md` reporting token counts before/after, checks passed, and an explicit list of gaps and omitted features.
- **Benchmarks shown (Slides 2 to 5):** Across 23 rewritten repos in 7 languages (1,318/1,318 frozen checks passing), average token reduction was -45.3% across 9 Python repos and -58.8% across 14 multi-language repos, including `psf/requests` (-40.1%, 101/101 checks), `huggingface/accelerate` (-42.5%, 153/153), `google/uuid` (-62.0%, 53/53), `facebook/react` 6 core packages (-85.6% total / -39.4% inside rewritten packages, 52/52 checks), and `ggml-org/llama.cpp` x86 CPU + CUDA core (-94.8% total / -28.7% across rewritten `src/`, 104/104 behavior checks and 9/9 performance criteria at 0.96x to 1.82x CPU speed).
- **Standalone skills without a full rewrite (Slides 1 and 6):** Includes `nano-coding` (everyday lean code) and `nano-code2video` (procedural video/shader/Blender/Three.js renders, reported -51.4% code size, -68.7% session tokens, -53.2% cost) installable via `cp -R nano-skill/nano-* ~/.claude/skills/`.
- **Quick start (Slide 1):** `uv tool install --python 3.12 git+https://github.com/NVlabs/nanolize.git`, then install as a Claude Code plugin (`claude plugin marketplace add https://github.com/NVlabs/nanolize.git && claude plugin install nanolize@nanolize`, invoked via `/nanolize:nanolize path/to/repo`) or Codex plugin (`$nanolize path/to/repo`). Linux runners require `bwrap`.

## Useful Replies

- **@Kaggii_** ([link](https://x.com/Kaggii_/status/2135047654140944793)): Noted that selecting which behaviors to keep and verifying them against the original is the key design choice, and that a leaner codebase also saves tokens every time an agent reads it later.
- **@leecw0105** ([link](https://x.com/leecw0105/status/2135044933778096456)): Raised the practical caveat that cutting codebase size in half carries risk of subtle edge cases slipping past verification on real production repos.
- **@SookieWinehouse** ([link](https://x.com/SookieWinehouse/status/2135284893760512091)) and **@P33RL3SS** ([link](https://x.com/P33RL3SS/status/2135368477623914721)): Questioned how much value the harness adds over a direct refactoring prompt. The slides answer this via the frozen behavioral contract, the test firewall that prevents the author agent from gaming tests, capability scoping, and bounded repair loops.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![Slide 1: Nanolize quick-start commands for Claude Code, Codex, and standalone skills](https://pbs.twimg.com/media/HaEY00hXAAA2OTB.jpg)  
Original URL: https://pbs.twimg.com/media/HaEY00hXAAA2OTB.jpg

![Slide 2: Benchmark table of 22 rewritten libraries with token reductions and check counts](https://pbs.twimg.com/media/HaEY2PSXUAAH5Iu.jpg)  
Original URL: https://pbs.twimg.com/media/HaEY2PSXUAAH5Iu.jpg

![Slide 3: Summary metrics across requests, detectron2, accelerate, and uuid](https://pbs.twimg.com/media/HaEY3qMXUAADnS1.jpg)  
Original URL: https://pbs.twimg.com/media/HaEY3qMXUAADnS1.jpg

![Slide 4: React nano rewrite breakdown](https://pbs.twimg.com/media/HaEY5FpXcAAVOSM.jpg)  
Original URL: https://pbs.twimg.com/media/HaEY5FpXcAAVOSM.jpg

![Slide 5: llama.cpp nano rewrite breakdown with performance criteria](https://pbs.twimg.com/media/HaEY6wlWUAAOXgg.jpg)  
Original URL: https://pbs.twimg.com/media/HaEY6wlWUAAOXgg.jpg

![Slide 6: nano-code2video standalone skill benchmarks and rules](https://pbs.twimg.com/media/HaEY77CWQAEwOFW.jpg)  
Original URL: https://pbs.twimg.com/media/HaEY77CWQAEwOFW.jpg

![Slide 7: Nanolize 6-stage architecture and test firewall diagram](https://pbs.twimg.com/media/HaEY9cqXsAAAMXg.jpg)  
Original URL: https://pbs.twimg.com/media/HaEY9cqXsAAAMXg.jpg

### Linked Repository Preview

[![NVlabs/nanolize repository preview](https://opengraph.githubassets.com/027326de547f8d57e00985ae01a545e3c3cc7aaa0b5e42bed1265d57906da2d6/NVlabs/nanolize)](https://github.com/NVlabs/nanolize)  
Preview image URL: https://opengraph.githubassets.com/027326de547f8d57e00985ae01a545e3c3cc7aaa0b5e42bed1265d57906da2d6/NVlabs/nanolize

## Extracted Tip / Why Useful

- When you need to shrink a bloated dependency or internal service into a minimal, agent-friendly codebase, use a test-firewalled rewrite pattern like `NVlabs/nanolize`: freeze baseline outputs and tests first, isolate the rewriting agent in an empty workspace so it cannot see or overfit to tests, and run verification plus bounded repair loops across the firewall.
- Even without rewriting an entire repo, borrowing the `nano-coding` skill pattern (keep deliverables flat, avoid premature abstractions until the second repetition) lowers both codebase size and future agent token consumption.
- Always isolate automated rewrites into a separate working copy and branch (`nanolize-runs/<repo>/`) with an explicit gap report (`README_NANO.md`) so omitted capabilities are visible rather than silently dropped.

**Caveats:**
- Verification is only as strong as the frozen behavioral checks; subtle untested edge cases can still slip through a clean-room rewrite.
- The largest headline reductions (such as -94.8% on `llama.cpp` and -85.6% on `react`) come mostly from dropping unselected backends and packages; token reduction inside the rewritten core itself is smaller (around -29% to -45%).
- Linux environments require `bwrap` (bubblewrap) to run the sandboxed harness.

## Topics

- Coding Agents and Agent Harnesses
- Codebase Simplification and Token Efficiency
- Agent Skills and Verification Firewalls
- Developer Tooling and Refactoring
