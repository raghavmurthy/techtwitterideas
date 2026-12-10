# Nano Banana 3: image edits by object and layer, hex colours, fonts, transparent backgrounds and SVG output

**X post:** https://x.com/HitachiVisuals/status/2130366599458902369  
**Author:** Hitachi (@HitachiVisuals) · posted 2026-12-08 (UTC) · 7,239 likes, 69 replies  
**Source:** the post, the Google post it quotes (https://x.com/Google/status/2130348006130020494), Google's announcement (https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/), and replies

## What it is
A full-time thumbnail designer quotes Google's launch of Nano Banana 3 with the reaction that designers should pack up. Google describes it as its most precise image model yet, with controls for layers, objects, hex colours and fonts, plus better quality, consistency and steadier multi-turn edits.

Per Google's announcement: the model can isolate any object from a tap, doodle or prompt and edit it while the rest of the scene stays untouched; split a flat image into background, object and text layers and fill in what was hidden behind each; recolour by exact hex code and restyle text by naming a font; and produce transparent backgrounds for stickers, icons and cut-outs. Through the API and Google Flow it can output SVG files with live editable text and scene-aware effects such as shadows that shift and labels that wrap curved surfaces. Improvements cover multi-turn consistency, subject consistency across scenes, text rendering and translation inside images, native 1K and 2K output with upscaling to 4K and 8K, and style consistency from multiple reference images. It is available in the Gemini app, Google AI Studio and the Gemini API, Google Flow and business products, with features varying by product.

## Thread highlights
> **@Google:** Our best and most precise image model yet brings new controls for layers, objects, hex colors, fonts, and more.

> **@HitachiVisuals:** Designers, its time to pack up

> **@dimitriscreates:** I thought "designers were cooked" when the first Nano Banana model came out

> **@micetor:** what is relevant now and always will be is judgment and taste

## Implications
- **Layered, transparent output fits game pipelines:** separate layers and clean alpha make generated art usable as sprites, UI icons, card art and texture decals without manual masking.
- **SVG output is the bigger deal for UI:** editable vector text and shapes can be restyled and localised in code, and stay small on disk compared with stacks of PNGs.
- **Multi-reference style control helps asset sets:** keeping a style consistent across many images is the main blocker for using image models on a whole game's icon or card set.
- **Experiment:** generate a set of ten inventory icons for a game with a shared reference sheet and fixed hex palette, export them as transparent PNG and as SVG, import both into Unity, and compare visual consistency, total build size and how long it takes to recolour the set for a second theme.

## Tags
`image-generation` `nano-banana` `gemini` `svg` `layers` `game-ui` `asset-pipeline` `design` `compression`
