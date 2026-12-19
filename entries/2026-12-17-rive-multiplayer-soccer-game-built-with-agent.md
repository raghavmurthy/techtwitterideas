# A multiplayer 4v4 arcade soccer game built in Rive with the Rive CLI and Astra 6.3

**X post:** https://x.com/guidorosso/status/2133612583173423566  
**Author:** Guido Rosso (@guidorosso), founder of Rive, per his X bio · posted 2026-12-17 (UTC) · 5,142 likes, 189 replies  
**Source:** the post, the author's thread and replies

## What it is
Guido Rosso shared a Rive multiplayer game inspired by his daughter's after-school soccer, and pitched Rive as a way to build games with an agent. He describes Rive's open-source C++ engine as running with native performance on the web, mobile apps, consoles and computers.

His thread gives a playable web test link and a starting prompt for agents: install the Rive CLI and build a 4v4 arcade soccer game in a sunlit 3D park with toon-shaded kids, a dynamic sideline camera, snappy passes, bicycle kicks, slow-motion celebrations, anime-style VFX and day/night lighting. He adds that the game uses Rive's procedural audio. In replies he says it was made with Astra 6.3 and Rive, that Rive combines 3D with animated 2D vector graphics, and that the game is "100% Rive".

He is clear that it was not one prompt. He says he made it entirely with the Rive CLI and Astra 6.3 by creative-directing it with prompts over time, with lots of creative direction and iteration, "same as if you were doing the creative process by hand". The shared prompt is a starting point. After launch he added camera angle options, customizable controls and a settings screen. The game is planned for Rive Realm, which he says will run everywhere including consoles, once Rive's multiplayer cloud feature launches, with remix enabled.

## Thread highlights
> **@guidorosso:** Want to build one? Tell your agent: "install the Rive CLI from https://rive.app/cli and build a 4v4 arcade soccer game in a sunlit 3D park with toon-shaded kids, a dynamic sideline camera, snappy passes, bicycle kicks, slow-mo celebrations, explosive anime VFX, and day/night lighting."

> **@guidorosso:** Oh and it's all using Rive's procedural audio!

> **@guidorosso:** Go try the link, it's definitely real! Don't think I said it was 1 prompt, sorry if I gave you that impression. The example in my thread is a starting point. I made this entirely with the Rive CLI and Astra 6.3 by creative directing it with prompts.

> **@Sunbash:** Tried the exact prompt you shared. Procedural audio was great. But styling was nothing like what you posted. Why is that?

> **@primalImaginat1:** I loved the game. It is really smooth and the controls are really easy to use. A small improvement. Can you put a limit to the number of consecutive dashes, I can keep using dash to speed run through the field and hit a goal.

## Implications
- **General 3D and game dev:** a vector-and-3D runtime that targets web, mobile and consoles from one project is attractive for small multiplayer arcade games.
- **Agent workflows:** the result came from sustained creative direction, not a single prompt; expect to steer style, camera and game feel over many iterations, and to playtest for exploits such as unlimited dashes.
- **Blender and Unity:** Rive is a different toolchain from Unity or Godot; its appeal here is the runtime reach and procedural audio rather than asset pipelines.
- **Audio:** procedural audio generated in the engine avoids shipping sound files and can react to gameplay.
- **Experiment:** give an agent the shared starting prompt, then spend a fixed number of directed iterations on style and controls, and compare the result with the published game on look, camera and input feel.

## Tags
`rive` `game-dev` `multiplayer` `agents` `procedural-audio` `3d` `cli`
