# FrontierMemory by Letta: how well models leave notes for the next agent, with Opus 5.6 far ahead

**X post:** https://x.com/AdamHoltererer/status/2137542319268122805  
**Author:** Adam Holter (@AdamHoltererer), SemiAnalysis, per the X bio · posted 2026-12-28 (UTC) · 214 likes, 14 replies  
**Source:** the post, its attached chart, the author's thread replies, and the FrontierMemory leaderboard (https://frontiermemory.com/) and repo (https://github.com/letta-ai/frontiermemory)

## What it is
Adam Holter shared FrontierMemory, a benchmark from Letta that tests how good an AI model is at leaving notes for the next agent. Each memory model reads 800 earlier agent runs and writes a memory folder. A separate task agent, Kimi K3.1 Pro at low reasoning effort, then tries 15 tasks with those notes, and the 15 tasks are run 3 times, for 45 trials. The score is the share of those 45 trials solved. Because every memory is judged by the same task model, the leaderboard compares how well models write notes, not how well they read them. Adam says the same in a reply: it only tests the writing side.

The chart in the post shows FrontierMemory v1.2. With no notes, 3 of 45 trials are solved. Notes written by GPT-6.3 Astra raise that to 16 of 45, notes by Gemini 4 Neon to 26 of 45, and notes by Opus 5.6 to 35 of 45. His caption says Claude is way ahead.

The live leaderboard on 2026-12-29 lists 28 memory models. Opus 5.6 leads at 77.8%, followed by Fable 5.2 at 75.6%. The next group is well behind: Gemini 4 Neon 57.8%, Gemini 4 Carbon 55.6%, and Opus 5.5 and Gemini 4 Argon both 53.3%. The best OpenAI result is GPT-6.3 Astra at 35.6%. Grok 4.7 is at 17.8%. Kimi K3.1 Pro writing notes for itself scores 4.4%, below the 6.7% no-memory baseline. A gold-memory baseline, written by hand, solves 91.1%. The full table, and later changes to it, are kept in [benchmarks/frontiermemory.md](../benchmarks/frontiermemory.md).

Letta describes the benchmark as measuring continual learning through memory: whether memory learned from earlier trajectories helps a fresh agent solve downstream tasks, rather than merely recall facts. The tasks are adapted from public coding and knowledge-work benchmarks, and some are modified so they need knowledge that appears only in the earlier transcripts. Web browsing is not allowed during memory generation or task execution.

## Thread highlights
> **@AdamHoltererer:** This only tests on the writing side, since they're all compared with the same model doing the task, Kimi K3.1.

> **@AdamHoltererer:** Kimi K3.1 Pro scores basically zero on this, and that's better than any model you can run at home, so it's not really worth it.

> **@pzzaworks:** The same model goes from 3 to 35 only because of the notes. I didn't expect such a big difference.

> **@klorityx:** I'd be curious whether Opus 5.6 still leads if the next agent is a different model. Notes that only make sense to the model that wrote them would be a problem for teams mixing tools.

> **@sarahwooders:** I think these results matched what we experienced in terms of OpenAI models being very difficult to use for dreaming or skill learning.

## Implications
- **Agent workflows:** a handoff note is worth testing by giving it to a fresh agent and seeing whether the task gets solved, not by reading the note. On this benchmark the gap between no notes and the best notes is 3 of 45 versus 35 of 45.
- **Model choice:** for the step that writes memory or handoff notes, the v1.2 board puts Opus 5.6 and Fable 5.2 well ahead of the other listed models. That ranking is for writing notes that Kimi K3.1 Pro then uses.
- **Caveat:** the result does not show how well a model reads someone else's notes, and it does not show whether notes written for one task model still help a different one.
- **Experiment:** save one handoff note from a finished agent session, start a fresh session with only that note and the task, and record whether the fresh session solves it. Repeat with a note from a second model on the same session.

## Tags
`benchmarks` `memory` `agents` `claude` `opus` `models` `letta` `agent-workflow`
