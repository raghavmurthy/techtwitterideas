# Astra 6.3 reaching Tripo-like 3D detail on a tree after about eight rounds of fixes

**X post:** https://x.com/SimonasLTU1/status/2134563888704450745  
**Author:** Simonas (@SimonasLTU1), who lists AI, domain names and entrepreneurship in the X bio · posted 2026-12-20 (UTC) · 43 likes, 10 replies  
**Source:** the post and the author's replies in the thread

## What it is
Simonas shares a video of a detailed 3D model, apparently a tree, and says the detail achievable with Astra 6.3 surprises him: he did not expect a standard LLM to reach Tripo AI-level detail, or better, in 2026. He notes it was not a one-shot.

In replies he adds that it took about eight rounds of telling the model what to fix, that it was done on High effort, and that everything was procedurally generated except the leaf texture, which the image tool generated (he could not recall whether the bark was too). Asked about effort levels, he says that for coding tasks he has seen Medium do a similar job to High at half the cost, and links another result done on High that took about a day.

## Thread highlights
> **@SimonasLTU1:** This wasn't a single-shot, I was simply saying it what to fix, etc. for like 8 times I believe until I've got to this quality. :)

> **@SimonasLTU1:** It is all procedurally generated except for leaves texture - it generated it with the image tool :)

> **@Meowrshal:** Tripo-like models might be obsolete by the end of next year. I've almost stopped using my Tripo subscription since Astra 6.3 dropped. Characters are the only things I can still make faster with Tripo generation + Astra cleanup. Outfits, trees, props — I make them all with Astra.

> **@Norwakar:** that tree canopy is where tripo comparisons stop sounding crazy. a general llm doing this detail kills a whole category of one trick tools

## Implications
- **General 3D and game dev:** a general coding model producing detailed procedural props could reduce dependence on single-purpose image-to-3D tools for outfits, trees and props, though the comparison here is informal.
- **Blender:** procedural geometry plus generated textures is an editable pipeline; check topology and polygon counts before using such assets in a game.
- **Agent workflows:** the quality came from about eight guided fix rounds, so plan time and token budget for iteration rather than expecting one-shot results.
- **Cost:** the author's note that Medium effort can match High at half the cost for coding is worth testing on 3D tasks too.
- **Experiment:** generate one tree or prop with Astra at Medium and at High effort, count the fix rounds needed to reach a target look, and compare polygon count and texture quality with a Tripo export of the same subject.

## Tags
`astra` `3d` `procedural` `blender` `image-to-3d` `asset-pipeline` `game-dev`
