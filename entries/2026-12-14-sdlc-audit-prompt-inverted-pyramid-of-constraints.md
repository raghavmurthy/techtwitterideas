# An SDLC audit prompt for coding agents: an inverted pyramid of constraints, self-verification and rule ablation

**X post:** https://x.com/ericzakariasson/status/2132605256504955043  
**Author:** eric zakariasson (@ericzakariasson), tinkering at SpaceXSI, previously at Cursor, per the X bio · posted 2026-12-14 (UTC) · 4,445 likes, 159 replies  
**Source:** the post, the guide it quotes (https://x.com/build/status/2132587857533690062) and replies

## What it is
A long prompt for asking a coding agent to audit and redesign how a repository supports agent-written software, so agents can ship without a person supervising every attempt. It quotes a guide on redesigning the software development lifecycle for agents. The prompt frames the repository as the memory future agents inherit and verification tools as their hands and eyes, and offers optional context (recent agent mistakes, painful subsystems) and a mode: audit only, audit and propose a plan, or audit and implement quick wins.

Its core idea is an "inverted pyramid of constraints" that pushes recurring guidance to the strongest enforcement available:

1. Codebase architecture and APIs, so the right approach is natural and the wrong one hard to express.
2. Static analysis, types, linters and CI gates that mechanically reject defined anti-patterns.
3. Agent rules and skills (AGENTS.md, editor rules, CLAUDE.md), kept for genuine judgement calls because prose can be ignored and goes stale.
4. Human review comments, described as ephemeral and unscalable.

The audit phase asks the agent to inspect the real codebase, history, CI and test setup, citing file paths and counts. It looks for suppressions and error-prone APIs that agents copy, traces recent mistakes to the examples that caused them, and finds foundational cleanups. It checks whether agents can actually run the software and observe results, preferring a small driving CLI and a concise feature map, and asks for evidence suited to the domain, such as screenshots and traces for UI, golden fixtures for pipelines, or telemetry for services. It suggests formal verification or property testing only for state-heavy flows and core algorithms, audits agent rules for stale or contradictory instructions, proposes ablation tests for costly rules, and designs one small feedback loop where recurring failures feed back into fixing examples, APIs and checks.

The execution rules say to specify the evidence before the fix, remove all existing violations when adding a lint rule, never add prose when a mechanical check works, cold-start test new verification tooling, and ship in small slices. The deliverable is a file-referenced report ending in three to five prioritised tasks.

Replies mostly agree with moving recurring rules into CI and linters. One points out that the audit report is itself an agent claim and needs the same checking, since invented file citations could be approved faster than vague ones. Another notes that rules pile up after failures and suggests writing the reason next to each rule.

## Thread highlights
> **@ericzakariasson:** mechanical constraints beat repeated review comments.

> **@ericzakariasson:** Human review comments. Ephemeral and unscalable; never leave a recurring correction here.

> **@chaitanyamel:** The Inverted Pyramid of Constraints makes sense: move recurring AGENTS.md rules into architecture, APIs, CI and linters. Give agents a cold-start verification CLI, then remove stale rules that no longer match the repo.

> **@tienbm92:** The audit is itself an agent claim: Phase 1 asks for file paths and numbers, and nothing checks that the paths resolve or that a command in the transcript produced the numbers.

## Implications
- **Agent workflows:** treat repeated review comments as candidates for lint rules, type constraints or API changes rather than more instructions.
- **Blender/Unity:** game repos can give agents a way to launch the editor or a headless build and capture screenshots, logs or profiler traces as evidence, instead of relying on "tests passed".
- **Verification:** property tests and formal methods are aimed at state-heavy systems; most UI and gameplay glue is better served by cheaper checks.
- **Model compression and context:** fewer, stronger constraints reduce the prose agents must carry in context.
- **Experiment:** run the prompt in audit-only mode on a Unity project, check that every cited file path exists, pick the top recurring review comment, turn it into an editor or CI check, and measure whether agents repeat that mistake over the next ten tasks.

## Tags
`agent-workflow` `agents-md` `verification` `linting` `ci` `static-analysis` `code-quality` `prompting` `coding-agents` `testing`
