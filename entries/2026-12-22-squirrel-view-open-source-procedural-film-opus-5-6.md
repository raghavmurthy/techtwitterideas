# Squirrel View: an open-source, fully procedural 30-second film made from Python and Blender Cycles with Opus 5.6

**X post:** https://x.com/DanielZambrini/status/2135395558596493812  
**Author:** Daniel Zambrini (@DanielZambrini) · posted 2026-12-22 (UTC) · 1,645 likes, 62 replies  
**Source:** the post, the author's repo link in the thread, the quoted earlier post, the author's replies, replies in the thread, and the public GitHub repository

## What it is
Daniel Zambrini says the best compliment is when people do not believe a photorealistic video was made 100% in code, and announces that the project is open source, with the repository linked in the thread: https://github.com/Zambrini/squirrel-view-opus-5-6 (MIT license, Python).

The quoted earlier post describes the film as a new version of "The world through the eyes of a Squirrel", made by Opus 5.6 from a single prompt, with no AI video generation, no downloaded 3D assets, no photographs and no prerecorded audio, in 2,479 lines of Python across 28 scripts. It lists a procedurally generated forest with leaf veins, bark, moss and mushrooms; articulated squirrel paws with fur strands and claws; a first-person camera simulating eyesight, blinking, focus and head movement; Cycles path-traced lighting; post-processing with temporal denoising, light shafts and atmospheric particles; and birdsong, footsteps and rustling leaves synthesised mathematically. It says the run took 10 hours and 40 minutes at MAX effort.

The repository README describes a 30-second, 1920×1080, 30 fps film of an oak wood seen through a red squirrel's eyes, built in steps: Python/NumPy scripts generate meshes, hair curves and textures; a performance script bakes the squirrel's eye path, gaze, focus, eyelids, footfalls and the acorn; Cycles renders from the eye with a 100° fisheye lens, depth of field, motion blur and a physical sky; a post step denoises along the known camera path and adds light shafts, dust, glare, eyelids, tone curve and grain; and an audio script synthesises sound from the same baked performance so footfalls land on their frames. It reports about 16 seconds a frame on an M3 Pro, roughly 4 hours in all, and notes that Cycles sometimes drew the limbs as black shapes in long runs, so rendering is split into batches and checked.

In replies the author says the run was local on an RTX 3070 with 8 GB, estimates about $213 in API-equivalent cost, and says a browser squirrel game is planned. The author also compares a separate hummingbird head-to-head: Opus 5.6 took 6h 21m (about $31.66 estimated API cost) in Blender Cycles versus 19 minutes (about $5.19) on Metal for Astra 6.3. Some replies call the video fake or the squirrel's motion mechanical; one reply rebuilt the motion after studying real squirrel behaviour.

## Thread highlights
> **@DanielZambrini:** So I am open sourcing it, enjoy!

> **@DanielZambrini:** having an editable 3D world instead of locked video pixels changes everything

> **@DanielZambrini:** No I ran it locally in a RTX3070 with only 8GB (Maybe that is why it took so long)

> **@naundob:** I really love the look, but the squirrel felt a bit mechanical to me. So the idea was to look at how real squirrels move first, then have Claude rebuild the motion in code.

## Implications
- **General 3D and game dev:** a fully procedural pipeline keeps every asset, camera and sound editable, unlike generated video pixels.
- **Blender:** the split into asset generation, performance baking, Cycles rendering, post and audio shows a scriptable film pipeline agents can extend.
- **Agent workflows:** long autonomous runs can produce a complete project, but cost and time estimates vary with hardware and model.
- **Unity:** the planned browser game suggests reusing procedural assets in real time, which would need lighter rendering than path tracing.
- **Experiment:** rebuild the repository locally, time each pipeline stage, and change one parameter, such as the lens angle or leaf density, to see how easily the film can be varied.

## Tags
`blender` `cycles` `procedural` `python` `opus` `open-source` `3d` `animation` `audio` `rendering`
