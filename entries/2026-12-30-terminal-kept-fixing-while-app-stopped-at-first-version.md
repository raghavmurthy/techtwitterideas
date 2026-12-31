# Same model, different harness: a terminal session kept checking and fixing its work, while the app stopped at the first version

**X post:** https://x.com/bubosees/status/2138355515583508731  
**Author:** Bubo (@bubosees), whose X bio says "I build AI things and show what's really going on inside." · posted 2026-12-30 (UTC) · 213 likes, 13 replies on this follow-up  
**Source:** the follow-up post, the earlier post it replies to and its video, and the author's replies

## What it is
Bubo first posted a side-by-side clip captioned as Opus 5.6 on the same task, with a completely different result, and said the terminal was now the only setup. The follow-up post says the author got tired of answering people one by one. It repeats the claim: same model, same engine, but in this test the terminal kept checking its own work and fixing it, while the app stopped at the first version.

In replies the author adds limits that the short posts do not. The app ran in the cloud and the terminal ran on a Mac, and both were given just the task. The prompt alone produced something like the weaker side; the author says the key was telling it to make the result perfect and professional, and that the terminal kept improving it instead of stopping there. The author also says CLAUDE.md matters more than the model, and treats this test as a case of that. The app is described as still useful when someone wants to guide every step. On cost, the author did not measure usage, but expected the terminal to use more because it worked longer and kept fixing things. On method, the author says it was one run each, so randomness could explain part of the gap, and that a proper test would use the same prompt, the same setup, and several runs on both sides. Asked about games, the author said a game setup could connect the agent to Unreal so it can see the scene, and that this had not been tried yet.

Some replies doubt the comparison or call it engagement bait. Others say the gap looked like patience: one side stopped early, the other kept refining. A Grok reply in the thread describes the clip as Claude Opus 5.6 on the same task in the Claude Code app versus the terminal, with the app side showing awkward jumps and a messier result and the terminal side a cleaner result. That description is a reply, not the author's own wording.

## Thread highlights
> **@bubosees:** Opus 5.6. Same task. Completely different result. F*ck the app, I'm terminal only now.

> **@bubosees:** got tired of answering everyone one by one, so here it is for all of you. same model, same engine. but in my test the terminal kept checking its own work and fixing it, while the app stopped at the first version

> **@bubosees:** yeah, the app ran in the cloud and the terminal on my mac, but i gave both just the task

> **@bubosees:** the prompt alone gets you something like the left side. the key was telling it to make it perfect and professional, and the terminal kept improving it instead of stopping there

> **@bubosees:** fair point. it was one run each, so randomness could explain part of it. a proper test would be the same prompt, same setup, several runs on both sides

> **@bubosees:** yeah both have their place, the app is nice when you want to guide every step yourself

## Implications
- **General 3D and game dev:** a generated scene or prototype can stop at a first pass in one interface and keep getting corrected in another, even with the same model. The author has not tried connecting the agent to Unreal so it can see the scene.
- **Blender/Unity:** not tested here. The useful check is whether the agent inspects the result and revises it, not which window it runs in.
- **Agent workflows:** compare harnesses with the same prompt, the same machine, and several runs. This demo was one run each, and the app ran in the cloud while the terminal ran locally, so the interface is not isolated from the environment. Project instructions such as CLAUDE.md may matter as much as the model.
- **Model compression:** not discussed.
- **Experiment:** give the same task and the same "make it perfect" instruction to the app and the terminal on the same machine, run each several times, and record whether each run stops at the first version or keeps checking and fixing it.

## Tags
`claude-code` `terminals` `agents` `coding-agents` `agent-workflow` `opus` `verification` `harness`
