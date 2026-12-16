# Texturing a Blender character with Nano Banana 3: paint 13 clay renders, then project them back onto the mesh

**X post:** https://x.com/andreysuperior/status/2131164913271816222  
**Author:** Superior (@andreysuperior), described in the X bio as a vibe engineer · posted 2026-12-10 (UTC) · 53 likes, 3 replies on this post; the thread opener has 589 likes, 21 replies  
**Source:** the thread opener (https://x.com/andreysuperior/status/2131162605205229977), this workflow post and replies

## What it is
A workflow for texturing a 3D character without hand painting, UV painting or Substance. The thread opener shows a plague doctor character that started as a plain grey model and was painted by Nano Banana 3 across 13 angles. The workflow post lays out the steps:

1. Model the character in Blender and keep it plain grey, with no materials.
2. Render it from 13 angles (front, back, sides, three-quarter views, top, bottom and head close-ups) on a white background.
3. Give Nano Banana 3 the front render and describe the materials and colours.
4. For every other angle, send the clay render together with the painted front as references so the style stays consistent.
5. In Blender, project each painted view back onto the mesh from the same camera and bake the projections into one texture.

The prompt asks the image model to paint the exact grey clay render while keeping the pose, silhouette, proportions, camera angle, framing, scale and white background unchanged, with flat, soft lighting and no ground shadow. For other angles it adds an instruction to match the painted front reference exactly. The author's tips: flat lighting matters, otherwise shadows get baked into the texture; more angles means fewer seams; and the 13 images cost 6.5 credits on Higgsfield.

Replies are mixed. Some praise skipping UV painting, and one person describes a similar pipeline automated in a node tool. Others question the quality: one says the result looks sloppy when zoomed in, another that manual texturing would be faster, and one asks how well textures line up where angles meet.

## Thread highlights
> **@andreysuperior:** nano banana 3 + blender just killed hand texturing

> **@andreysuperior:** in blender, project each painted view back onto the mesh from the same camera and bake it into one texture

> **@andreysuperior:** tips: flat lighting is key or shadows get baked in. more angles = fewer seams. 13 images cost me 6.5 credits on higgsfield

> **@MAsizhi:** Going from a plain grey model to a fully painted character across 13 angles is wild. The part I'd want to see is how well the textures line up where the angles meet.

> **@eugenexedge:** It may look subpar from afar, but when I zoomed in, it's a very sloppy job

## Implications
- **General 3D and game dev:** image models can act as a texture painter when given consistent clay renders, which is useful for concept and prototype assets, though close-up quality is disputed.
- **Blender:** camera projection from the same viewpoints used for rendering is the key step; it avoids manual UV painting but inherits projection seams and any lighting left in the images.
- **Unity:** baked textures can go straight onto mobile game characters, but texture resolution and seam cleanup decide whether they hold up in close camera shots.
- **Agent workflows:** the fixed sequence of renders, image edits and projection is scriptable with Blender's Python API, so an agent could run it end to end.
- **Experiment:** take one grey blockout prop, render it from 6 and from 13 flat-lit angles, paint both sets with an image model, project and bake each, then compare seam visibility and close-up detail on the same camera shots.

## Tags
`blender` `3d` `texturing` `nano-banana` `gemini` `asset-pipeline` `game-dev` `image-generation` `workflow`
