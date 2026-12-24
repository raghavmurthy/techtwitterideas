# A rendering-pipeline prompt for better-looking AI-built games: HDRI lighting, PBR materials, shadows and post-processing

**X post:** https://x.com/gognaa/status/2135435633418256684  
**Author:** Gogna (@gognaa), "Game Dev | AI | Jokes", per the X bio · posted 2026-12-22 (UTC) · 5,178 likes, 105 replies  
**Source:** the post, the author's replies, and replies in the thread

## What it is
Gogna shares a prompt meant for people struggling to make a good-looking game with ChatGPT, Claude or another AI. The prompt asks the AI to upgrade the whole rendering pipeline to AAA standards and lists specific techniques: HDRI-based image lighting, physically based materials with normal and roughness maps, realistic contact shadows, atmospheric depth, physically accurate reflections, cinematic tone mapping, subtle bloom, temporal anti-aliasing, velocity-based motion blur, and other relevant post-processing. It asks for these to be applied consistently across every object, to preserve gameplay, and to optimise for real-time performance. The post includes a video.

In replies, the author shares a link where the game can be played and says characters were left as they are for this v1, with cloth simulation and more dynamic, kinematic animations planned next.

Replies are mostly positive, including one person who says they tried the prompt. Some push back: one asks why not simply request a full post-processing stack with adjustable levels, and another says "AAA standards" and "real-time performance" should come with a specific engine and frame-rate target, otherwise the model may just pile on effects. Another reply asks for a similar prompt for optimising a game without lowering quality.

## Thread highlights
> **@gognaa:** Upgrade the entire rendering pipeline to AAA standards. Implement HDRI-based image lighting, physically based materials with normal and roughness maps, realistic contact shadows, atmospheric depth, physically accurate reflections, cinematic tone mapping, subtle bloom, temporal anti-aliasing, velocity-based motion blur, and any other relevant post processing techniques.

> **@gognaa:** I didnt feel the need to improve characters beyond this for this v1. I’ll attack cloth simulation and more dynamic, kinematic animations next.

> **@Libra826TH:** 但“AAA 标准”和“实时性能优化”最好还是给具体引擎和帧率目标，不然很容易只管堆特效。

## Implications
- **General 3D and game dev:** naming rendering techniques gives an agent a checklist that a vague request for better graphics does not.
- **Blender/Unity:** the listed items map to engine features such as environment lighting, PBR texture maps, contact shadows and post-processing stacks in Unity or similar engines.
- **Agent workflows:** adding the engine, target hardware and frame-rate budget makes "optimise for real-time performance" measurable.
- **Performance risk:** post-processing such as motion blur and temporal anti-aliasing can cost frame time on mobile.
- **Experiment:** apply the prompt to a simple browser game twice, once as written and once with an engine name and a frame-rate target, and compare visual quality and frame times on the same device.

## Tags
`game-dev` `rendering` `prompting` `pbr` `lighting` `post-processing` `indie-dev` `performance`
