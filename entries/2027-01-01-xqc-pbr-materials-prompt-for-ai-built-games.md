# Adding "PBR MATERIALS" to a prompt to make AI-built games look more alive

**X post:** https://x.com/xQc/status/2138920129639408064  
**Author:** xQc (@xQc), whose X bio says "PLAYER OF GAMES - Streamer of streams, player of games" · posted 2027-01-01 (UTC) · 8,231 likes, 232 replies  
**Source:** the post and replies in the thread

## What it is
xQc recommends adding the phrase "PBR MATERIALS" to prompts used when building games, and calls it the strongest addition currently in use for making those games look more alive. The post asks readers to compare the result side by side. It has no image or video, and the author did not continue the thread.

PBR means physically based rendering: surfaces such as wood, brick, fabric and metal are described so they respond to light differently. Replies treat the phrase as a rendering cue rather than a complete art direction. One reply says to add an environment map as well, because metal can look almost black when there is nothing to reflect. Another says PBR helps realism but can work against a flat visual style. Others suggest related cues such as ambient occlusion or parallax occlusion mapping, and one reply says learning what texture maps do is more useful than memorising phrases. Another reply says sending a first result back because it looks broken can matter as much as the material wording.

## Thread highlights
> **@xQc:** "PBR MATERIALS" is currently the most based prompt addition in my arsenal. By far the strongest spell in the book to make the games come alive. Try it in your next prompt and see the difference side by side

> **@hussainasgharsk:** add environment map after it, metal looks almost black with nothing to reflect

> **@xiaoli55101427:** PBR 确实管用，不过对扁平风格的项目反而会拖后腿。

> **@Martin_MIQ:** Your next best spell is going to be adding ambient occlusion

> **@Korventaja:** If you take a couple of minutes learning on what textures do what on 3d models, it all makes sense. No need to memorize magic words and you actually understand the visuals

> **@GFP_Games:** PBR is half of it. The other half is telling the AI its first try looks broken. Left: Claude's first ammo box for my game, with the lid floating in mid-air Right: same shot, after I sent it back

## Implications
- **General 3D and game dev:** a short material phrase can steer a generated scene toward surfaces that react to light, but it does not replace lighting, environment reflections, or a chosen art style.
- **Blender/Unity:** the same vocabulary maps to PBR texture sets and environment lighting in those tools, so a generated result can be checked against a real material and lighting setup.
- **Agent workflows:** a small list of rendering terms is useful, and the first output still needs a review instead of assuming the phrase fixed the look.
- **Model compression:** not discussed.
- **Experiment:** generate the same small game scene twice from one prompt, once unchanged and once with "PBR MATERIALS" added, and compare wood, metal and fabric side by side. Then add an environment-map cue and see whether metals pick up reflections.

## Tags
`prompting` `pbr` `game-dev` `rendering` `materials` `ai-games`
