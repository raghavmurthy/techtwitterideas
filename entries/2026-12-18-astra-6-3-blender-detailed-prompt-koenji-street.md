# Prompting Astra 6.3 in Blender: a first-prompt versus final-prompt comparison, with the full detailed prompt

**X post:** https://x.com/semichenkko/status/2134071807774802021  
**Author:** Semichenko (@semichenkko), "professional ai model referee", per the X bio · posted 2026-12-18 (UTC) · 1,851 likes, 27 replies  
**Source:** the post, the author's follow-up with the prompt, and replies in the thread

## What it is
Semichenko says people are waiting for Astra 6.4 while barely knowing how to use 6.3, and shows two Blender scenes both made by Astra 6.3: the first prompt's result at the bottom and the final prompt's at the top. He calls the graphics gap between them large and suggests prompts may need an upgrade more than the model does.

The follow-up post gives the prompt. It asks for a photorealistic first-person 3D walking simulator on a narrow Japanese street at night, inspired by Tokyo's Koenji district after rain, built with Blender Python (bpy) and Cycles, using detailed models and high-resolution PBR materials from Poly Haven. It lists scene contents (traditional storefronts, illuminated signs, overhead cables, air conditioners, parked bicycles, vending machines, a passing train), surface and weather detail (wet asphalt reflections, irregular puddles, cracks, leaves, raindrops), and lighting (cold fluorescent light against warm lanterns, subtle flicker, soft shadows, cinematic grading). It then scripts the interaction: walk through the street, approach a black cat by a bicycle that turns its head, then use a vending machine, inspect the can's aluminium and condensation, and open it with carbonation particles. It asks for natural camera movement, physics-based interactions and spatial audio, no visible hands or HUD, and photoreal AAA-quality graphics.

## Thread highlights
> **@semichenkko:** maybe your prompts need an upgrade, not your AI

> **@WhereItBreakss:** the habit that pays off most is telling it to render, look at the frame and fix what it sees before you reply.

> **@NoirConseil:** the top one is clean af. how many prompts did it take to get there? I asked Astra for a water cooled PC and it just forgot the water lol

> **@xQrenpl:** this is fake, it doesnt need better prompt to get better, its just better

## Implications
- **General 3D and game dev:** the detailed prompt specifies tools, asset sources, object inventory, materials, lighting, a sequence of actions and exclusions, which is closer to a scene brief than a one-line request.
- **Blender:** naming bpy, Cycles and a PBR library such as Poly Haven steers the agent toward editable, physically based scenes.
- **Agent workflows:** a reply suggests adding a render-and-inspect step, which complements a detailed brief; the number of iterations between first and final prompt is not stated.
- **Evidence limits:** the comparison is one author's before-and-after, and one reply disputes that the prompt caused the improvement.
- **Experiment:** give the same Blender scene request twice, once in one sentence and once as a structured brief covering assets, materials, lighting and actions, and compare renders and edit counts, repeating each twice.

## Tags
`blender` `astra` `prompting` `3d` `rendering` `pbr` `game-dev`
