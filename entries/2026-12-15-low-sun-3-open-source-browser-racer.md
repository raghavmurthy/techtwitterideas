# Low Sun 3.0: an open-source, Burnout-inspired browser racer built with a custom engine and GLSL

**X post:** https://x.com/OdinLovis/status/2132738320530919862  
**Author:** Lovis Odin (@OdinLovis), AI and technical artist, ComfyUI expert and ML creative engineer, per the X bio · posted 2026-12-15 (UTC) · 407 likes, 38 replies  
**Source:** the post, the author's replies and replies from others

## What it is
Low Sun 3.0 is a Burnout-inspired racing game that runs in a phone's browser. The author built it with a custom engine and "lots of GLSL", and says it was made with fal and Astra 6.3. The post links a playable build (https://low-sun-five.vercel.app/) and the source code (https://github.com/lovisdotio/low-sun). In a reply the author confirms the code is fully open source, and in another says that all the 3D assets, sound, music, images and interface were made with those tools. The post frames crashing the car as part of the fun, in the spirit of Burnout's crash mode.

Replies are mostly enthusiastic. One highlights slow-motion replays of impact moments, another recalls Burnout's crash mode, and one asks whether the steering feels the same on touch as on a keyboard. A developer who ships browser games to phones describes two frame-drop traps: one-shot hit particles causing garbage-collection spikes until they were pooled, and a 4 MB main-bundle cap in mini-game containers.

## Thread highlights
> **@OdinLovis:** A Burnout-inspired racer built with my own engine and lots of GLSL. Runs in your phone's browser.

> **@OdinLovis:** All the 3d assets , sound , music , image , interface..

> **@babylaz_life:** A racer that runs on a phone is an easy one to send to a friend / I would be curious whether you kept the same steering feel on touch as on a keyboard

> **@a1254766624:** Shipping browser games to phones taught us two frame-drop traps: one-shot hit particles caused GC spikes until we pooled them (and fixed a double-pop leak), and mini-game containers capped our main bundle at 4.00 MB.

## Implications
- **General 3D and game dev:** a phone-browser racer with a custom engine shows how far shader-heavy web games can go, and an open repository makes the techniques inspectable.
- **Blender/Unity:** assets generated with AI tools can feed a lightweight web engine, which is an alternative to exporting a Unity WebGL build for small arcade games.
- **Agent workflows:** building engine, shaders and assets with model help is a useful case study for agent-assisted game prototypes.
- **Model compression and cost:** mobile browsers are sensitive to bundle size and particle allocation, so asset and code budgets matter as much as visuals.
- **Experiment:** clone the repository, run it on a mid-range phone browser, record frame times during crashes, and check bundle size and whether impact particles are pooled.

## Tags
`browser-games` `game-dev` `glsl` `shaders` `webgl` `open-source` `mobile` `3d` `rendering` `gpt`
