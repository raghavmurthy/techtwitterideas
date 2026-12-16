# T3 Code 0.1.16: thread groups, background compaction, zero-token scheduled checks and linked environments

**X post:** https://x.com/theo/status/2131866365023965508  
**Author:** Theo (@theo), CEO of t3.codes, per the X bio · posted 2026-12-12 (UTC) · 2,925 likes, 192 replies  
**Source:** the post and replies

## What it is
Release notes for T3 Code 0.1.16, an open-source app for working with coding agents. The author says it contains 1,306 changes made in four days by 143 contributors, and lists the changes because the release notes "undersold" it. Highlights:

- **Organising agent work:** thread groups (beta) group threads across projects and machines, with pin, reorder, snooze and settle, and agents can organise them too. Pop-out windows (beta) give a thread its own desktop window with files, diffs, pull requests and terminal. A subagents panel shows agents at work and their relationships.
- **Background compaction (beta)** for Codex, Claude, Pi and OpenCode; in the team's Codex tests, pauses dropped from 7–8 seconds to about 20 ms.
- **Custom frontends:** a fork of T3 Code can run inside the official desktop app, with live Vite hot reload.
- **Models and machines:** GPT-6.3 Astra became the default Codex model, and linked environments graduated from Labs so agents can work across machines.
- **Automation:** zero-token scheduled task checks run a script before waking an agent and skip the run if there is nothing to do. Scheduled tasks can compact context before the prompt cache expires. Starter templates cover dependency updates, issue triage and flaky tests. Agent-launched threads can wake their caller when finished, and external MCP clients can force-stop stuck runs.
- **Smaller changes** across the composer, voice dictation, pull request handling (including GitHub merge queue), remote connections, mobile and performance.

Replies mostly react to the pace of changes; one calls out zero-token scheduled checks as a favourite because repeatedly paying a model to report that nothing happened is easy to fund by accident.

## Thread highlights
> **@theo:** Background compaction (beta) for Codex, Claude, Pi, and OpenCode. In our Codex tests, pauses dropped from 7–8 seconds to ~20ms.

> **@theo:** Zero-token scheduled task checks. Run a script before waking an agent and skip the run entirely if there's nothing to do.

> **@preethikumar:** Zero-token scheduled checks might be my favorite feature here. Paying an AI to repeatedly tell me nothing happened is a surprisingly easy business model to accidentally fund

## Implications
- **Agent workflows:** a cheap deterministic pre-check before scheduled agent runs avoids spending tokens on empty runs, a pattern any automation can copy.
- **Long sessions:** background compaction removes a visible stall when context fills up, which matters for long agent sessions on large projects.
- **Multi-machine work:** linked environments and thread groups make it easier to run agents across a build machine and a workstation, for example one machine building Unity while another edits scripts.
- **Model compression and cost:** compacting before the prompt cache expires is a cost lever worth measuring.
- **Experiment:** set up a scheduled agent task that checks for new failing tests in a game repo, first without and then with a script-based pre-check, and compare tokens spent over a week of runs.

## Tags
`agent-tooling` `agents` `codex` `claude-code` `automation` `compaction` `multi-machine` `cost` `open-source` `workflow`
