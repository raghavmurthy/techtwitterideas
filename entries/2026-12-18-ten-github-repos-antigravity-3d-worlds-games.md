# Ten GitHub repos for building 3D worlds and playable games with Antigravity, Nano Banana 3 and Gemini

**X post:** https://x.com/de1lymoon/status/2134032635340976547  
**Author:** Alex (@de1lymoon), "Building AI agents in public", per the X bio · posted 2026-12-18 (UTC) · 814 likes, 9 replies  
**Source:** the post and replies in the thread

## What it is
A list of ten GitHub repositories, claimed to total 247k combined stars, pitched as turning Google's Antigravity agent environment into a 3D world builder when combined with Nano Banana 3 and Gemini 4 Neon. The list, as grouped by the author:

- **Agents:** antigravity-awesome-skills (3,800+ agent skills, including three.js and game dev), skills (official agent skills for Google products), antigravity-kit (rules, skills and agents built for Antigravity), and gemini-skills (skills for the Gemini API and SDK).
- **3D and games:** three.js, threejs-game-skills (skills for playable three.js games, from gameplay to UI and QA), image-blaster (one image turned into an explorable 3D world with meshes and sound), and model-viewer (3D models on a site and in AR).
- **Nano Banana:** nano-banana-pro-prompts (10,000+ prompts with previews in 16 languages) and cc-skills-nanobananapro (skills for Nano Banana apps and three.js scenes).

His suggested start is to open Antigravity, give it the awesome-skills, threejs-game-skills and image-blaster repos, generate visual references with Nano Banana 3, and have Gemini turn them into a playable experience. The repo links are shortened links in the post. The replies are mostly brief praise and contain no technical detail.

## Thread highlights
> **@de1lymoon:** generate your visual references with Nano Banana 3, ask Gemini to turn them into a playable experience

> **@Baizhou_AI:** Nano Banana 3 在这里最值钱的用法是当「资产 / 贴图工厂」，three.js 管场景和交互，风格一致性靠一套固定提示词锁死。10 个里只先装一个，你推荐哪个？

> **@bynexora26:** Combining agentic workflows with real 3D/interactive repos is where things get interesting—most people still stop at static landing pages.

## Implications
- **General 3D and game dev:** the useful split is between agent skill packs and the 3D building blocks (three.js, model-viewer, image-blaster); the skill packs mostly teach an agent how to use the building blocks.
- **Blender and Unity:** these repos target browser 3D; engine pipelines would still need export and import steps.
- **Agent workflows:** installing many skill packs at once can bloat context; start with the one or two that match the task. A reply suggests using Nano Banana as an asset and texture factory with a fixed prompt style for consistency.
- **Verification:** star counts and descriptions are the author's claims; check each repo's licence and maintenance before adopting it.
- **Experiment:** give an agent threejs-game-skills plus one Nano Banana 3 reference image, ask for a small playable browser scene, and check controls, UI and frame rate on mobile.

## Tags
`antigravity` `gemini` `nano-banana` `threejs` `skills` `game-dev` `3d` `resources`
