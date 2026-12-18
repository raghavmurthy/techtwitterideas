# Rethinking Claude Code best practices: move steering, approval and checking from the prompt into the repo setup

**X post:** https://x.com/ClaudeDevs/status/2133677663692947473  
**Author:** ClaudeDevs (@ClaudeDevs), official updates for developers building with Claude, per the X bio · posted 2026-12-17 (UTC) · 12,542 likes, 316 replies  
**Source:** the post, replies in the thread, and the linked blog post by Lydia Hallie, published 2026-12-16 (https://claude.dev/blog/rethinking-claude-code-best-practices/)

## What it is
The Claude developer account announced a deep dive on how working with Claude Code changes "as the models get better and sessions run much longer", and on how to set up a repo "so you can trust the work you get back". The article's thesis is that best practices "moved from the prompt to your setup": older advice assumed a person was in the loop to steer, approve, say no, check output and start sessions, which is no longer feasible when sessions run for hours and many run at once. Wherever a person steps out, the model, the harness or the environment has to take over.

The article is organised in four parts:

- **Steering: remove unnecessary instructions.** Outdated CLAUDE.md content can work against current models, such as all-caps IMPORTANT rules that get applied too widely, folder tours, "think hard", and old fixes for past mistakes. It suggests a prompt-audit command to propose edits, keeping only what Claude cannot see from the code, giving a reason for rules that stay, and turning rules that must never be broken into deny rules, hooks or CI checks.
- **Approving: let auto mode approve commands, add deny rules and sandbox.** Auto mode uses a separate classifier to allow safe commands and block things like an unrequested force push. The article cites an August study in which 1,053 paid testers had one permission prompt swapped for a clearly dangerous command: about 14% of people caught it, while auto mode blocked 89%. It notes the planted commands show which is better at catching one, not how often such commands occur. It warns that old broad allow rules can skip the classifier, recommends deny rules for what cannot be undone (reading secret files, discarding uncommitted work, merging, publishing), and explains that deny rules only match command text. The built-in sandbox limits which files and hosts commands can reach, but the article says it is not a security boundary. For long sessions it recommends cloud sessions on a fresh machine without local secrets, with limited network access and API keys stored as network secrets.
- **Checking: add checks Claude has to pass.** Write acceptance tests before code changes, favour end-to-end, property and differential tests over unit tests alone, and add a verify skill for running the app as a user would. A Stop hook can run the checks when Claude tries to finish and send it back if they fail. CI should run the same check script on every PR, with CODEOWNERS protecting the files that decide what passes, and a separate Claude session should review each PR first.
- **Orchestrating: let one session start the others.** A coordinator session can split work and start cloud threads. The article notes that cloud Project threads do not read the repo's deny rules and hooks, so CI and project instructions have to cover that gap. It closes with a setup prompt that audits a repo against ten points and fixes gaps on a new branch.

## Thread highlights
> **@ClaudeDevs:** As the models get better and sessions run much longer, the way we work with them in Claude Code changes too. We've written a deep dive on what that looks like in practice, and how to set up your repo so you can trust the work you get back.

> **@CurtisH58241337:** So, should u just post the entire 12k page article into a Claude code CLI window and tell it to fix itself using the following guidelines and then paste the whole thing?

> **@Aisuperai:** After a 3-hour agent session, I want a boring handoff: the exact commit, the CI run for that commit, and what's still untested. "All tests passed" is a lovely sentence. A link is better.

> **@bhiduboi:** Put the stop rules in the repo, not the prompt. Name the test command, the files it cannot touch, and what counts as done. Long sessions drift when done lives only in chat history. A checklist file the agent rereads every hour fixes most of it.

> **@HelixAi77:** I like a repo where I can run the new test against the old code in one command. Watching it fail for the right reason saves me a lot of reading after a long session.

## Implications
- **Agent workflows:** treat instructions as suggestions and enforcement as configuration. Anything that must always happen belongs in a hook, a deny rule or CI, not only in CLAUDE.md or the prompt.
- **Safety:** review old allow rules, keep secrets out of the agent's reach with deny rules and the sandbox, and remember that cloud Project threads may not carry repo-level rules.
- **Verification:** acceptance tests written before the change, a verify skill, a Stop hook and identical CI on every PR give long unattended runs a definition of done that does not depend on the agent's own claim.
- **Game dev and 3D:** the same pattern applies to agent-built games: a check script that builds the project and runs headless play or screenshot checks, protected by CODEOWNERS so the agent cannot quietly weaken it.
- **Experiment:** on one repo, run the article's setup prompt in audit-only mode, pick the three riskiest gaps it lists, fix them on a branch, then hand a cloud session one bounded task and check whether the returned PR includes the check output and the commit it ran on.

## Tags
`claude-code` `claude` `agent-workflow` `claude-md` `security` `sandbox` `hooks` `ci` `verification` `long-running-agents`
