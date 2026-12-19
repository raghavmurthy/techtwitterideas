# Comfy Tatami: open-weight, commercially usable PBR material estimation from one texture image

**X post:** https://x.com/alexisrolland/status/2133307244985147838  
**Author:** Alexis Rolland (@alexisrolland), Product at ComfyUI, former Director at Ubisoft La Forge, per his X bio · posted 2026-12-16 (UTC) · 2,076 likes, 34 replies  
**Source:** the post, the author's replies, and the Comfy blog post (https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material)

## What it is
Comfy Tatami is an open-weight model that takes one flat texture image and returns five PBR maps: base color (lighting and shadows removed), normal (DirectX convention, Y up), height, roughness and ambient occlusion. It is released under Apache 2.0, so it is free for commercial use, and runs in ComfyUI. The author calls it the first open-weight model fine-tuned fully in-house at Comfy.

The blog post explains the gap it fills. CHORD from Ubisoft La Forge has open weights but a research-only license and works at 1K. Patina from fal is stronger but hosted only, with no downloadable weights. Marigold V2 is Apache 2.0 but was trained on in-the-wild photos and does worse on flat, top-down material textures. Tatami is five LoRAs, one per map, fine-tuned from Marigold V2 LoRAs on Qwen-Image-Edit-2509, trained on 3,543 Quixel Megascans materials and 2,869 MatSynth materials rendered top-down in Blender at 2048px. It became possible after Epic made Megascans free on November 5 and allowed the assets to be used for AI training.

The release also adds seamless tiling nodes for about a dozen image models (Flux, Krea 2, Qwen Image, Z-Image and others), template workflows for image-to-material and text-to-material, and a Texture Generator app in Comfy Desktop. Because the maps are predicted from a tiling texture, they tile as well. The blog says the full prompt-to-material workflow runs in about 130 seconds on an RTX Spark.

Limitations: it does not predict metalness in this release. The author says it was trained on photorealistic materials and will likely underperform on stylized ones, that it targets offline asset creation rather than runtime use in games, and that non-tiling materials should work once the seamless tiling nodes are removed.

## Thread highlights
> **@alexisrolland:** Nano Banana 3 is not free, you cannot run it locally on your own hardware, it does not generate seamless tiling images, its normal map doesn't quite match its height map... having said that the quality of its images is remarkable so it has potential when mix and matching with Tatami.

> **@alexisrolland:** Yes, but you can also generate any image of a texture with an AI model and turn it into a PBR material.

> **@alexisrolland:** It's more designed for an offline assets creation pipeline than to be used at runtime in games

> **@alexisrolland:** It was trained with photorealistic material, so it will likely underperform with stylized material, I have not tried... let me know!

> **@JoshSeriesAI:** here's my existing engine's pipeline vs this model: hot take is that this is great, but not a quality upgrade of what i already have

## Implications
- **General 3D and game dev:** a photo of a real surface, or a generated texture, can become a full PBR set locally, without sending source material to a hosted service. That matters when client material cannot leave the studio.
- **Blender and Unity:** the five maps plug into standard Principled or Lit materials; metalness still has to be authored by hand or masked for metals.
- **Agent workflows:** the text-to-material workflow is scriptable, so an agent can propose material prompts, generate tileable sets and drop them into a scene, with a human checking seams and relit renders.
- **Model compression and local use:** the weights are rank-128 LoRAs on a 4-bit base, which keeps local runs feasible, but hardware needs are still real; one reply says the requirements are too high to run alongside the Unreal editor.
- **Experiment:** take three photos of surfaces (brick, wood, fabric), run each through Tatami and through an existing material pipeline, then compare the relit renders in Blender for seam visibility, normal and height agreement, and roughness plausibility.

## Tags
`pbr` `materials` `textures` `comfyui` `open-weights` `blender` `game-dev` `3d`
