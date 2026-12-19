# AnyWater: a free ocean system matched across Unreal Engine 5, Blender and three.js, surface and underwater

**X post:** https://x.com/apekshik/status/2133280457735467406  
**Author:** apek (@apekshik), creative at fal, previously at SpaceX, per his X bio · posted 2026-12-16 (UTC) · 1,168 likes, 44 replies  
**Source:** the post, the author's replies, and the GitHub repo (https://github.com/apekshik/anywater)

## What it is
AnyWater is a free, open-source ocean rendering project whose goal is visual parity for oceanic water across Unreal Engine 5, Blender and three.js, covering both the surface and the underwater view. The repo describes it as "one ocean, three renderers" and ships a film in which an orca passes under a breaking wave, shown in all three renderers.

The repository provides downloadable scenes: a three.js scene that opens from disk in desktop Chrome, a Blender 5.2 file and an Unreal Engine 5.8 project, plus the animated orca. Earlier wave studies include a live ocean with Harbor, Windsea and Squall presets, a 12-second dive through the moving surface, and a side-by-side comparison viewer for two renderers. The live browser ocean runs a four-cascade GPU simulation with a simpler analytic fallback. The README credits the browser ocean to the author's FPS project and to earlier open water shaders.

In replies the author says Unreal was hardest for spray, which kept looking like particles floating above the waves, and that matching the underwater surface to three.js was tricky in both Unreal and Blender. The hardest detail was getting small ripples riding on bigger swells to catch the light. For large scenes he suggests keeping high-detail water around the camera and using a cheaper mesh further out. There is no Unity version yet; he says there is no fundamental blocker and invites the community to port it.

## Thread highlights
> **@apekshik:** hmmmm i'd say Unreal for the spray. it kept looking like particles floating above the waves. also, getting the underwater surface to match three.js was tricky in both Unreal and Blender.

> **@apekshik:** wow i haven't tested at that scale yet. i'd suggest to keep high-detail water around the camera and use a cheaper mesh further out. squall has crest-driven spray already. i'd even layer Niagara for windblown mist if i could.

> **@apekshik:** no fundamental blocker. honestly i don't use unity that's why. you can point your agent at this repo and have it port to unity actually!

> **@mmkprospects:** heads up, worth doing a patent check first, the three wave layer is similar to a known patent

> **@TheRealZeRoY:** Any reason why you refer to @WillFaucherVFX 's EasyWaterScape on the Unreal section? Did you basically point an AI to replicate EWS looks into shaders?

## Implications
- **General 3D and game dev:** a shared reference ocean across tools helps keep a game's in-engine water, its trailers rendered in Blender and its web demos visually consistent.
- **Blender and Unity:** Blender and Unreal scenes are provided; Unity users would need a port, which the author thinks an agent could attempt.
- **Web games:** the three.js version runs without a build step, but the matched replay reads about 1 GB of recorded wave and spray data, so mobile budgets need checking.
- **Licensing:** the repo had no license listed on GitHub at the time of writing, and one reply raises a patent question about wave layers, so check terms before shipping it commercially.
- **Experiment:** open the comparison viewer, pick one preset, and measure frame time in the three.js build on a laptop and a phone; then try the author's advice of a high-detail patch near the camera and a cheaper mesh beyond it.

## Tags
`water` `ocean` `shaders` `unreal` `blender` `threejs` `game-dev` `open-source`
