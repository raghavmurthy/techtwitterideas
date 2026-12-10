# Claude Code drafts feedback reports about its own mistakes, on by default

**X post:** https://x.com/Pirat_Nation/status/2129925142092345754  
**Author:** Pirat_Nation (@Pirat_Nation) · posted 2026-12-07 (UTC) · 5,476 likes, 196 replies  
**Source:** the post, replies, and an explainer page on the feature (https://whichaicoder.com/claude-code-feedback-drafts/)

## What it is
The post reports that Claude Code can write a feedback report for Anthropic on its own when it hits an error or fails a task, using some of the session's tokens, and that opening a report attaches the whole chat session by default. Nothing is sent without approval, and the feature can be turned off in the Claude Code settings menu; the complaint is that it is enabled by default.

The linked explainer adds detail: Anthropic calls it Claude-drafted feedback. Claude writes the draft through a tool in the session when a tool keeps failing, when it cannot do what was asked, or when a mistake is pointed out, and saves it locally; it is only sent if the user chooses to. The feature has existed since a version published in late August 2026, a December release made it fire less often for harmless mistakes, and the docs do not say whether drafting counts toward usage limits (the "few hundred tokens" figure came from the model's own estimate in one session, not a measurement). Besides the settings toggle, it can be switched off in the user settings file or for a single session with an environment variable.

## Thread highlights
> **@Pirat_Nation:** Opening a report automatically attaches your entire chat session by default.

> **@Pirat_Nation:** Nothing is sent without your approval, but devs are questioning why this feature is enabled by default.

> **@botsherpa705:** Small clarification from Anthropic's data-usage docs: the Claude-drafted report just gets queued on your machine. Nothing goes out until you choose to send it, and before sending you pick how much history to include.

> **@TahaJemmali:** funny, i set up the opposite on purpose. every time the ai misreads our code it drops a note in a github issue, and that issue ended up showing me every trap in the codebase

> **@ananya_gc:** a feedback report that attaches your whole session should be opt-in, not something you discover later.

## Implications
- **Audit agent defaults like any dependency:** coding agents ship telemetry-style features that spend context and can bundle full sessions; review the settings menu after each update, especially on projects with unreleased assets or client code.
- **The inverted idea is useful:** having an agent log its own misreads of a codebase (as one reply describes) builds a list of traps that can become tests, lint rules or editor validation, which is cheaper than re-explaining them every session.
- **Token budgets matter on capped plans:** small unrequested tool calls add up across long Unity or Blender automation sessions.
- **Experiment:** in a game project, add a short project rule asking the agent to append a one-line note to a local "agent-traps" file whenever it misreads an API or scene convention; after a week, turn the three most frequent notes into automated checks and compare how often the same mistake recurs.

## Tags
`agent-workflow` `claude-code` `privacy` `telemetry` `settings` `tokens` `testing`
