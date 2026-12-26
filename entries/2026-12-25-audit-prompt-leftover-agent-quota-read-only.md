# An audit prompt for leftover agent quota: read-only review, permission to find nothing, and checks before cleanup

**X post:** https://x.com/alikhallad/status/2136436584711078005  
**Author:** Ali (@alikhallad), building products and custom solutions, bootstrapping, and a WordPress expert at Codeable, per the X bio · posted 2026-12-25 (UTC) · 69 likes, 22 replies  
**Source:** the post, the author's reply containing the full audit prompt, and replies

## What it is
Ali quotes Theo's post about using a Claude reset and says most prompts shared to spend leftover Claude limits will wreck a codebase. The argument is that telling an agent to keep hunting for large wins and to auto-merge easy fixes does not stop when the code is fine. The agent invents changes, deletes code it did not realise was wired up dynamically, and opens low-quality pull requests. Ali says that after auditing about 6,000 commits on an agent-built codebase, 63% of them were fixing earlier mistakes, with the same problems and broken rules repeating. Those failure patterns were turned into one audit prompt aimed at slop, dead code, real performance or cost bottlenecks, and bad tests, and at locking in checks so later agents stop repeating them.

The post lists six safeguards. The audit may report that there is nothing worth fixing, so it does not invent optimisations to satisfy the request. Before calling code dead, it checks dynamic imports, hooks, build and guard scripts, and git history, because code only called by tests can be a feature an earlier refactor broke. Recurring mistakes are meant to become checks in existing pre-push and CI hooks, because rules written in CLAUDE.md get ignored after a few sessions. Findings and snapshots go in a temporary folder outside the repository, and the audit is not supposed to touch uncommitted work from other sessions or live or staging databases. It stays read-only until the person chooses which items to fix. After an approved refactor, a separate before-and-after pass compares old and new code without being told the conclusion.

The author posted the full prompt in a reply and says it works with Claude Code, Codex and Antigravity. The prompt casts the agent as a principal architect doing a read-only audit. It asks for reconnaissance of instruction files and recent fix or revert commits, then four tracks: slop, dead code and duplication; cost, performance and the development loop; tests and verification; and recurring agent mistakes that should become machine checks. A disproof pass tries to rule out each candidate, including dynamic dispatch, framework hooks and git history, and uncertain items are left alone. The report is a phased plan with stable item IDs, evidence, expected win, risk and what could break, and execution waits for explicit approval. Later steps ask for characterization tests before refactors, replacement in the same change rather than parallel old and new paths, and a blind comparison of behaviour before and after.

Replies agree that leftover quota is a poor reason to keep changing working code, and that permission to find nothing matters because a hunting instruction invents work. One reply says turning recurring mistakes into CI checks is what stuck, because folder rules in CLAUDE.md were skipped, and asks whether the audit checks module boundaries. Another asks what the top repeated offender was, and whether a CI check stopped it or agents found a new way to make the same mistake.

## Thread highlights
> **@alikhallad:** Everyone's sharing prompts to "burn your Claude limits" before they reset. Most of them will just wreck your codebase.

> **@alikhallad:** After auditing ~6,000 commits on an agent-built codebase, 63% of them were just fixing earlier mistakes.

> **@zelong1222:** Letting it find nothing is the part I'd keep. Tell an agent to keep hunting and it starts inventing work.

> **@heimannjanm:** yeah turning recurring mistakes into CI checks is the part that stuck for us too. folder rules in CLAUDE.md kept getting skipped, and an architecture test fails the run when an agent crosses a folder.

## Implications
- **Agent workflows:** spare quota is safer spent on a read-only audit that can return no findings than on an open-ended cleanup that invents changes. Approval before edits, and checks in CI rather than prose rules, are the controls the post emphasises.
- **General 3D and game dev:** an agent asked to improve a game project during leftover quota can delete dynamically loaded assets or scripts; requiring evidence before a deletion is the relevant safeguard.
- **Blender/Unity:** editor scripts and generated tooling can have the same dead-code trap, where a script is referenced only by name or by a test.
- **Model compression:** not discussed.
- **Experiment:** run the audit read-only on one repository an agent has edited, and count how many findings survive the disproof step versus how many are marked uncertain and left untouched.

## Tags
`coding-agents` `claude-code` `audit` `prompts` `code-review` `ci` `agent-workflow` `verification` `refactoring` `codex`
