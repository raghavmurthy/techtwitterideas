# An anime pilot built entirely in code with Opus 5.6 and Clay Engine, with the source and original prompt published

**X post:** https://x.com/andrew_dizenzo/status/2136654728155296006  
**Author:** andy (@andrew_dizenzo), solo founder of Clay Engine, making native games with a coding agent, previously at AWS, per the X bio · posted 2026-12-26 (UTC) · 1,829 likes, 85 replies  
**Source:** the post, the attached video, the author's replies, and the anime-pilot repository (https://github.com/andrewtdiz/anime-pilot)

## What it is
andy says that when he claims Opus 5.6 makes his AAA models in code, people do not believe him and still assume he is using Meshy, Tripo or Blender. The post offers a video as the proof.

The video shows a character assembled from source files. One frame lists a TypeScript file, models/pilot.ts, calling builders for the torso, legs, coat, head and hair. Later frames show leg clothing builders, a hair-length function, a Python coat-print tool, and a gait table named Walk Loop with speed, cycle, thigh, knee, lean and swing values. The character appears as a grey blockout, then clothed, then walking with a coloured rig overlay, and later in a lit corridor.

In replies the author links the source code and the original prompt for the character at https://github.com/andrewtdiz/anime-pilot, and says the work was made with Clay Engine (https://clayengine.com). He also says he went with a more stylized approach.

The repository describes Anime Pilot as an anime character built entirely from code in Clay Engine, with no Blender, no mesh generator and no model file in the repo. It says she bakes herself from TypeScript in under a minute. Body, face, hair and clothes are computed from tables of numbers measured on drawings, at 253,000 triangles. Eyes are drawn by a shader from curves. Hair and coat swing on springs. Steps come from numbers, in six paces from a stroll to a sprint. The README says she was measured from drawings included with the original prompt, and that coat folds and some prints are three small pictures rather than geometry computed on the spot. It includes a Claude Code skill, anime-character-in-code, describing the method: measuring drawings, rendering without a window to compare and adjust, and notes on shading, face, body, hair, clothes and motion.

Replies are split. One asks to see the character run on an average mobile device and PC before treating the result as more than a presentation. Another says a mesh is ultimately vertices and coordinates, so code and data are not a hard border. Another doubts the ease of the process and asks how many credits it costs.

## Thread highlights
> **@andrew_dizenzo:** When I say "Opus 5.6 makes my AAA models in code"

> **@andrew_dizenzo:** they still think I'm using Meshy/Tripo/Blender

> **@andrew_dizenzo:** Yes! also here's the source code + original prompt for the character:

> **@thattarunguy:** Show me how you'll run this on an average mobile and PC - Until then this is nothing more than glorified presentation

## Implications
- **General 3D and game dev:** a character defined as code, with measurements, a rig and gait tables, can be reviewed and changed as source rather than as an opaque generated mesh.
- **Blender/Unity:** the published project says it does not use Blender or a mesh generator, and bakes a GLB from TypeScript. A pipeline that expects an artist file would need that bake step, and mobile or PC performance is still an open question in the replies.
- **Agent workflows:** the repository ships the original prompt and a skill for measuring drawings and adjusting the character, so the method is inspectable rather than only shown in a video.
- **Model compression:** not discussed. The mesh size mentioned is 253,000 triangles, which is a content detail, not a model-compression result.
- **Experiment:** bake the published pilot, change one coat measurement, bake again, and compare the silhouette and the triangle count before judging whether code-defined characters are easy to art-direct.

## Tags
`3d` `characters` `opus` `game-dev` `animation` `procedural` `typescript` `open-source` `skills` `claude-code`
