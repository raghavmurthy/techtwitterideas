# Cutting ~250 ms from every Claude Code tool call by compiling hooks into one C binary

**X post:** https://x.com/dreamyskyline/status/2128539761963098374  
**Author:** A (@dreamyskyline) · posted 2026-12-03 (UTC) · 1,685 likes, 33 replies  
**Source:** the post, the author's replies, the released repo (https://github.com/abhaymettu/hookc), and replies

## What it is
The author measured where time went in a heavily customised Claude Code setup and reports four fixes that, in his words, did almost all the work with no safety checks removed:

1. **Hooks as one compiled binary.** Python PreToolUse/PostToolUse hooks were replaced by a single C binary doing the same checks: about 251 ms down to 4 ms per call on Linux and 2.3 ms on a Mac. Hooks are documented at https://code.claude.com/docs/en/hooks.
2. **Cheaper session start.** Session-start checks were split onto a small cache, and some hints were skipped in worker lanes: 5.3 s down to 220 ms.
3. **Lighter backups and build gating.** Full SQLite backups were swapped for `VACUUM INTO` plus zstd under a memory cap (https://www.sqlite.org/lang_vacuum.html), and parallel builds are gated on Linux CPU pressure stall information above 40% (https://docs.kernel.org/accounting/psi.html).
4. **Tiny subagent instruction files.** Boilerplate was stripped from the CLAUDE.md files in subagent worktrees, from 15.7 KB to 195 bytes.

He later published **hookc**, which he says lets you keep existing hooks and includes a benchmark for a settings file.

## Thread highlights
> **@dreamyskyline:** Also just put the repo up, hookc will let you use all your existing hooks and provide a bench for your settings.json too

> **@erayras:** Measured this on my setup (Node hooks, not Python): ~66 ms per hook, and ~62 ms of that is just Node startup. The hook logic itself is ~4 ms. Node's compile cache gave zero gain. Over ~10.8k tool calls that's ~12 min in 5 days, so a C rewrite wasn't worth it for me.

> **@kairasystems:** The CLAUDE.md/AGENTS.md trimming point is huge too. Keeping the always-loaded rules file under 2 KB (pointers only) and loading review checklists only in a fresh verification subagent cut both context noise and false-positive drift

## Implications
- **Measure before rewriting:** the Node reply shows the saving depends on interpreter startup and call volume; a timing log of hooks tells you whether it's worth it.
- **Small always-loaded files help twice:** less latency and less context noise, which matches the ablation-audit entry in this repo.
- **Resource-aware gating** (only start parallel builds when CPU pressure is low) is useful on any machine that runs Unity or Blender builds alongside agents.
- **Experiment:** wrap each existing agent hook with a timer for one day of normal work, total the overhead, and only if it exceeds a few minutes, port the slowest hook to a compiled language and compare.

## Tags
`claude-code` `hooks` `performance` `agent-tooling` `agent-workflow` `latency` `agents-md` `devops`
