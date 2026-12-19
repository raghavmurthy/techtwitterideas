# Twelve free repos for an agent to rig, clean and animate a 3D hero in Blender with code

**X post:** https://x.com/0xKense1/status/2133563934246367716  
**Author:** Kensei (@0xKense1), context engineer, per his X bio · posted 2026-12-17 (UTC) · 408 likes, 10 replies  
**Source:** the post, the author's thread and replies

## What it is
Kensei lists twelve free GitHub repositories used to have Opus 5.5 build and animate a 3D speedster hero inside Blender with code, grouped by job:

- **Claude and Blender:** Blender MCP, which lets the agent operate Blender, and a procedural animation skill that lets an agent animate and review short 3D films in Blender through Python.
- **Fix the body:** PyMeshLab, to weld loose pieces and clean meshes from a Python script; PyMeshFix, to close holes before rigging; and MakeHuman, for free human base bodies (the hands for the hero's gloves came from there).
- **Speed effects:** geonodes, for writing Blender geometry nodes as Python, used for afterimages and lightning; Motion Trail, which draws the path of moving parts in the viewport; and Camera Shakify, for handheld camera shake.
- **Rig:** GameRig, a one-click game-ready rig built on Rigify, and Expy Kit, which converts one character rig into another so animations carry over.
- **The video:** Pillow, to draw the code panel and lightning cuts frame by frame, and FFmpeg, to join shots, add sound and export.

The hero's raw 3D model arrived as 188 separate pieces. According to the post, Opus 5.5 welded them into one body, lit the gold lines on the suit, rebuilt the gloves in code and wrote the effects: flickering between three spots, lightning cuts and a shaking hand. The author posted the prompt used in the first reply: a request for a 20-second square build video made entirely in Python, with stills shown before every render, starting with a four-second hook. Asked which repo to install first, the author says Blender MCP, then PyMeshLab if the model comes in loose pieces.

## Thread highlights
> **@0xKense1:** the prompt i gave opus 5.5 in claude code with blender open, for this video: Opus 5.5, make a 20 second square build video of my speedster in Blender, all in Python, and show me stills before every render.

> **@0xKense1:** blender mcp first, that's the one that lets claude work inside blender. then pymeshlab if your model comes in loose pieces. mine came in 188 of them.

> **@coolerwave:** grouping the list by job makes it easy to follow

> **@Jinh42322:** Turning 188 separate pieces into one welded body is a nice workflow payoff.

## Implications
- **General 3D and game dev:** generated 3D models often arrive as many loose pieces; mesh repair tools are a necessary step before rigging.
- **Blender and Unity:** GameRig and Expy Kit target game-ready rigs and animation retargeting, which is where generated characters usually need the most manual work.
- **Agent workflows:** asking for stills before every render gives cheap checkpoints, and grouping tools by job (connect, repair, effects, rig, export) makes a reusable agent setup.
- **Video assembly:** frame-by-frame overlays with Pillow and final assembly with FFmpeg let an agent produce a shareable build video without an editor.
- **Experiment:** take one generated character made of many pieces, have an agent weld and close it with PyMeshLab and PyMeshFix, rig it with GameRig, and count remaining holes, non-manifold edges and rig failures.

## Tags
`blender` `blender-mcp` `rigging` `mesh-repair` `animation` `claude-code` `agents` `3d`
