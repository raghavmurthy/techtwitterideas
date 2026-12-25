# Theo's prompts for spending a Claude usage reset on codebase cleanup: history, compute, evals, slop, costs, tests and CI

**X post:** https://x.com/theo/status/2136193752117252340  
**Author:** Theo - t3.gg (@theo), full-time CEO of t3dotcodes, per the X bio · posted 2026-12-24 (UTC) · 7,119 likes, 383 replies  
**Source:** the post, Theo's ten prompt posts in the thread, his closing note, and a summary quote by rohit (@rohit3a)

## What it is
Theo - t3.gg says Claude subscribers have a usage reset that expires within 12 hours, and that a 2x limit boost makes the limits hard to use up. He posts a thread of prompts meant to improve most codebases for people and their agents, and says he has run almost all of them, or something like them, in his real codebases and was surprised by how much they helped.

The prompts, in thread order:
- **Keep agent history:** check the configs of the coding agents in use, such as Claude Code, Codex and Antigravity, and make sure each keeps history for at least 6 months. He calls this light, but useful for the later prompts.
- **Compute wins:** audit history for places where work was bottlenecked by CPU, RAM or compute, find ways for the codebase and workflows to use less compute, and open pull requests labelled as compute wins, ranked by size of win and risk.
- **Tool-call wins:** audit history for slow tool calls and time spent waiting, look for things that could be sped up by 10x, and open ranked pull requests labelled as tool-call wins.
- **Hidden performance wins:** inspired by a prompt from @tobi, start a separate Opus thread and tell it a friend found a hidden 10x performance win in the runtime. That thread is asked to use subagents across startup, rendering, network, database, memory and background work, to measure before proposing, and to give each confident find its own agent and worktree with before-and-after numbers, including bad conditions such as huge accounts, slow networks, old devices and dropped connections. If it stalls, a follow-up says the wins found are not the one the friend found, and asks it to keep hunting and lower the risk of existing pull requests.
- **History into evals:** turn recurring failures from agent history into an eval that recreates those failures, including skills, tools and prompts, confirm the eval still fails the way real use did, then iterate until the score rises. He asks that Claude Code itself be used for the eval, to use subscription tokens.
- **Slop audit:** build a catalog of junk that language models add to codebases, such as tests that cannot fail, wrappers that do nothing, comments that repeat the code, unneeded legacy support, impossible cases and duplicated logic. Read every source and test file against it, have a second agent try to prove each finding is needed, and merge duplicates. Report types, locations, lines that can go, risk and bugs found, without changing code yet.
- **Cost and performance:** look for repeated database trips, oversized queries, missing caches, huge payloads, noisy logs and unnecessary jobs. Have a separate agent try to disprove each idea first. Make one small pull request per surviving win, with before-and-after numbers. Easy wins with no downside can be merged; billing, auth, migrations and data deletion wait for a person. Stop after two rounds that find nothing worth shipping.
- **Stale pull requests and issues:** review every open item against current code, recent commits and past closed items, and lean toward closing fixed, duplicate, stale, out-of-scope or trivial ones. Leave anything a maintainer touched in the last 7 days. Before closing, show totals, examples and sample comments, and wait for approval. Recheck for new activity just before closing, leave a short reason, and say it was an automated pass that can be reopened.
- **Useless tests:** record baseline test time, CI wall time and unexplained CI failures, and run the suite 10 times to catch flakes. Mark tests that caught real mistakes in the last 30 days as good tests. Use cheaper agents to mark the rest keep, trim or delete, including tests that cannot fail, restate what types already prove, test the framework, or check that a removed feature is still gone. Return one pull request with before-and-after numbers.
- **Faster CI:** aim for at least 2x, and try for 4x, by splitting and parallelising work, using the T3 Code repository as an example of multi-platform releases built in under 10 minutes, and evaluating faster CI platforms if the project is on stock GitHub Actions. Each pull request should state the immediate time change, estimated 30-day time and cost savings, and merge risk, then be ranked by win size and risk. Auto-merge of low-risk wins waits for permission.

Rohit (@rohit3a) quotes the thread and lists the expected results: six months of agent history, agents that use less CPU and RAM, faster tools, a faster codebase, evals from repeated mistakes, less old generated clutter, lower server bills, a cleaner repository, a leaner test suite, and CI that is 2 to 4 times faster and cheaper.

In replies, Theo says most of these prompts can be sent from a phone and left to run overnight. One reply says a history check found that none of the machines had a retention limit set, so Claude Code was deleting transcripts after 30 days, and that this was fixed across five devices.

## Thread highlights
> **@theo:** I have actually run almost all of these prompts (or something like them) in my real codebases and been surprised by how much they helped out.

> **@theo:** Do this one first, it will help your agents do more in parallel:

> **@theo:** Most of these can be sent from your phone and left to run overnight so you can sleep

> **@rohit3a:** if you do everything theo says in this thread, you will have

> **@aijoey:** "Claude Code was the main problem: none of the machines had a limit set, so it was using its default and deleting transcripts after 30 days."

## Implications
- **Agent workflows:** the thread treats leftover usage as a chance to run audits that produce ranked pull requests, with measurement, risk labels and human approval before closing issues or merging risky changes.
- **General 3D and game dev:** the performance hunt explicitly covers rendering, startup and memory, and asks for tests under bad conditions, which maps to game clients and heavy scenes.
- **Blender/Unity:** the same audit pattern can be pointed at editor scripts, import pipelines or play-mode startup, as long as before-and-after timings are required.
- **Model compression:** keeping months of agent history is framed as the input for later evals, so retention settings affect whether failure cases can be recovered.
- **Experiment:** run only the history-retention check and the slow-tool-call audit on one repository, and compare tool-call wait time and whether older transcripts are still present after a week.

## Tags
`claude-code` `agent-workflow` `prompts` `evals` `ci` `testing` `performance` `code-quality` `productivity`
