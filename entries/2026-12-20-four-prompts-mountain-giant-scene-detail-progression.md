# Same scene, four prompts: how added camera, physics and timing detail changes an Astra 6.3 video

**X post:** https://x.com/andreysuperior/status/2134798034211160151  
**Author:** Superior (@andreysuperior), AI visual engineer, per the X bio · posted 2026-12-20 (UTC) · 652 likes, 40 replies  
**Source:** the post, the author's reply listing the four prompts, and replies in the thread

## What it is
Superior claims people are using GPT-6.3 Astra wrong and offers a comparison as proof: the same mountain-giant scene generated four times, where he says he only added camera direction, water physics and timed beats. He describes prompt 1's result as looking like a kids' mobile game and prompt 4's as looking like a high-budget movie shot. The four prompts are in his reply:

- **Prompt 1:** one sentence asking for a cool 3D video of a guy in a yellow raincoat in a little canoe waking a giant made of rocks and trees with his paddle.
- **Prompt 2:** adds the giant's appearance (forest on its head, beard of roots), the action (tapping its finger, the giant opening its eyes and rising) and a style (low-poly 3D animation).
- **Prompt 3:** adds material and environment detail (weathered granite, moss, ferns, pines), waterfalls from the beard, realistic water physics, soft overcast daylight, and a camera placed just above the waterline.
- **Prompt 4:** specifies a single continuous 10-second live-action fantasy shot filmed from a second canoe with subtle handheld movement, then lays out timed beats: at 1 second the tap and the finger curling up through the water, at 3 seconds the eyes opening and birds leaving the forest on its head, then the giant rising, at 6 seconds leaning closer with the camera dipping and tilting up, at 8 seconds a smile and the giant tapping the canoe back, and at 9 seconds a wave covering the lens. It ends with rendering requirements (photoreal geological textures, physically accurate water, realistic mass and inertia, haze, consistent anatomy, diffused daylight), sound (shifting rock, creaking trees, rushing water), square format, and no cuts, text, dialogue or music.

In a reply he says the prompt is the work, and that prompt 4 just says what prompt 1 left out.

## Thread highlights
> **@andreysuperior:** that's the point. the prompt is the work, prompt 4 just says what prompt 1 left out

> **@heydthree:** This is a straight up lie. If you started from scratch on each of these prompts they would not be the exact same thing with varying levels of fidelity.

> **@pecatti95:** 4 different prompts, all 4 are synced. How?

> **@henriqueamsm:** Claramente esta incompleto esta información, no fue solo enviar el promt y listo [...] si quieres ayudar de verdad, pasa el proceso completo

## Implications
- **General 3D and game dev:** the progression separates layers of a generation brief: subject and action, appearance and style, materials and camera placement, then shot structure with timed beats and output constraints.
- **Video and cinematic work:** timed beats and a stated camera position give a generator a sequence to follow rather than leaving pacing to chance.
- **Agent workflows:** the same layering can structure briefs for agents that build scenes or cutscenes in Blender or an engine.
- **Evidence limits:** several replies question whether the four clips were independent generations, since they look synchronised, and whether the full process was shown. Treat it as an illustration, not a controlled test.
- **Experiment:** generate one 10-second scene from a one-line prompt and from a timed-beat prompt, from scratch each time and twice per prompt, and compare composition, timing and consistency.

## Tags
`astra` `prompting` `video-generation` `3d` `cinematics` `game-dev`
