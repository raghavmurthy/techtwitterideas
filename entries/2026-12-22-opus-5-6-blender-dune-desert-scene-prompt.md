# Opus 5.6 in Blender through MCP: a first-prompt versus final-prompt Dune-style desert scene, with the final prompt

**X post:** https://x.com/semichenkko/status/2135450436022817118  
**Author:** Semichenko (@semichenkko), "professional ai model referee", per the X bio · posted 2026-12-22 (UTC) · 3,242 likes, 69 replies  
**Source:** the post, the author's follow-up with the prompt, the author's replies, and replies in the thread

## What it is
Semichenko compares two Blender scenes made with Opus 5.6 through MCP and argues that weak prompts, not the model, are why results look like simple games rather than AAA scenes. The post says the trick is to specify procedural sand materials, volumetric lighting, cloth simulations and cinematic camera movement, and presents the first prompt's result against the final prompt's.

The author's follow-up gives the final prompt. It asks for a photorealistic AAA third-person desert exploration scene in Blender using Python and Cycles, inspired by Dune. A lone desert traveler in a survival suit, mechanical backpack and weathered cape crosses enormous dunes against strong wind. It asks for motion capture, inverse kinematics, natural weight transfer, simulated cloth, dynamic footprints and wind-driven sand, and for detailed terrain with procedural displacement, sand ripples, rocks, buried machinery, a crashed spacecraft and ancient architecture in atmospheric dust. Lighting calls for golden-hour backlighting, long shadows, volumetric scattering, heat distortion and PBR materials, with a smooth over-the-shoulder camera with subtle inertia. Render settings are Cycles at 2560×1440 and 60 FPS with AgX, adaptive sampling, high-resolution textures and denoising, no HUD or text, and a request to inspect test renders and improve details iteratively. In a reply the author says the scene used Opus with Blender Cycles.

Replies are mixed. Some credit the jump to naming visual systems rather than asking for a Dune-like scene, and one points to distant dust as the detail that gives the final version scale. Others mock the hype, ask how many prompts and how much time it took, or ask what the gameplay looks like. The number of iterations is not stated.

## Thread highlights
> **@semichenkko:** the trick is to specify procedural sand materials, volumetric lighting, cloth simulations and cinematic camera movement

> **@RixFenix:** The jump comes from specifying the visual systems, not just asking for a Dune-like scene. Great prompt discipline

> **@nicravesh:** that cape got the biggest glow up / how many prompts in between?

> **@CordasFilip:** Man you have to love AI bros he really thinks saying make it AAA make no mistakes makes him an expert AI bro amazing 🤣

## Implications
- **General 3D and game dev:** the final prompt reads like a short art and tech brief: subject, environment, materials, lighting, camera, render settings and exclusions.
- **Blender:** naming Python, Cycles, procedural materials and cloth simulation points the agent at Blender's own systems.
- **Agent workflows:** asking the model to inspect test renders and iterate builds a review loop into the brief.
- **Evidence limits:** a single before-and-after without the intermediate steps or prompt count.
- **Experiment:** run one desert scene from a one-line prompt and once from a brief that names materials, lighting, camera and render settings, and compare frames and the number of fixes needed.

## Tags
`blender` `opus` `mcp` `prompting` `3d` `rendering` `pbr` `game-dev` `cycles`
