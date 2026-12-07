# UI Design Vocabulary to Feed Your Agent

**Source:** [https://x.com/chris_bgp/status/2129467125962027048](https://x.com/chris_bgp/status/2129467125962027048)  
**Author:** @chris_bgp  
**Date:** 2026-12-06 (America/New_York)  
**Found in:** likes

## Original Text

> You can only prompt what you can name. Here's the UI design vocabulary to feed your agent so it stops building slop:

The post is a long list grouped by category (full list, condensed to one line per group):

- **Layout and spacing:** grid systems, 8pt spacing scale, whitespace / negative space, proximity / grouping, alignment, optical alignment, visual rhythm, density, content max-width, gutters / margins, bento grid, sticky elements, layering / z-index scale, F-pattern / Z-pattern scanning, above the fold.
- **Typography:** type scale, line height / leading, tracking / letter-spacing, kerning, measure / line length, font pairing, weight contrast, tabular numerals, optical sizing, variable fonts, text wrap balance / pretty, widows / orphans, truncation / line clamp, overline labels / small caps, vertical rhythm.
- **Colour:** semantic colour tokens, neutral ramp, tinted neutrals, accent colour / 60-30-10 rule, contrast ratio (WCAG AA), OKLCH / perceptual uniformity, dark mode elevation, colour-blind safe palettes, gradients / mesh gradients, overlays / scrims, saturation discipline.
- **Depth and surface:** elevation scale, layered shadows, inset highlights, border vs shadow separation, hairline borders, corner radius scale, concentric radii, corner smoothing / squircles, background blur / glass, noise / grain, dividers vs spacing.
- **Components and states:** design tokens, component variants, interaction states (hover, focus, active, disabled), empty states, loading states / skeleton screens, error states, success states, overflow / long-content states, button hierarchy, touch targets (44pt), focus rings, inline validation, input masks, toasts / snackbars, modals / sheets / drawers / popovers, tooltips, command palette, segmented controls / tabs, combobox / typeahead, stepper / wizard, chips / badges / tags, data tables, pagination / infinite scroll, avatars / fallbacks, icon stroke weight / icon grid.
- **Interaction and motion:** microinteractions, easing curves, spring physics, duration scale, stagger, enter / exit choreography, shared element transitions, layout animation, interruptible animation, press feedback / scale on tap, hover intent, optimistic UI, direct manipulation, drag and drop affordances, gestures, scroll-linked animation, haptics, undo over confirm, reduced motion.
- **UX principles:** visual hierarchy, progressive disclosure, affordances / signifiers, Gestalt principles, Fitts's law, Hick's law, Jakob's law, Miller's law, Tesler's law, Doherty threshold, recognition over recall, mental models, information scent, cognitive load, sensible defaults, error prevention, forgiving formats, peak-end rule, aesthetic-usability effect, Von Restorff effect, goal gradient effect, Zeigarnik effect.
- **Navigation and structure:** information architecture, wayfinding, tab bar / sidebar / top nav, breadcrumbs, master-detail, deep linking, back behaviour, search / filters / facets, onboarding (FTUE), contextual help, keyboard shortcuts.
- **Copy:** microcopy, voice and tone, action-led button labels, error messages, label vs placeholder, helper text, sentence case, front-loading.
- **Responsive:** mobile-first, breakpoints, container queries, fluid type and spacing, touch vs pointer input, thumb zone, safe areas / notch, adaptive navigation, responsive tables.
- **Accessibility:** semantic HTML, ARIA roles / labels, keyboard navigation / tab order, focus management / focus trap, screen reader announcements, skip links, alt text, dynamic type / text scaling, high contrast mode, colour never the only signal, RTL / localization, text expansion.
- **Polish and quality:** pixel snapping, layout shift (CLS), image aspect ratios / placeholders, perceived performance, dark mode parity, favicon / OG image, squint test, reference matching, heuristic evaluation, design QA, visual regression testing, usability testing.

## Thread Context

The post quotes @poteto's "learn new words. you can only ask for what you can imagine" list ([post](https://x.com/poteto/status/2128224903812006072), also covered in [20261203-vineerpasam-twelve-words-ux-vocabulary.md](20261203-vineerpasam-twelve-words-ux-vocabulary.md)). There is no author continuation; the conversation search returned 28 posts, almost all replies, and the author's only reply was a one-word acknowledgment.

## Useful Replies

- @OscarMasse_ ([link](https://x.com/OscarMasse_/status/2129723502114820299)): ranked 31 of the terms by leverage on a coding agent. A term ranks high when the agent skips it unless you name it, missing it is costly, and you would never ask for it without the word. "Misleading" means naming it makes the agent worse. His tiers (from the attached image):
  - Must-know: error states, layout shift, reduced motion, focus management, semantic tokens, input labels, keyboard nav.
  - Underrated: tabular nums, text balance, text expansion, not color alone, touch targets, container queries, progressive disclosure.
  - Situational: hover intent, dark mode, interruptible animation, command palette, Fitts's law, deep linking, overflow.
  - Cosmetic: squircles, glassmorphism, grain, spring physics, bento grid.
  - Misleading: Miller's law, Hick's law, above the fold, F-pattern, Zeigarnik effect.
- @tobiashaas_ ([link](https://x.com/tobiashaas_/status/2129605779023880201)): vocabulary sticks when it lives in code. Turn the 8pt scale into `--space-1` to `--space-8` custom properties and put the names in AGENTS.md or CLAUDE.md, so the agent cannot invent a 13px gap and every session starts with the same words.
- @tiepnk9719891 ([link](https://x.com/tiepnk9719891/status/2129576943867859339)): attach numbers to the names. "8pt scale" alone can still give a 13px gap; "spacing: 4/8/12/16/24 only" usually does not.
- @smnaymurrahman ([link](https://x.com/smnaymurrahman/status/2129803008070606869)): teach concentric radii first: inner radius = outer radius minus the padding between them. Skipping it makes nested cards look slightly off even with perfect spacing.
- @ETaibert71108 ([link](https://x.com/ETaibert71108/status/2129866424676126788)): agents almost never style the focus state, and it is the first thing that breaks for keyboard users.
- @Jackiastic ([link](https://x.com/Jackiastic/status/2129877075503030722)): caveat: models treat these terms like checkboxes ("add 8pt grid", "add spring physics"). The real unlock is knowing when to break them, such as when optical alignment beats the grid. Vocabulary without judgment gives higher-resolution slop.
- @GargeyaS ([link](https://x.com/GargeyaS/status/2129648555665306030)): caveat: a smaller, cohesive list that expresses intent may work better than piling on detail; plain words also work if you know what you are imagining.

## Media

Images are embedded from their original URLs. They could not be saved into media/ in this repo because the GitHub tool available to this job only pushes text files.

![@OscarMasse_ ranking of 31 UI terms by leverage on a coding agent](https://pbs.twimg.com/media/HY5MOeQWUAAWYnJ.jpg)  
Original URL: https://pbs.twimg.com/media/HY5MOeQWUAAWYnJ.jpg

The original post has no media. A reply from @AuroraVolt with a rearranged version of the list ([link](https://x.com/AuroraVolt/status/2129598023001100406)) was not read.

## Extracted Tip / Why Useful

Agents build generic UI when you only describe a vibe ("make it nicer"). Name the specific design property you want, and the agent has something concrete to build and you have something to check.
- Start with the high-leverage terms agents skip unless asked: error, empty, loading and overflow states, layout shift, reduced motion, focus management and visible focus rings, semantic colour tokens, real input labels, keyboard navigation, text expansion, and not using colour as the only signal.
- Pin the names to numbers and code: define spacing, type, radius and colour scales as design tokens or CSS custom properties, list the allowed values (for example spacing 4/8/12/16/24), and reference them from AGENTS.md or CLAUDE.md so every session uses the same vocabulary.
- Use concrete rules where they exist, such as concentric radii (inner = outer minus padding) and 44pt touch targets.
- Treat psychology "laws" (Miller's, Hick's, Zeigarnik, F-pattern, above the fold) as background, not prompt instructions; one reply found naming them makes agent output worse.

**Caveats:**
- The words are not a checklist. Asking for everything at once produces decorated slop; pick the few properties that matter for the screen and say when a rule should bend.
- The ranking is one person's judgment shared in a reply, not a measured benchmark.

## Topics

- Prompt Engineering
- Coding Agents
- UI Design
- Accessibility
- Design Systems
