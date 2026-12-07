# 57 product and UX terms to use when asking an agent to build an interface

**X post:** https://x.com/chenchengpro/status/2128692083011789077  
**Author:** 陈成 (@chenchengpro), who works on engineering at Qoder and created umijs, dvajs and mako, per his X bio · posted 2026-12-04 (UTC) · 1,060 likes, 14 replies  
**Source:** the post, the author's follow-up linking a repo (https://github.com/sorrycc/product-words), and replies

## What it is
Another list prompted by @poteto's "learn new words" post, this one for product and interface work. The author groups 57 terms into: responsiveness and perceived speed (perceived latency, Doherty threshold, optimistic UI, skeleton screens, stale-while-revalidate, prefetch on intent, "animate the result, not the wait"); motion (frequency-gated motion, ease-out vs ease-in, interruptible animation, spatial continuity, reduced motion, hitstop/juice); information and navigation (progressive disclosure, information scent, Hick's, Fitts's and Jakob's laws, empty states, command palettes); error tolerance and trust (undo over confirm, poka-yoke, complete state coverage, idempotency, autosave, local-first); visual stability (layout shift, design tokens, optical alignment, concentric radius, tabular numerals); copy (microcopy, verb-first labels, one verb per action); and product judgment (time to value, pit of success, sensible defaults, escape hatch, paper cuts, friction log, peak-end rule, dogfooding). A bonus section lists system terms that leak into the UI: race conditions, debounce/throttle, tail latency, cold start, backpressure and eventual consistency. The follow-up post links a repo collecting the words.

## Thread highlights
> **@JesseGilbert:** interruptible animation is the one on that list i'd underline twice. if it can't be interrupted it feels dead the second someone taps twice, springs + state machines are how you actually ship that

> **@BiosRiosz:** Two of these are one feature seen from two ends: optimistic UI and idempotency. The screen shows the tap as done right away, so a retry or a double tap has to land as one write, or the screen and the database quietly disagree.

> **@tarussiekx:** Perceived speed is the part I lean on most.

> **@flowersengg:** stale-while-revalidate began as an HTTP cache directive in RFC 5861 (2010)

## Implications
- **Game menus and app shells benefit from the same words:** skeleton screens, optimistic UI, undo over confirm and empty states apply to settings, stores and session screens in a mobile game as much as to web apps.
- **Pair each UI term with its systems twin:** optimistic UI needs idempotent writes; interruptible animation needs a state machine. Asking an agent for both halves avoids a nice-looking but fragile screen.
- **Experiment:** give an agent one existing Unity UI screen and ask it to apply four named terms (skeleton screen, interruptible animation, reduced-motion setting, verb-first labels), then record before-and-after captures and test double-taps and mid-transition taps on device.

## Tags
`ui` `ux` `design` `prompting` `vocabulary` `motion` `performance` `mobile` `game-ui`
