# A Claude skill that turns a voiceover into a Vox-style animated map video, all in code

**X post:** https://x.com/treyscalez/status/2129575517242130667  
**Author:** trey (@treyscalez) · posted 2026-12-06 (UTC) · 3,364 likes, 33 replies  
**Source:** the post, the X article it quotes (https://x.com/treyscalez/status/2129508708367401176), and replies

## What it is
The post points at Vox-style explainer animations as a lucrative format and quotes the author's article showing how he made one with Claude from only a voiceover. His example is a short history of how the US was founded: an engraved Atlantic map, a camera flying across it, tea chests splashing into Boston Harbour and a cartoon king. He says every pixel is code, with no image model, After Effects or stock footage, and that he packed the process into a Claude skill that builds the map, runs the camera, draws the cutouts and renders the MP4.

The workflow as described: add the skill to Claude; pick a story that travels across a map (a war, voyage, trade route or how a country formed), or ask the skill to pitch three map stories each anchored on one true fact; write a short script with one sentence per beat, since each sentence becomes one camera move (his was 68 words, about 25 seconds, in 7 sentences, with jokes placed on true facts); record a voiceover with any clean MP3; then upload the audio and paste the script. He notes the skill will write the script but will not invent a date or a number.

## Thread highlights
> **@treyscalez:** i made a vox-style map animation w/ claude and the only thing i gave it was a voiceover

> **@treyscalez:** every pixel is code. no image model, no after effects, no stock footage

> **@lz81296:** The animation style is just 20%, the rest is the journalists, the copywriters, time it took to get 12M followers

> **@ltcvietxam:** I think the real value of Vox-style animation is making a complex idea easier to understand, not just having a lot of movement on screen.

> **@rektbooy:** By the time your ai renders a 20 min video you will have to pay over $500 a week go get more tokens

## Implications
- **One sentence per camera move is a good structuring rule:** it gives the agent a timeline it can map to keyframes, and the same rule works for game trailers and tutorial clips.
- **Code-rendered video stays editable:** a map, camera path and cutouts in code can be re-timed or re-voiced without regenerating everything, unlike generated video.
- **Replies are right that style is not the product:** research and writing carry these channels; the skill only removes the animation cost.
- **Experiment:** write a 7-sentence script describing one level or world map from a game, record a quick voiceover, and have an agent build a code-driven camera fly-over with one move per sentence; check how closely the cuts land on the audio and how long a re-time takes after changing one line.

## Tags
`video` `motion-graphics` `skills` `maps` `voiceover` `camera` `marketing` `agent-workflow`
