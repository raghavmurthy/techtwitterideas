# From a cheap mobile-game look to Ghost of Tsushima vibes: an Opus 5.6 prompt for a AAA-style samurai scene

**X post:** https://x.com/semichenkko/status/2135860304667930762  
**Author:** Semichenko (@semichenkko), "professional ai model referee", per the X bio · posted 2026-12-23 (UTC) · 943 likes, 35 replies  
**Source:** the post, the author's follow-up with the prompt, the author's replies, and replies in the thread

## What it is
Another first-prompt versus final-prompt comparison from Semichenko. The post says one weak prompt almost convinced the author that Opus 5.6 was useless for AAA game development, and that rewriting it moved the result from a cheap mobile-game look to Ghost of Tsushima vibes.

The author's follow-up gives the rewritten prompt. It asks to connect Blender through MCP and turn the scene into an ultra-realistic AAA third-person samurai game inspired by Ghost of Tsushima, prioritising visual fidelity. It asks to replace primitive geometry with detailed assets and to use 4K to 8K scanned PBR materials from Poly Haven, with micro-displacement, ambient occlusion, edge wear, dirt, moss and wet reflections. The setting is a deserted feudal Japanese village with weathered timber, dense vegetation, stone paths, torii gates and paper lanterns, plus volumetric fog, rain, puddle ripples, wind-reactive foliage and falling maple leaves. It asks for a detailed rigged samurai with cloth simulation, natural locomotion and foot IK, and a smooth 35mm over-the-shoulder camera with subtle inertia. Render settings listed are Cycles, 256 samples, adaptive sampling, OIDN, AgX, cinematic grading, indirect lighting, contact shadows, subtle motion blur, 1440p and 60 FPS. It ends by asking for test frames, critique of unrealistic details and iterative refinement, and names failure modes to remove: flat lighting, repetitive textures, plastic materials and procedural-looking geometry.

In replies the author says Tsushima set the art direction but specific materials and lighting made it convincing, and that "make it AAA" is a goal, not an instruction. The author also says many iterations are needed. Replies include a playable top-down samurai slasher built with Claude, and questions about game length, mechanics and story.

## Thread highlights
> **@semichenkko:** tsushima set the art direction, but specific materials and lighting made it convincing. "make it AAA" is a goal, not an instruction

> **@semichenkko:** You need to do a lot of iterations and everything will work out

> **@Doom_Szobo:** So how long is the game? What are the mechanics? What is the story?

## Implications
- **General 3D and game dev:** a named art reference sets direction, while material, lighting and render specifications make the result convincing.
- **Blender:** scanned PBR libraries, displacement, volumetrics and denoising are concrete levers an agent can act on.
- **Agent workflows:** listing failure modes to eliminate gives the critique step specific targets.
- **Scope:** the posts show scenes and camera views; replies ask about gameplay, which is not shown.
- **Experiment:** compare a prompt that only names a reference game with one that also lists materials, lighting, camera and failure modes, scoring frames on a short checklist.

## Tags
`blender` `opus` `mcp` `prompting` `3d` `rendering` `pbr` `game-dev` `art-direction`
