# Same photo, same prompt: ChatGPT, Gemini and Claude asked to recreate a person in Blender

**X post:** https://x.com/Nonsolay/status/2132848817775182187  
**Author:** Nonso (@Nonsolay) · posted 2026-12-15 (UTC) · 7,845 likes, 422 replies  
**Source:** the post and replies in the thread

## What it is
Nonso gave ChatGPT, Gemini and Claude the same photo and the same prompt, asking each to recreate him in Blender, all on high effort, and posted the results side by side. His verdict is that Astra 6.3 is "miles clear". The post is an image comparison; no prompts, scripts, timings or mesh details are included, so it is an informal single-run comparison rather than a benchmark.

The replies are mixed. Some praise the format as a clean field test, while others question the result: one asks to see the wireframe of the 3D models rather than a render, one says Astra is an upgrade but "nowhere near what op shows", and one claims the comparison was rigged. A reply says the Astra run took 21 minutes and the Opus run 1 hour 50 minutes and looked worse, but that timing is a reply's claim, not the author's. Another reply argues the useful measure is consistency across repeated runs, not which result looks best once.

## Thread highlights
> **@Nonsolay:** I gave ChatGPT, Gemini and Claude the same photo and the exact same prompt to recreate me in Blender, all on high effort. Here's what they came back with. Astra 6.3 is miles clear.

> **@CyberPriest__:** Let me see your wire frame. Anyone can prompt out your result. I like your result I am trying to see the vertex lines on that clean look "opus was shit on the original" yours look clean so let me see what it did in the actual 3D SW

> **@imjcier:** Same photo, same prompt, three models is a clean field test. The interesting metric is not which looks best once, it is which one stays consistent across 3 runs — stability is the product.

> **@kurotesuta:** It is an upgrade from Astra 6, for sure, but it is nowhere near what op shows

## Implications
- **General 3D and game dev:** side-by-side prompts are easy to share but weak evidence unless the mesh, topology and repeat runs are shown.
- **Blender and Unity:** a good-looking render can hide bad topology, so check wireframes, poly count and UVs before using a generated likeness as a game asset.
- **Agent workflows:** when choosing a model to drive Blender, run the same task several times and score consistency, time and editability, not one showcase image.
- **Model comparison:** informal viral comparisons spread quickly; treat them as leads to reproduce, not results.
- **Experiment:** repeat the same photo-to-Blender task three times per model with a fixed prompt, save the .blend files, and compare wireframes, vertex counts and time per run.

## Tags
`blender` `benchmark` `model-comparison` `gpt` `claude` `gemini` `3d` `characters`
