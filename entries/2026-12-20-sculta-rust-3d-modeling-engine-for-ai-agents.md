# Sculta (formerly Forma): a small Rust 3D modeling engine with a CLI and MCP server, built for AI agents

**X post:** https://x.com/dyfwsammy/status/2134644427079528941  
**Author:** S (@dyfwsammy) · posted 2026-12-20 (UTC) · 1,896 likes, 66 replies  
**Source:** the post, the author's reply with the repo link, replies in the thread, and the GitHub repository

## What it is
The post promotes a Rust-based alternative to Blender built for AI agents, called Forma, claiming it passed 10K+ stars in four days. It compares size and startup: Blender at 953 MB, 223 MB RAM and 1,306 ms startup, versus Forma at under 2 MB, 6 to 14 MB RAM and about 15 ms startup. It describes an MCP setup that gives an agent four tools (eval, inspect, tx and export), and a command-line evaluation that writes a GLB file. These setup instructions are described here, not reproduced.

The author's reply links to the GitHub repository wrong-nebula/sculta. The repository describes itself as a 1.2 MB pure-Rust 3D modeling engine for AI agents and an independent alternative to headless Blender, with B-rep modeling, a CLI and an MCP server. It is licensed GPL-3.0 and, as checked on 2026-12-22, shows about 35,400 stars. A reply says the project was renamed Sculta and that forma-3d is the old package name.

## Thread highlights
> **@SeoRobertson:** Tested this for product videos. It cut real bolt holes in a gun safe model with no trouble, but a 1 mm bevel on another part shrank to 0.01 mm and my texture came out stretched.

> **@unknown0x05:** Absolutely none, anyone saying it's a blender replacement is the actual embodiment of retardation, ts can't do anything blender does apart from some simple geometry

## Implications
- **Agent workflows:** a tiny headless modeling engine that starts in milliseconds suits agents that generate many small parametric parts, compared with launching Blender.
- **Blender and pipelines:** B-rep modeling targets precise solid geometry; it is not a full replacement for Blender's sculpting, rigging, animation or rendering, as replies point out.
- **Reliability:** one tester reports correct boolean cuts but a bevel and texture problem, so outputs need inspection before use.
- **Licensing:** GPL-3.0 matters if the engine is embedded in distributed software.
- **Experiment:** have an agent model the same simple mechanical part in Sculta and in headless Blender, then compare startup time, memory, geometry accuracy and GLB export quality.

## Tags
`3d` `rust` `mcp` `agents` `cad` `blender` `open-source` `3d-modeling`
