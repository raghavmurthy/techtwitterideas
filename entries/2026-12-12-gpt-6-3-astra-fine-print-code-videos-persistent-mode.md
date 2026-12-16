# GPT-6.3 Astra fine print: launch videos are code, video understanding is a tool, and Persistent mode is time-based

**X post:** https://x.com/charlierguo/status/2131872357224681683  
**Author:** Charlie Guo (@charlierguo), Developer Experience at OpenAI and author of Artificial Ignorance, per the X bio · posted 2026-12-12 (UTC) · 947 likes, 28 replies  
**Source:** the thread opener, the author's own thread continuation and follow-up replies

## What it is
A thread from OpenAI's developer experience team that clears up what the author calls misconceptions about the GPT-6.3 Astra launch. The main points:

- **The launch videos are code, not generated video.** Despite many video assets in the launch, Astra is not a video model like Sora. The author says every "made with Astra" video from OpenAI was made with code: Blender, WebGPU, sometimes custom rendering engines.
- **Audio and video understanding work differently.** Audio understanding is a native input modality, so the model hears audio passed in directly. It costs more than a dedicated transcription model, but in the author's experiments it diarized several speakers, labelled emotion and tone, and identified background sounds. Video understanding is a tool instead: preinstalled as a plugin in Codex, and enabled as the `video_read` tool in the API for third-party harnesses. The model uses it to choose which parts of a video to watch. In a later reply the author confirms that "all things video are external". The model can also review video it produced itself; in one colleague's piano demo it spotted a stutter in its own output and fixed it.
- **Persistent mode gives the model a time budget.** It is a new mode that gives the model a time window to finish its work. Compared with `/goal`, which kept nudging Codex to continue, Astra does not need constant nudges and handles many mid-turn steering messages without going off course. The author describes reasoning levels (light through max) as telling the model to work for roughly some number of tokens, while Persistent tells it to work for roughly some amount of time, and calls Persistent "basically the absence of a reasoning level". Ultra is described as max plus subagents, which is why it burns more tokens. In the author's experience Persistent uses more tokens than Max and fewer than Ultra. In the API it is experimental: a harness can set a deadline (currently 24 hours) and give the model a `clock` tool to check the time.
- **API speed and context.** No Ultrafast tier shipped, but Standard and Fast became 25% faster in the API. The default context is tuned for 258K; it can be raised to 400K, which can use up usage limits faster.
- **Prompts.** Starter prompts and write-ups of how the showcase projects were made are in OpenAI's showcase.

## Thread highlights
> **@charlierguo:** Lots of video assets in this launch, but this is NOT a video model like Sora. All of the "made with Astra" videos from OpenAI are made with CODE - Blender, WebGPU, sometimes even custom rendering engines!

> **@charlierguo:** Video understanding, though, is a tool. If you're working in Codex, it's preinstalled as a plugin, but if third-party harnesses, enable the video_read tool in the API. The model uses it to decide which parts of the video it wants to watch

> **@charlierguo:** /goal would basically nudge Codex over and over to keep going, but 6.3 Astra is good enough to not need constant nudges. It also means it's MUCH better at getting a ton of mid-turn steers without going off course.

> **@charlierguo:** light/medium/high/xhigh/max tells the model "work for ~X amount of tokens" while persistent tells the model "work for ~Y amount of time"

> **@mrcurlymole:** Max effort already cleared everything I threw at it (even built a 3D demo and helped cut the video). Saving Persistent for the last hour before a quota reset when I have spare limit to burn.

## Implications
- **General 3D and game dev:** the launch demos are evidence that a coding model can produce polished video by writing scene and rendering code (Blender, WebGPU) rather than generating pixels, which keeps results editable and reproducible.
- **Blender/Unity:** a model that can watch its own rendered output and catch glitches, as in the piano demo, suggests a render, review, fix loop for scripted Blender animations or Unity capture passes.
- **Agent workflows:** Persistent mode suits overnight jobs with a deadline, and tolerating mid-run steering means plans can be corrected without restarting. Budget for higher token use than Max.
- **Model compression and cost:** video input goes through an external tool, so frame sampling choices affect token spend; raising context above 258K trades headroom for faster limit consumption.
- **Experiment:** script a 10-second Blender turntable animation of one game asset, ask Astra in Persistent mode with a two-hour deadline to render it, watch the output and fix any visual glitches, then compare the number of glitches fixed and tokens used against the same task on Max.

## Tags
`gpt` `openai` `codex` `video` `audio` `blender` `webgpu` `long-running-agents` `3d` `agent-workflow`
