# Day 1 of an AI-built game that "isn't slop": a first-person Assassin's Creed-style RPG in Unreal, driven by reference images and a critic agent

**X post:** https://x.com/chazm_ball/status/2134099668636160373  
**Author:** chazm (@chazm_ball) · posted 2026-12-19 (UTC) · 2,853 likes, 234 replies  
**Source:** the post, the author's thread continuation and replies in the thread

## What it is
chazm starts a documented series on using current models to build a high-quality game rather than a three.js demo. He uses Astra 6.3 for code and 3D assets, and Higgsfield for image generation, video generation, sound effects, voice lines and music. In the thread he says the project runs in Unreal Engine, and that day 1 took about 16 hours of directing the agent or playtesting.

The workflow he describes, in order:
- **Idea and look.** He asked Astra for game ideas; the French Revolution reminded him of Assassin's Creed, so he set out to make a first-person Assassin's Creed-style game played like a grounded Elder Scrolls RPG, set in Paris in 1792. He generated many concept images with Nano Banana 3 and wanted the game to match them.
- **Blockout to concept.** Astra blocked out one concept image, then ran overnight matching assets, lighting and shadows. It then blocked out a whole city in Blender and screenshotted each area; Nano Banana 3's image editing turned those screenshots into concepts of how each area would look in a AAA game. Astra recreated each concept in-game while a second agent scored the match out of 10, and kept working on each scene until it scored at least 8.
- **Hands and animations.** Astra struggled with hands, so he used Humanoit (by @azakhary) to generate hands, then had Astra make gloves and sleeves. For knife animations he gave Counter-Strike references. For a backstab, he rendered first and last frames in Blender, fed them into Kling 4.5 through Higgsfield to make a video, and had Astra track the hand movements and recreate them in-game. A takedown animation followed the same route: two Blender screenshots (behind the enemy, and the enemy dead on the ground), turned into a video by a video model, then copied in-game.
- **Characters and NPCs.** Characters were made with Astra and Humanoit from Nano Banana 3 references, with extra face detail, clothes made from scratch and colour variations. NPC animations came from Mixamo; Astra downloaded and applied them and blended between them.
- **Sound, story and UI.** A sound pass used Higgsfield models for sound effects, ambience and music, and text to speech gave NPCs voices, with a dialogue tree and a quest. For UI, he screenshotted the game, had Nano Banana 3 generate UI concepts, picked one, and Astra recreated it almost 1:1. His summary: references are king.
- **Working method.** He says the best references are actual 3D model files, and that a game model can serve as a video reference an agent can view from any angle even when it won't copy it. He ran about 10 active chats at once, without subagents, each chat for a different job, using separate worktrees and project files if they interfere and merging afterwards. He says he is often compute-bound on a high-end desktop. He also suggests building a labelled asset library with thumbnails, and telling the agent to reuse similar existing assets instead of remaking them.

## Thread highlights
> **@chazm_ball:** I had Astra recreate each image in-game with a second agent rating how closely it matched the reference out of 10. It kept working on each scene until it scored at least an 8.

> **@chazm_ball:** As you can probably tell, references are king!

> **@chazm_ball:** Around 10 active chats at once, no subagents or "swarms". You always want to be the bottleneck not your AI, you should always have a chat to respond to, if not start a new one.

> **@SamHulick:** This is a tech demo, not a game. It's slop until you have: - An actual fun gameplay mechanic/loop. - A compelling story. - Compelling characters. - Actual music. - Voice actors. - etc

> **@Moon_Dog_Games:** Wow incredible work here. How did you generate your props/static assets? This is seriously impressive regardless of how long it took you, but for day 1, that's insanity!

## Implications
- **General 3D and game dev:** the loop is blockout, render, restyle the render into a target concept, then rebuild toward the concept with a scored comparison. It turns "make it look good" into a checkable target.
- **Blender and Unreal:** Blender is used for blockouts, screenshots and animation keyframes, and Unreal for the playable game. Rendered frames also act as start and end frames for video models that fill in motion.
- **Agent workflows:** a second agent scoring similarity to a reference gives an iteration stop condition. Running several chats on separate jobs keeps the human as the scheduler; separate worktrees reduce conflicts.
- **Criticism to keep in mind:** the top reply argues a polished scene is not yet a game without a fun loop, story and characters, which is a fair test for any AI-built prototype.
- **Experiment:** block out one small level in Blender, restyle three screenshots into concept art with an image model, then have an agent rebuild the level to match, with a second agent scoring each screenshot against its concept from 1 to 10 and stopping at 8.

## Tags
`game-dev` `unreal` `blender` `astra` `nano-banana` `video-generation` `animation` `agent-workflow` `3d`
