# 16 open-source repos for making agent-built videos look less like AI

**X post:** https://x.com/0xCarrera/status/2128860499328618820  
**Author:** Carrera (@0xCarrera) · posted 2026-12-04 (UTC) · 2,095 likes, 48 replies  
**Source:** the post, its linked repos and replies

## What it is
A curated list of 16 GitHub repos the author says made his videos stop looking AI-made, aimed at people driving video work through coding agents. He frames it as a pipeline: scene, cutout, effects, polish, MP4. The list, with his one-line descriptions paraphrased:

- **Scene and 3D:** HyperFrames (HTML scenes exported as video, https://github.com/heygen-com/hyperframes), Remotion (videos written as React code, https://github.com/remotion-dev/remotion), Blender MCP (an agent sets up the 3D scene in Blender, https://github.com/ahujasid/mcp-for-blender), Three.js (real-time 3D in the browser, https://github.com/mrdoob/three.js), Lottie (After Effects animations on the web, https://github.com/airbnb/lottie-web).
- **Cutout and cleanup:** rembg (background removal, https://github.com/danielgatis/rembg), Real-ESRGAN (upscaling low-res frames, https://github.com/xinntao/Real-ESRGAN).
- **Effects:** EffectCraft (a free VFX toolkit, https://github.com/storytold/effectcraft), ComfyUI (node graphs for image and video models, https://github.com/Comfy-Org/ComfyUI).
- **Design and taste skills for agents:** Meng To's Skills (https://github.com/MengTo/Skills), unslop (https://github.com/heydamir/unslop), Remotion's official agent skills (https://github.com/remotion-dev/skills), Impeccable (flags visual issues, https://github.com/pbakaus/impeccable), Taste Skill (https://github.com/Leonxlnx/taste-skill), Hallmark (removes common AI giveaways, https://github.com/Nutlope/hallmark).
- **Export:** FFmpeg (https://github.com/FFmpeg/FFmpeg).

The descriptions are the author's; his claim that the results can't be told apart from non-AI video isn't tested in the thread.

## Thread highlights
> **@KongBTC:** remotion is a solid pick

> **@DeNorthmeN:** Look like expensive video, but I'm afraid not the music.

> **@onielabent1:** just stumbled on hyperframes and remotion too, wild how much this changes the export game.

## Implications
- **Trailers and store videos can be code:** Remotion or HyperFrames scenes plus FFmpeg give versioned, re-renderable promo videos that an agent can edit, instead of one-off editor projects.
- **Blender MCP plus rembg and Real-ESRGAN** cover a lot of the asset side of a small-team trailer: staged 3D shots, clean cutouts and upscaled frames.
- **Taste skills are a recurring pattern** (see also the unslop and taste entries in this repo): small rule files that push agent output away from generic defaults.
- **Experiment:** have an agent build a 15-second app-store preview as a Remotion project using captured gameplay clips, with a Blender MCP-staged hero shot of one low-poly model, then render it with FFmpeg at store resolutions and compare effort and file size with a hand-edited version.

## Tags
`video` `motion-graphics` `remotion` `blender` `mcp` `threejs` `skills` `open-source` `asset-pipeline` `marketing`
