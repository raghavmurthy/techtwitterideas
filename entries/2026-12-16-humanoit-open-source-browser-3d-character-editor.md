# Humanoit: an open-source browser editor for sculpting, dressing, grooming and animating 3D humans

**X post:** https://x.com/azakhary/status/2133222828396724334  
**Author:** Avetis (@azakhary), 20+ years in game dev, per his X bio · posted 2026-12-16 (UTC) · 7,558 likes, 213 replies  
**Source:** the post, the author's replies, and the GitHub repo (https://github.com/azakhary/humanoit)

## What it is
Avetis open-sourced Humanoit, a browser-based 3D character editor, under the MIT license. The listed features are a human anatomy editor, cloth creation, fitting and simulation, hair grooming, voice-to-face animation, dynamic muscle squishing, teeth, feet and hands identity, detailed eye iris design, and agentic MCP support. It was built with GPT 6.3 Astra and three.js, with NVIDIA cloth simulation on Apple silicon.

The README positions it as three workflows in one tab: body and face controls in the spirit of MetaHuman Creator, strand grooming like Ornatrix, and pattern-based clothing like Marvelous Designer. A garment is drawn as 2D pattern panels, sewn and simulated, and the fit can be checked again after changing the character's proportions. It runs in desktop Chrome or Edge and needs the Humanoit Companion, a local helper that prepares character files and runs optional solvers. Export is to GLB and OBJ. An anime template exists for stylized characters.

In replies the author says the editor outputs a 3D mesh and textures that can be used in any engine, and that the editor's renderer is separate from the renderer a game will use. The cloth simulation comes from NVIDIA and is hooked to the human rig. Some fidelity is lost because the body has "no insides". The hands demo uses motion capture of finger movement, while the rest is rig animation. Stylized or low-poly looks need shader and material work on top, possibly with an LLM. A later reply says presets were added to the latest editor version.

## Thread highlights
> **@azakhary:** Well it's an editor it outputs 3d mesh and its textures. It can be used anywhere you want. Engine specificness is thing of the past. Just make a game and ask your llm to put it in there

> **@azakhary:** The renderer for the editor is not same renderer you will use in the game. this will pull all its tricks to render this one human. if you put it in game, you hook it to different renderer, and there it's as good as any engine will give you

> **@azakhary:** Well the cloth sim here comes from nvidia NeDO, which is also free, this thing just hooks it in properly to the human rig. I actually do need this, there is a lack of fidelity in some parts mostly because there are "no insides"

> **@jul1anosig:** I tried Explore Templates → Petite in Chrome. The editor immediately asked for access to Humanoit Companion. I'd put "Requires Companion" on that template card so first-time visitors know what they'll need before they click Open.

> **@oneoeh:** hair grooming and cloth sim straight in a browser tab without a 4gb install feels like cheating, curious how clean the mesh export is for ue5.

## Implications
- **General 3D and game dev:** an open character pipeline that covers body, face, hair and clothing in one place lowers the cost of making varied NPCs, if export quality holds up in the target engine.
- **Blender and Unity:** GLB and OBJ export means characters can be brought into Blender for cleanup or into Unity and Unreal, but rigging, LODs and game-ready hair still need checking.
- **Agent workflows:** MCP support means an agent could drive character creation from a description; the author's advice is to let an LLM handle export and stylization steps.
- **Setup cost:** the browser UI still depends on a local companion process and a sizeable first download, so it is not a pure web app.
- **Experiment:** build one character in Humanoit, export GLB, import it into Blender and then Unity, and record what survives: skeleton, blendshapes, hair, cloth and textures.

## Tags
`characters` `humans` `threejs` `cloth` `hair` `browser` `open-source` `mcp` `game-dev`
