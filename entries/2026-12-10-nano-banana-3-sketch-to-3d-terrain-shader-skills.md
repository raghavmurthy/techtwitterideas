# From a sketch to an explorable 3D terrain scene with Nano Banana 3, a terrain pipeline and shader skills

**X post:** https://x.com/gokayfem/status/2131008522548908462  
**Author:** gokaygokay (@gokayfem), creative engineer at fal per his X bio · posted 2026-12-10 (UTC) · 2,092 likes, 26 replies  
**Source:** the post, the earlier post it quotes (https://x.com/gokayfem/status/2130994905119891955), the live demo (https://gokayfem.github.io/tidal-marsh/), and replies

## What it is
The post argues that Google's Nano Banana 3 image model already behaves like a world model but is stuck in 2D, and shows one way to lift its output into 3D. In the quoted post the author describes the workflow: a scene that started as a sketch was turned into a Nano Banana 3 image, then into 3D terrain using the TerraBanana pipeline by @xikhar, and finally given a look by handing Gemini Neon the author's own shader skills (a set of agent skills for writing shaders). The author says the whole thing took 10 minutes and published the result as an explorable browser demo. A follow-up post in the thread links the shader skills and the TerraBanana pipeline.

Replies include another builder who used the author's guide to push Neon and Nano Banana 3 further, a question about how much the heightmap needed cleaning up, and a caution that image-derived 3D looks good on a turntable but still falls short when a rigged or low-poly game mesh is needed.

## Thread highlights
> **@gokayfem:** Nano Banana 3 is a World Model but it is stuck in 2D

> **@gokayfem:** This whole scene started as a sketch. I used @xikhar’s TerraBanana pipeline to turn a Nano Banana 3 image into 3D terrain. Then I gave Gemini Neon my shader-skills. The whole thing took 10 minutes

> **@xikhar:** This is insanely good. Shader skills are so flexible.

> **@arbzdi:** the depth it already understands is wild. the hard part is still the back side + topology tho. a splat looks great on a turntable but the second you need a rig or a 6k tri game asset you're back to needing a real mesh.

> **@DaemonDemian:** Sketch to image to 3D terrain is such a clean pipeline. The sketch keeps your intent and the models just fill in the world. How much cleanup did the heightmap need before it felt right?

## Implications
- **Terrain is the easy win for image-to-3D:** a heightfield has no back side or topology problem, so image-model output maps well onto terrain even where full object reconstruction still fails.
- **Look-dev as a skill:** packaging shader know-how as agent skills means a general model can restyle a scene in minutes; the same idea applies to Unity shader graphs or Blender material node setups.
- **Mind the asset budget:** for game use, generated terrain still needs decimation, LODs and texture compression before it ships on mobile.
- **Experiment:** sketch a 1 km map top-down, generate a Nano Banana 3 image from it, derive a 16-bit heightmap, import it into Unity Terrain and Blender (displacement plus decimate), and compare triangle count, texture memory and time spent against a hand-sculpted version of the same map.

## Tags
`3d` `terrain` `nano-banana` `gemini` `shaders` `skills` `game-dev` `asset-pipeline` `compression`
