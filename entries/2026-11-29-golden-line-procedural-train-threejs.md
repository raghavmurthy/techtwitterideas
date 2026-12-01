# An endless cinematic train ride in three.js, made entirely in code by Claude Sonnet Next

**X post:** https://x.com/prasenx/status/2127035541594296533  
**Author:** Prasenjit (@prasenx) · posted 2026-11-29 (UTC) · 2,268 likes, 153 replies  
**Source:** the post, the author's replies, and his two linked repos (https://github.com/StarKnightt/golden-line and https://github.com/StarKnightt/world-taste)

## What it is
The author says Claude Code routed him to a "Sonnet Next" model and he asked it for an endless cinematic train ride in three.js. The result, **golden-line**, is described in its repo as an endless steam train ride from golden hour to dusk, running in the browser on three.js with WebGPU, with "everything made in code": no images and no 3D models. A live demo is at https://starknightt.github.io/golden-line and the code is open source.

In replies he says the run took about 8 hours overnight, the prompt was detailed, and Blender never opened. He also used his own agent skill, **world-taste**, which its repo describes as giving a coding agent "taste for 3D worlds": art direction, real references and a browser check for three.js builds. On how he knew it was the routed model, he says the tell is per-turn effort: the routed model picks its own effort level each turn.

## Thread highlights
> **@prasenx:** got routed to sonnet next in claude code and asked it for an endless cinematic train ride in three.js. no images. no 3d models. all code

> **@prasenx:** i know man its hard to believe but blender didn't even open once

> **@prasenx:** took about 8 hours overnight. yeah the prompt was detailed and you can see the code in my reply above. and yes it used my world-taste skill

> **@prasenx:** the tell is per-turn effort: routed model picks its own effort each turn, mine reported 15 at xhigh

> **@ChenBuildsAI:** Endless and all code is a nice constraint. How long before it repeats itself or drifts — minutes, or does it actually hold? That runtime is the real test.

> **@aabyzov:** Did Claude Code tell you it routed you to Sonnet, or did you only notice later? I'd want to know which model wrote which part before trusting the diff.

## Implications
- **Procedural scenes need no asset pipeline:** a fully code-generated environment ships as a tiny download, which is the ultimate form of asset compression for web and mobile builds.
- **Taste can be packaged as a skill:** a skill with art direction, references and a visual browser check is a reusable way to raise agent output quality for 3D scenes, and the same idea applies to Unity scene setup.
- **Long unattended runs are viable for visual work** when the agent can check its own output in a browser.
- **Experiment:** give an agent an overnight brief for a looping procedural backdrop (sky gradient, terrain strips, simple instanced props, camera path) with a screenshot-based self-check, then compare its file size and frame rate with an equivalent scene built from imported low-poly assets.

## Tags
`threejs` `webgpu` `procedural` `claude-code` `skills` `agent-workflow` `3d` `compression` `game-dev`
