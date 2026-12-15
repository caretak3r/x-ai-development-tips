# A Curated Library of Prompts for Building Better UI With Agents

**Source:** [https://x.com/emilkowalski/status/2132451577638044081](https://x.com/emilkowalski/status/2132451577638044081)  
**Author:** @emilkowalski  
**Date:** 2026-12-14 (America/New_York)  
**Found in:** likes

## Original Text

> Made a page with my favorite prompt you can send to your agents.
> There are 17 of them, just the ones I really like.
>
> https://t.co/0cwAXPiNMa

The link resolves to [https://aiforui.dev/prompts](https://aiforui.dev/prompts) ("AI Prompts for Building Better UI", last updated December 14, 2026).

## Thread Context

The author did not continue the thread. The page itself says "16 of the best prompts" while the post says 17; the page as read had 16 numbered prompts. Each prompt credits its original author. The prompts below are copied from the page, grouped as the page groups them.

**Polishing what works**
- Polish pass (@emilkowalski): "Test this in the browser at different widths, with touch emulation, and on a throttled 3G connection. Fix anything that looks broken or feels off. Save a before and after screenshot for every fix and send me a summary afterwards."
- Fix layout shift (@emilkowalski): load every page with a slow connection and cache disabled at mobile and desktop widths, record every layout shift (late fonts, images, data, buttons that move, numbers that change width), check after interactions too, fix the cause not the symptom (reserve space, set dimensions, use tabular numbers, keep skeletons the same size as content), and record a before and after video of each fix.
- Size skeletons to the real UI (@aidenybai): "Audit my skeleton UIs. First measure my loaded UIs in different states with Playwright, then size my Skeleton components to those real UIs"
- Keyboard only (@MohakBajaj5): use the app with the keyboard only, tab through every screen, menu, modal and form, list every spot where focus disappears, gets trapped, skips a control, or lands somewhere invisible, and fix each with real buttons, labels and a visible focus ring, not tabindex hacks or click handlers on divs.

**Taking things out**
- Cut the extra words (@Voxyz_ai): "Cut taglines, helper text and secondary labels. If a screen needs them to make sense, fix the layout."
- Remove the slop (@LukeW): "remove the 75% of this UI that's agent slop."
- Rebuild on a scale (@Voxyz_ai): screenshot every page, list the 5 biggest hierarchy and density problems, define a spacing scale, type scale and at most 5 color tokens, rebuild using only those, no gradients, then screenshot at 1440 and 390 widths and fix what looks off.

**State and architecture**
- Implicit state machines (@steveruizok): "find all of the implicit state machines in my app"
- Learn from last week's bugs (@steveruizok): "Look at the last week of bugfixes. If we were to start this project over from scratch, what architecture decisions or feature adjustments would totally obviate those problems?"

**Performance**
- The missing 10x (@tobi): tell the agent a very strong engineer friend saw a 10x runtime speedup available that you cannot find, and ask for help finding it.
- A smaller first load (@pontusab): do a production build, record gzipped initial JS and LCP, find the biggest dependencies and routes, lazy-load what is not needed on first paint and prefetch on hover, verify nothing breaks, show a before and after table.
- Faster web fonts (@shuding): make fonts load faster without changing how anything looks or touching font-display and fallbacks; measure font bytes per page, subset to the characters, weights, axes and OpenType features actually used, split into a preloaded core plus an extended file behind unicode-range, pixel-diff before and after, report bytes per font and per page. The page says the full version is in the original post and took Inter from 337.5KB to 47.8KB on that author's blog (the original post was not read for this note).

**Reviewing the work**
- Make it verifiable (@mattpocockuk): "How do we make this change fully verifiable?" Ask it before the agent starts.
- Everything that's broken (@alexalbert__): read the whole project, find everything broken, inconsistent, inefficient, or no longer needed, fix what you are sure about and list the rest for review. Run it when a new model comes out.
- Could this be simpler? (@dhh): "could this be simpler?" as a repeated follow-up.
- A little delusional (@poteto): "make this 100x faster delete half the codebase without breaking anything turn every bug we've ever fixed into a property test find all implicit invariants, formally prove them or find counterexamples"

The page also answers "when to use a prompt instead of a skill": if you use a prompt often, turn it into a skill so it runs with one command or automatically.

## Useful Replies

- @jjtresidder ([link](https://x.com/jjtresidder/status/2132454433455759524)): these prompts start from the actual complaint ("this screen has way too much going on") instead of "make it nicer", which works better than style prompts because most people cannot name what is off.
- @shashankUX ([link](https://x.com/shashankUX/status/2132603679329095763)): prompts that name a constraint usually beat prompts that name a style.
- @hexablob ([link](https://x.com/hexablob/status/2132481040178675998)): a skeleton taller than its card is designed-in layout shift, and "make it verifiable" should probably run after every other prompt on a page.
- @adiiitya_k ([link](https://x.com/adiiitya_k/status/2132460593026412828)): add a handoff prompt asking the agent which parts a teammate can edit without touching the rest.
- @msllrs ([link](https://x.com/msllrs/status/2132460417888997671)): replied with two screenshots (embedded below); their content was not described in text.

## Media

Images could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files, so they are embedded from their original URLs.

![aiforui.dev prompts page preview image](https://aiforui.dev/og/prompts.png)  
Original URL: https://aiforui.dev/og/prompts.png

![Screenshot 1 from @msllrs reply](https://pbs.twimg.com/media/HZgFUh5WAAAxVql.png)  
Original URL: https://pbs.twimg.com/media/HZgFUh5WAAAxVql.png

![Screenshot 2 from @msllrs reply](https://pbs.twimg.com/media/HZgFZSeWYAA8Azf.png)  
Original URL: https://pbs.twimg.com/media/HZgFZSeWYAA8Azf.png

## Extracted Tip / Why Useful

- **Prompt from the symptom, not the style.** Describe what is wrong ("focus vanishes after the modal closes", "the skeleton is taller than the card") and give the agent a concrete procedure.
- **Make the agent prove each fix:** throttled network, several widths, touch emulation, and before and after screenshots, videos, or tables.
- **Constrain to force holistic design:** a fixed spacing scale, type scale and a few color tokens; or cut taglines and helper text and fix the layout instead.
- **Use short, strong follow-ups:** "find all of the implicit state machines", "could this be simpler?", "how do we make this change fully verifiable?", and a whole-project "everything that's broken" pass after each model release.
- **Promote prompts you reuse into skills.**

**Caveats:**
- The page also sells a paid course; only the free prompt list is summarized here. Several prompts are condensed above; copy the exact text from the page.

## Topics

- Prompt Engineering
- Frontend and UI Quality
- Coding Agents
- Verification
- Web Performance
