# Rage-prompting a game-building agent swarm: parallel versions, headless bot testing and game-feel vocabulary

**X post:** https://x.com/poteto/status/2131783153215766591  
**Author:** lauren (@poteto), who works on Grok at SpaceXSI, per the X bio · posted 2026-12-12 (UTC) · 14,117 likes, 605 replies  
**Source:** the post, the author's replies in the thread and notable replies

## What it is
A deliberately over-the-top prompt style, written as shouted orders, for getting coding agents to build and harden a game. Under the theatrics it lists a concrete set of demands:

- Build several versions of the game in parallel (five in the post), keep the best and discard the rest.
- Send a very large swarm of headless bots (10,000 in the post) to abuse the map until they clip through walls, duplicate loot or crash the server, saving every crash as a replay seed and continuing until every bot passes.
- Have bots play many matches (1,000) in the most exploitative way possible, find degenerate strategies and remove the boring ones.
- Find every implicit invariant in the loot and extraction loop (no duplication, no softlocks, no clipping out of bounds), and prove each one or produce a counterexample.
- Turn every bug found into a permanent property test so later runs cannot reintroduce it.
- Stress performance (200 exploding cars downtown), profile until the game holds 120 fps, then delete half the codebase without breaking anything.
- Require empirical verification: boot the game and check, rather than accepting a claim that it works.

The second half is a vocabulary list of game-design and game-feel terms to hand the swarm, such as bullet magnetism, hit confirmation, sound occlusion, silhouette readability, coyote time, input buffering, sightlines, drift forgiveness, active ragdolls, diegetic UI, audio ducking, pity timers, economy sinks, rubber banding, one-shot protection, AI director and invisible tutorial. Naming these concepts gives an agent specific targets instead of a vague request to make the game feel good.

Replies push back on cost: running five parallel agents means the same repository context is read five times, and several people note the approach assumes a very large token budget. The author also suggested renaming prompts to "op spells".

## Thread highlights
> **@poteto:** mass swarm 10,000 headless bots to grief the map until they clip through walls, dupe loot, or crash the server. save every crash as a replay seed and don't stop until all 10,000 pass

> **@poteto:** turn every scuffed bug into a permanent property test so the next swarm can never reintroduce it

> **@poteto:** stop telling me "it works." i buy tokens for you to know what the problem is. boot the game, verify it empirically

> **@huesofbanter:** five agents in parallel means the same repo context gets read five times. the bill scales with copies of the context, not with how many versions you actually keep.

## Implications
- **General 3D and game dev:** headless bot swarms that try to break a game are a practical QA method for physics glitches, duplication exploits and degenerate strategies, and saved replay seeds make failures reproducible.
- **Blender/Unity:** Unity projects can run headless players or play-mode tests driven by scripted input, so crash seeds and invariant checks can be wired into CI.
- **Agent workflows:** demanding proof or a counterexample, and converting bugs into property tests, makes aggressive prompting safer; parallel variants help only when selection criteria are clear.
- **Model compression and cost:** parallel runs multiply context reads, so sharing cached context or giving each agent only its slice matters if the budget is limited.
- **Experiment:** on a small Unity arena game, run a few hundred headless bot sessions with random and exploitative input, log positions outside level bounds or duplicated pickups as replay seeds, and add one property test per distinct bug before asking an agent to fix them.

## Tags
`game-dev` `prompting` `agents` `multi-agent` `testing` `verification` `game-design` `game-feel` `unity` `cost`
