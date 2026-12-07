# A game-dev vocabulary list to give an AI when building a game

**X post:** https://x.com/ziwenxu_/status/2129076297951322265  
**Author:** Ziwen (@ziwenxu_) · posted 2026-12-05 (UTC) · 1,635 likes, 46 replies  
**Source:** the post, the author's replies, and the short post it builds on (https://x.com/poteto/status/2128224903812006072)

## What it is
Building on a short post by @poteto ("learn new words. you can only ask for what you can imagine", listing terms such as coyote time, hitstop, optimistic UI and linearizability), the author published a long list of game-development terms to use when prompting an AI to build a game. It is grouped into sections: game feel, fun and motivation, responsiveness, interface, multiplayer networking and systems correctness, performance, light, shadows, materials, reflections, sky/air/water, camera, geometry and detail, nature, audio, and production and quality.

A sample of what each section covers: game feel lists coyote time, jump buffering, hitstop, screen shake, apex hang, corner correction, squash and stretch, motion matching and IK foot planting; fun lists core and meta loops, golden path, breadcrumbing, weenies/landmarks and diegetic UI; networking lists client-side prediction, server reconciliation, rollback netcode and snapshot delta encoding; performance lists frame budget, p99 frame times, draw calls, instancing, HLOD, impostors, occlusion culling, texture and mesh compression, shader precompilation and thermal throttling; the rendering sections run from PBR and cascaded shadow maps through triplanar mapping, anti-tiling, volumetric fog and AgX tone mapping; production lists feature flags, blind review, reference matching and visual regression testing. In a reply, the author points to a site someone built that explains each word (https://x.com/cuttlas8/status/2129607411551895972).

## Thread highlights
> **@poteto:** learn new words. you can only ask for what you can imagine

> **@ziwenxu_:** Someone put the entire vocabulary into an actual website so you see what each word means

> **@Fushi500:** The hole point is finding the corect word for the corect situation. Not just coppy and paste 200 words Claude gave to u for a post.

> **@ziwenxu_:** Or you can give the whole library and see which one can be implemented

> **@therealnaathan:** That coyote time and hitstop list is gold for any platformer

## Implications
- **Precise terms make better briefs:** asking an agent for "coyote time of 100 ms and a 120 ms jump buffer" gets a specific, testable result where "make the jump feel better" does not.
- **The mobile-relevant sections are performance and camera:** frame budget, thermal throttling, LOD/HLOD, impostors, texture and mesh compression and dynamic resolution map directly onto shipping low-poly 3D on phones.
- **The reply pushback is fair:** a list is a menu, not a spec; pick the few terms that fit the problem rather than pasting all of them into context.
- **Experiment:** pick one interaction in a Unity prototype (a jump, a tap response or a camera follow), ask an agent to implement three named techniques from the list (for example, camera damping, look-ahead and easing curves) behind toggles, and compare them side by side in a build on a mid-range phone.

## Tags
`game-dev` `game-feel` `prompting` `vocabulary` `rendering` `performance` `unity` `mobile` `multiplayer` `compression`
