# Hyderabad as a Game of Thrones-style intro: 727,586 OpenStreetMap buildings turned into miniatures in Blender, now an open workflow

**X post:** https://x.com/saiyeniganti/status/2132312326116385243  
**Author:** Sai Yeniganti (@saiyeniganti), product builder, ISB and BITS Pilani, per his X bio · posted 2026-12-14 (UTC) · 9,121 likes, 225 replies  
**Source:** the post, the author's replies, his follow-up post (https://x.com/saiyeniganti/status/2133953980007137338) and the GitHub repo (https://github.com/SaiSubhashYeniganti/got-intro-for-your-city)

## What it is
Sai Yeniganti asked GPT-6.3 Astra to reimagine Hyderabad as a Game of Thrones opening sequence. No video model was used: 727,586 OpenStreetMap buildings were turned into more than 5,000 miniatures, and the result was rendered in about 13 hours on his MacBook. He points viewers to a pearl motif at the start and end.

In replies he says it was made with Codex, which works with a ChatGPT subscription, using Python and Blender, and that buildings were chosen based on height and area. He says the first attempt took many experiments and retakes, and that it could probably be more token efficient.

On December 18 he open-sourced the workflow under the MIT license as "got-intro-for-your-city", with an editable Charminar example. The README describes a guided process: choose landmarks together using a numbered route sketch, fill in a stops file, and generate a local HTML page with OpenStreetMap links. The agent then proposes visual treatments from local references and a short moving look test. A person approves the storyboard, rough cut and each major scene, and only approves a full-resolution render after watching the complete low-resolution cut. Silent previews can come first, and the full cut is timed to a recording the user has permission to use. The runner sets up a city workspace, renders an editable Blender scene and combines it with a stereo mix; a city name alone produces a brief, not a finished film. Full Cycles renders can take hours.

## Thread highlights
> **@saiyeniganti:** Python & blender.

> **@saiyeniganti:** Based on height and area.

> **@saiyeniganti:** Yeah, think we can be more token efficient. This is the first time I was making something like this so I had to do a bunch of experiements to figure out what works.

> **@saiyeniganti:** It would probably be much faster. I did a lot of retakes and experiments to learn how to do this. Cleaned it all up in the repo.

> **@saiyeniganti:** Using Codex. You can use it with ChatGPT subscription.

## Implications
- **General 3D and game dev:** open map data can drive large procedural city scenes, and selecting by height and area keeps landmark silhouettes recognizable while cutting geometry.
- **Blender and Unity:** the pipeline produces editable Blender scenes, so a city built for a video could be reused as a stylized game map or backdrop.
- **Agent workflows:** the approval gates (storyboard, rough cut, each scene, low-resolution cut before full render) are a good template for long agent-made videos, where a bad full render wastes hours.
- **Cost and time:** render time on a laptop is measured in hours, so timing preview frames and checking disk space first is part of the workflow.
- **Experiment:** run the repo's setup check and initialize a small city, approve a route of three landmarks, render low-resolution previews, and compare the time and token use with the reported 13-hour Hyderabad render.

## Tags
`blender` `openstreetmap` `procedural-city` `python` `codex` `video` `3d` `open-source`
