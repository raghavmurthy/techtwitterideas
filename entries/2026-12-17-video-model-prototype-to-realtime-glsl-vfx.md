# Prototype game VFX with a fast video model, then rebuild them as real-time GLSL effects with a coding agent

**X post:** https://x.com/kevin_t_ngo/status/2133664950212342063  
**Author:** Kevin Ngo (@kevin_t_ngo), creative engineer at fal, per his X bio · posted 2026-12-17 (UTC) · 1,980 likes, 48 replies  
**Source:** the post, an earlier post from the same author (https://x.com/kevin_t_ngo/status/2133594565752021034), replies, and the open-source repo (https://github.com/kevintngo/nightglass-afterstrike)

## What it is
Kevin Ngo describes a game VFX workflow in three steps: use Nano Banana 3 to generate keyframes for an effect, use Meta's Muse Video 2 to turn those images into videos, iterate until the look is right, then recreate the effect as a real-time, game-ready VFX with GPT-6.3 Astra. He uses Muse Video 2 because it is fast, about two minutes to make five animation clips, so he can review and iterate many times. He notes that fal gives him one API for trying new image and video models. The demo shows the Muse clip on the left and Astra's real-time GLSL on the right.

An earlier post the same day shows the same idea without the keyframe step: Muse Video 2 to prototype VFX quickly, then Astra 6.3 to recreate them as game-ready effects. In a reply there he says Muse made clips in about 31 seconds each, and that the point is to review and iterate before handing over to Astra. He open-sourced the result as Nightglass · Afterstrike: eleven characterless attacks for Three.js and WebGL 2, with editable GLSL, synthesized stereo sound and 90 timed hit markers, plus an offline viewer where an attack can be paused mid-strike and orbited. The repo notes that the Muse reference clips are separate from the repository.

## Thread highlights
> **@kevin_t_ngo:** i forgot to add that muse video was very good for this because it's fast - made the clips on 31 seconds each

> **@kevin_t_ngo:** yeah - the point for me is that muse made these vfx very quickly so i can review and iterate before handing over to astra

> **@oneoeh:** video model for fast lookdev, then rebuilding the actual shader and particles in engine is honestly the sanest split right now.

> **@L34342Lin:** The magma cube and manta ray splashes show the tradeoff best. Muse nails the smoke and water volume, while Astra swaps that for sharper particles that are easier to tune in-engine. Did you have to tweak the shader params by hand afterward?

> **@kruhliashov:** Using fast video gen as a visual spec for real-time GLSL is a smart loop. When Astra recreates the Muse clip in shader code, does it nail the timing curves and particle falloff on the first pass, or do you tune the uniforms by hand?

## Implications
- **General 3D and game dev:** a generated video works as a visual specification that the team can approve cheaply, while the shipped effect stays real-time, editable and tunable in engine.
- **Blender and Unity:** the same split works outside Three.js: approve a look with quick video iterations, then rebuild it with engine particles and shaders.
- **Agent workflows:** cheap, fast iterations belong early; expensive agent time goes to rebuilding an approved target, which reduces wasted runs.
- **Quality tradeoffs:** replies note that video models capture smoke and water volume better, while shader versions give sharper, more controllable particles, so matching timing curves and falloff may need manual tuning.
- **Experiment:** pick one effect, generate keyframes and three video variations, choose one, and have a coding agent rebuild it as a real-time shader; compare timing, color and particle count against the reference clip, frame by frame.

## Tags
`vfx` `shaders` `glsl` `threejs` `video-generation` `game-dev` `agent-workflow` `open-source`
