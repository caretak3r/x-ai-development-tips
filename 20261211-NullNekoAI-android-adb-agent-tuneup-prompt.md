# Agent-Driven Android Tune-Up Over ADB: Read-Only Audit First, Approved Changes Second

**Source:** [https://x.com/NullNekoAI/status/2131350794863788525](https://x.com/NullNekoAI/status/2131350794863788525)  
**Author:** @NullNekoAI  
**Date:** 2026-12-11 (America/New_York)  
**Found in:** likes

## Original Text (excerpt)

> People are using Gemini 4 Neon in Antigravity over ADB to run a full tune-up on sluggish Android phones [...]
>
> The best part? Zero Root, and you never let AI touch your phone blindly. Lock it into a two-phase prompt:
>
> - Phase 1 (read-only): audits 5 bottlenecks (RAM/ZRAM pressure, CPU thermal throttling, background battery whitelist hogs, refresh rate locks and ART compilation, plus storage and DNS latency) and ranks every fix by risk.
> - Phase 2 (only what you approve): writes a revert command before every edit, auto-rolls back if a network tweak drops connectivity, and benchmarks before and after.
>
> Core system services, banking and payment apps, calls, SMS, thermal limits, and your app logins stay completely untouched.
>
> Turn on USB Debugging (or Wireless Debugging over Wi-Fi) on your phone, then drop this into Antigravity (select Gemini 4 Neon), Claude Code, or Codex:

The full prompt from the post:

```text
Run a safe, comprehensive diagnostic and performance tune-up on my Android phone over ADB without Root.

Phase 1 is strictly read-only. Any system configuration change requires my explicit approval first.

[5 Diagnostic Dimensions]
1. Memory & ZRAM: Check RAM, ZRAM, and Swap usage and memory pressure (dumpsys meminfo, /proc/meminfo), and flag abnormal memory-hogging processes.
2. CPU & Thermals: Check CPU load, device temperature, and active thermal throttling states. Separate real hardware heat limits from runaway background processes.
3. Background & Battery: Audit persistent background processes and the battery optimization whitelist. Flag apps untouched for months that still hold background or Doze exemptions, and classify them as Keep, Confirm, or Restrict.
4. Display & Smoothness: Check actual refresh rate locks, animation scales, and ART compilation status for my most-used apps.
5. Storage & Network: Check top app caches, large storage hogs, and DNS response latency to spot abnormal disk bloat or network bottlenecks.

[Strict Safety Rules]
- Never require Root, clear app user data, or perform any irreversible changes.
- Never touch core OS services, banking or payment apps, calls, SMS, primary notifications, personal files, or saved logins.
- Never disable thermal throttling limits or system security protections.
- Auto-detect my device model, OEM skin, and Android version, and tailor recommendations to my hardware.
- Before making any change, back up the original setting and output an exact one-line rollback command.
- Any network or DNS change must include automatic rollback if connectivity drops.
- After optimization, benchmark before and after under the same conditions and provide full restore steps.
- If a metric cannot be measured without Root, state it clearly instead of guessing.

Start with Phase 1 only. Output a full diagnostic report, categorize every recommendation as "Low Risk", "Confirm First", or "Manual Only", and wait for my approval before making any changes.
```

## Thread Context

A single long post with no media and no author continuation thread. The conversation search returned 47 posts. The author answered a few questions in replies; most other replies were reactions, jokes, or off-topic phone talk.

## Useful Replies

- @anaisbetts ([link](https://x.com/anaisbetts/status/2131419673623248896)): run `adb bugreport` and give the agent the zip it produces, since it has a lot of statistics for finding problems like these. The author agreed ([link](https://x.com/NullNekoAI/status/2131423357115814290)): "adb bugreport is a goldmine if you let it grep the zip."
- @NullNekoAI ([link](https://x.com/NullNekoAI/status/2131423861170475461)), asked why one model is singled out: other models work too; the author feels this one knows more obscure Android quirks and digs deeper. @zoolian33 ([link](https://x.com/zoolian33/status/2131509302540353648)) and @trojanw0w ([link](https://x.com/trojanw0w/status/2131633709719970199)) said other models (Antigravity's base model, Claude) also did well with this kind of prompt.
- @NullNekoAI ([link](https://x.com/NullNekoAI/status/2131423433225609341)): the no-root rule is there so nobody bricks their phone with a bootloop.
- @MrSaid60582 ([link](https://x.com/MrSaid60582/status/2131456619548422249)), translated from Chinese: without root, ADB tuning can really only change things like background limits, animation scales and caches. Thermal throttling and many memory parameters are locked by the vendor, and battery health matters more than any tweak, so do not expect a one-click fix.
- @Lucas7yzz ([link](https://x.com/Lucas7yzz/status/2131460054872453587)), translated from Chinese: dedicated ADB toolbox tools exposed to the agent over MCP work better, though still not as well as root.
- @arhanahmadkhan_ ([link](https://x.com/arhanahmadkhan_/status/2131446478208131080)) asked whether it keeps a log of every change so you can revert the one that broke something. No answer was found in the thread; the prompt's own rule of one rollback command per change covers this only if you save that output.
- @grok ([link](https://x.com/grok/status/2131635994713604370)), asked to rate the post's claims: rated the battery claim as bait; ADB cleanup can reclaim cache, calm background apps and ease throttling, but a jump from hours to a full day only happens on a phone already in bad shape.

## Media

None.

## Extracted Tip / Why Useful

The reusable lesson is the shape of the prompt, not the phone tweaks. It is a good template for any agent that gets shell access to a real device or system:

- **Split the job into two phases.** Phase 1 is read-only diagnosis that ends in a report. Phase 2 changes only what you approve.
- **Make the agent rank every fix by risk** (here "Low Risk", "Confirm First", "Manual Only") so approval is a quick, informed decision.
- **Require a rollback command before every change,** and an automatic rollback for changes that can cut off access (network and DNS here).
- **Name the no-touch zones explicitly** (core services, banking and payment apps, logins, security protections) instead of trusting the agent's judgment.
- **Ask for before and after benchmarks under the same conditions** so you can see whether the changes helped.
- **Tell it to say when it cannot measure something** rather than guess.
- **Feed it a bulk diagnostic dump** such as `adb bugreport` instead of making it run many small probes.

**Caveats:**
- The battery and storage gains in the post are the author's claims with no measurements shown, and several replies, including a model asked to rate it, call them exaggerated.
- Without root, many settings are locked by the vendor; most real gains come from background limits, caches and animation scales.
- Keep the rollback commands the agent prints; nothing in the thread confirms the agent keeps its own change log.

## Topics

- Prompt Engineering
- Agent Safety and Guardrails
- Human-in-the-Loop Approval
- Coding Agents with Device Access
- Android and ADB
