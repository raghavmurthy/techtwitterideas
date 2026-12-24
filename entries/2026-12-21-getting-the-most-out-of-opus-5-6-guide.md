# Getting the most out of Opus 5.6: give it the full problem, a way to check its work, and a clear review budget

**X post:** https://x.com/ClaudeDevs/status/2135116570699657491  
**Author:** ClaudeDevs (@ClaudeDevs), official updates for developers building with Claude, per the X bio · posted 2026-12-21 (UTC) · 17,607 likes, 280 replies  
**Source:** the post, its follow-up, the linked guide on the claude.dev blog by Addy Osmani (published Dec 21, 2026), and replies

## What it is
ClaudeDevs announces a guide to Opus 5.6 that runs the same prompts on Opus 5.5 and 5.6 side by side. Its summary: bigger jobs become possible once the model gets the full problem and a way to check its own work.

The guide's main points:
- **Quick tips:** try something that did not work with Opus 5.5, giving the full job and a way to check the result; give sketches, photos or screenshots directly instead of describing them; plan on a follow-up message, since some of the best outputs were iterative; and say how much testing is wanted, because Opus 5.6 runs more checks by default.
- **Full problem, open method:** in a chess-engine task, Opus 5.6 built a basic engine, played it against itself and trained a small neural network on those games without being asked. The guide suggests giving a score, failing test or number to beat while leaving the steps open. In a container-port simulation, Opus 5.6's trucks checked where other trucks would be before moving, while Opus 5.5's trucks got stuck.
- **Everyday code:** on a Markdown library speed-up, Opus 5.6 found the biggest slowdown in all five runs and Opus 5.5 in two of five. The advice is to say what is slow, how it is measured, and what must stay the same.
- **Drawings and screenshots:** from 12 repair drawings, Opus 5.6 got all 31 checked quantities, windows and doors right five times out of five. The guide recommends asking what in the sources does not match up.
- **Changing requirements:** after a circuit board design, a marked-up change enlarged a hole; at max effort, Opus 5.6's revised board passed all 70 checks in three of five runs, four of five after one more review round, and Opus 5.5's in none.
- **Mouse control:** Opus 5.6 solved a 144-piece on-screen puzzle five times out of five, after spending almost six minutes planning; the guide says to let long screen tasks run and to describe the app's controls.
- **Animations:** Opus 5.6 writes code that renders images and video, so parameters can be changed and rerendered. The two models chose different methods, live animation versus offline render, so the guide says to state whether it must run in real time.
- **Review budget:** ask for a second round when people will see the result; use fresh subagents to review frames and keep a change only if it wins a blind comparison, with a round limit for smaller work. To limit over-checking, give a time target, start at medium effort, and retest effort levels carried over from Opus 5.5.
- **Model choice:** the guide suggests Opus 5.6 for drawings, screenshots, 3D and mouse work and for open problems with a score, and says Fable 5.2 is still its choice for leading other agents and days of unattended work.

The follow-up post says Claude Code's prompt-audit command was updated to find instructions in CLAUDE.md and skills that the new models no longer need, with similar audit commands for API users. Replies include praise for giving the model a way to check its work, and complaints about refusals and safety fallbacks.

## Thread highlights
> **@ClaudeDevs:** You can hand Opus 5.6 bigger jobs once you give it the full problem and a way to check its own work.

> **@ClaudeDevs:** Run it on Opus 5.6 or Sonnet 5.6 to find instructions in your CLAUDE.md and skills that the new models don't need anymore.

> **@yassinecodes:** Tests and a failing case up front beat any prompt trick. The model gets way better when it can actually run something and see it break

## Implications
- **General 3D and game dev:** the guide names 3D scenes, animation and games as areas where Opus 5.6 improved, and recommends stating real-time versus offline rendering.
- **Blender/Unity:** subagent review of rendered frames, keeping a change only if it wins a comparison, fits iterative scene building.
- **Agent workflows:** describe the goal and how it will be scored, attach reference images, and set a review budget so extra self-checking does not slow small tasks.
- **Model compression:** not covered directly; cost control here is about effort levels and testing limits rather than model size.
- **Experiment:** give the same optimisation task twice, once with step-by-step instructions and once with a goal plus a benchmark script, and compare results and time across three runs each.

## Tags
`claude` `opus` `prompting` `agent-workflow` `coding-agents` `verification` `3d` `animation` `claude-code`
