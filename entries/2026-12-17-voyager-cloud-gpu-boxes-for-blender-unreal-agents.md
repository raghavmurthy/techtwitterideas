# Voyager Cloud: GPU cloud boxes for agents running Blender and Unreal Engine, with an asset library and scene version control

**X post:** https://x.com/anvisha/status/2133631906994344108  
**Author:** Anvisha (@anvisha), builder at Moda and Voyager, previously YC, Dropbox and MIT, per her X bio · posted 2026-12-17 (UTC) · 3,378 likes, 278 replies  
**Source:** the post and replies in the thread

## What it is
Voyager Cloud is a hosted service that gives coding agents GPUs for running Blender and Unreal Engine. The launch post claims it renders scenes up to 20x faster, and describes one MCP or CLI install that provides:
- cloud machines optimized to run Blender and Unreal,
- a library of more than 20,000 3D assets,
- version control for scenes,
- access to 3D, image and video generation models such as Meshy and Tripo.

The post offers free credits to people who comment with what they are building, and most replies are access requests answered by the Voyager account. In replies the Voyager account says results can be fully editable .blend files, and answers that state persists as long as the same machine is kept. No pricing, benchmark method or hardware details appear in the thread, so the 20x figure is the company's claim.

## Thread highlights
> **@startvoyager:** you fully editable .blend files

> **@anvisha:** Yes, as long as you keep the same machine!! excited to see what you're cooking up

> **@ratnani_avi:** Working on some launch videos, would love access to this!

## Implications
- **Agent workflows:** running Blender or Unreal headless on a local laptop is slow and ties up the machine; remote GPUs let an agent render and iterate while the local session stays responsive.
- **Blender and Unity:** editable .blend output matters, because agents that only return renders or flattened exports make later manual fixes hard. Unreal projects are heavy, so check upload and storage limits before relying on it.
- **Version control for scenes:** scene history is useful when an agent changes a .blend file, since binary scene files are hard to diff.
- **Lock-in and persistence:** persistence tied to keeping the same machine, asset licensing in the bundled library, and cost per GPU hour should be checked before building a pipeline on it.
- **Experiment:** time the same Blender render locally and on a cloud GPU box, then have an agent make three rounds of changes and confirm each version can be recovered as an editable file.

## Tags
`cloud-gpu` `blender` `unreal` `mcp` `agents` `rendering` `3d-assets` `3d`
