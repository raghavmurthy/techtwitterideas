# OpenGame GCD: 2,300+ rigged and animated 3D characters, free for games, with a no-key MCP server, CLI and API

**X post:** https://x.com/0xRishi/status/2137546230096134358  
**Author:** Rishi (@0xRishi), co-founder of OpenGame, previously at ElevenLabs and Coinbase, per the X bio · posted 2026-12-28 (UTC) · 2,333 likes, 73 replies  
**Source:** the post, the author's thread, replies, the launch blog (https://opengame.io/blog/introducing-opengame-gcd), the repository (https://github.com/opengamehq/game-character-database) and its license (https://github.com/opengamehq/game-character-database/blob/main/LICENSE.md)

## What it is
Rishi Prasad, writing as @0xRishi, introduces the OpenGame Game Character Database (GCD), a library of original 3D characters for game creators and coding agents. The launch post says the library has more than 2,300 original 3D characters, already rigged and animated, with more than 160 animation presets, that characters can be saved to a library, and that the MCP server, CLI and API are free, with no account and no limits.

In the thread he adds that characters are tagged by persona type, art style, genre and body type, and that the library includes thousands of stand-alone T-pose and A-pose images from four angles. He says the poses were generated with fal, and the 3D models were made with Blender and Direct3D-V3, an open-source image-to-3D model, on rented Lambda GPUs. FBX and GLB files are included so the characters can move across game engines. A follow-up post links the site, the launch blog and the repository. He also posted a setup note telling agents to add the remote MCP server, which needs no API key, and to use it to find rigged, animated characters while building a game.

The launch blog, by Rishi Prasad, describes more than 2,300 original characters, rigged and ready to move, with 168 animations that play on every one of them. It says the hard step for a coding agent is often not writing the game but finding a character that fits, getting it rigged and making it move, and that the library is meant to make that step one sentence. The contents listed are characters such as knights, pilots, merchants, monsters and mechs, in styles from anime to photoreal; each model as GLB and FBX, with pictures from four sides in a T-pose and an A-pose; the Istra cast, one hero redrawn more than a hundred times so a game can share one look; animations covering walks, runs, dances, punches, kicks, sword work, spells, jumps and falls; and filters for art style, genre, role and body type.

The blog says three agent routes need no key: an MCP server at https://characters.opengame.io/mcp, an open JSON API at https://characters.opengame.io/v1, and an OpenGame CLI. It says three.js, Babylon.js, Blender and Godot open the GLB directly, Unity and Unreal take the FBX, and the skeleton is humanoid with Mixamo bone names, so existing animations can fit. A character can be downloaded with every animation in one file, or as the model alone. The repository description lists 2,375 original 3D characters.

The license, in force from December 26, 2026, lets a person, team or company use the characters and animations in games they make, including games they sell, for free and without credit, including changes and promotion. It does not allow redistributing the character files, even for free, or putting them in an asset pack, asset store, model library, plugin, template, starter kit, engine, dataset or another character database. A character inside a finished game is not treated as redistribution, as long as the game is what is being offered and not the files. Replies ask whether the same license covers a Blender animation for YouTube rather than a game, and whether a character can ship as a demo character inside a Unity tool. One reply points to mesh and texture problems, including a face on the side of a hood and clothing clipping.

## Thread highlights
> **@0xRishi:** All characters are tagged by persona type, art style, genre, and body type

> **@0xRishi:** The poses were generated with @fal, and the 3D models were created using Blender and Direct3D-V3 (open-source image-to-3D model) on rented Lambda GPUs. FBX and GLBs included, so characters can be used across game engines

> **@0xRishi:** You or your team can use all the characters in your own games, including games you sell! No credit needed.

> **@gaooofy:** That’s a sizable library for game agents to work with. Do the character assets export in standard formats with licensing info attached? That’d make it much easier to take them from a demo into a real project.

> **@sriramtwt:** Thanks for this Rishi, does the licence permits using the characters in blender for animated video for youtube? Not games. I can't find this information in the license.

> **@Melgibenius:** Face on the side of the hood, Hand texture fused the sleeve on to it. On the assassins creed rip off there is visible clipping for the clothes and there's a face on the pelvis?

## Implications
- **General 3D and game dev:** a large set of already rigged characters with shared animations shortens the step between a playable prototype and a hero that is more than a placeholder. The license allows use in games that are sold, but not redistribution of the files or bundling them into another asset library.
- **Blender/Unity:** GLB is the path named for Blender, Godot, three.js and Babylon.js; FBX is the path named for Unity and Unreal. Mixamo bone names are meant to let animations a project already has fit the skeleton. Quality still needs a look: one reply reports clipping and misplaced face textures.
- **Agent workflows:** the MCP server, API and CLI are described as open, with no key, so a coding agent can search by style, genre, role or body type and bring a rigged character into a project. The useful check is whether the agent also respects the no-redistribution rule when it packages assets.
- **Model compression:** not discussed. The models come from an image-to-3D pipeline, but no size or compression figures are given.
- **Experiment:** have an agent pick one character for a small scene through the MCP server, import the GLB in Blender and the FBX in Unity, play the same walk on both, and note mesh problems and whether the license text travels with the download.

## Tags
`game-dev` `3d` `characters` `3d-assets` `rigging` `animation` `mcp` `agents` `blender` `unity` `licensing`
