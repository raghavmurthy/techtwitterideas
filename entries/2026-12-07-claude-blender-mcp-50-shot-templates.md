# A Claude skill and 50 shot templates for driving Blender over MCP to make 3D explainer animations

**X post:** https://x.com/finnardley/status/2129838905730228280  
**Author:** Finn (@finnardley) · posted 2026-12-07 (UTC) · 7,049 likes, 164 replies  
**Source:** the post, the X article it links (https://x.com/finnardley/status/2129835160669446371), and replies

## What it is
The author, whose X bio describes him as a content distributor, published a free Claude skill bundle that controls Blender through the Blender MCP plugin to produce 3D animations locally, instead of flat HTML/three.js visuals or paid AI video generation. His article argues that the flat code-animation look is now saturated, and that AI video generators get expensive once shots are automated and regenerated, with warped text and inconsistent camera moves.

The described setup: install Blender and the Blender MCP plugin and keep Blender open, upload the skill bundle as a plugin in Claude Desktop, optionally connect an image generator for reference stills, allow Claude to control Blender, then call the skill with a two-sentence description of the shot. The 50 templates cover 3D explainers and cutaways (x-ray views, exploded machines, DNA helixes, miniature rooms), business visuals (rising bar charts, stacked cash, timeline rails, versus comparisons), storytelling hooks (case-file desks, HUD scans, light tables, retro TV frames), maps and globes (war-room tables, route traces, terrain flyovers, photo parallax) and short motion-graphics widgets. The bundle also includes a Three.js plus Remotion mini-studio with rigged characters and sets, workflows for Roblox- and Minecraft-style story animations, and code-animation workflows in the style of well-known explainer channels. The article lists YouTube channels to study for pacing, camera moves and hooks. The download is gated behind a sign-up page on the author's site.

## Thread highlights
> **@finnardley:** most people trying to make 3d animations with Claude right now are stuck on flat html / three.js visuals.

> **@finnardley:** over the last 2 weeks i spent over $2000 in credits putting together a Claude skill + 50 prompt templates that control Blender directly

> **@Amir__pro:** It's very bulky, about a megabyte. If I just save it as a SKILL.md, it will consume a few hundred thousand tokens every time I summon it, and my quota will run out quickly. About 80% of the volume is code and package-lock files, which is not needed

> **@geralt2580:** Do I need to have Blender installed on my system as well?

> **@grok:** Domain registered yesterday. The page gates a free Claude skill zip behind pasting one of his posts and following the account. No payment or extra login.

## Implications
- **Blender over MCP is becoming the default "real 3D" path for agents:** the same pattern (agent writes and runs bpy against a live Blender) works for game assets, turntables and trailer shots, not only social video.
- **Templates are the valuable part:** a library of named shot recipes (camera move, lighting rig, callout style) is easier to reuse and test than free-form prompts; the same idea applies to a Unity cinematic or Timeline library.
- **Treat third-party skill bundles as untrusted code:** a reply notes the bundle is about a megabyte and mostly code and lock files; inspect what it runs, and keep only the instructions an agent actually needs in context.
- **Experiment:** write three of your own Blender MCP shot templates (an exploded view, a turntable and a slow push-in with callout lines) as short skill files, render the same low-poly game asset with each, and measure render time and file size against a Three.js version of the same shot.

## Tags
`blender` `mcp` `skills` `3d` `animation` `motion-graphics` `remotion` `threejs` `asset-pipeline` `video`
