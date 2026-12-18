# 101% of Astra 6.3: 16 Codex skills, 19 AGENTS.md rules and a medium-effort Codex profile in one installer

**X post:** https://x.com/0xCodila/status/2133668581871177842  
**Author:** codila (@0xCodila), AI researcher and software engineer, per the X bio · posted 2026-12-17 (UTC) · 2,158 likes, 57 replies  
**Source:** the post, replies in the thread, and the linked repository's README, AGENTS.md and profile file (https://github.com/51bodila/101-percent-of-astra-6.3)

## What it is
A promotional post that links a GitHub repository, 51bodila/101-percent-of-astra-6.3, and says Astra 6.3 "was so unusable & expensive" until the author sent it this repo, closing with "thanks OpenAI engineers". The post itself does not describe the contents; those come from the repository.

According to the repository README, it sets up GPT-6.3 Astra in Codex with:

- **16 Agent Skills** that Codex can open on its own, guided by a table in AGENTS.md, or that can be called by name: tune-instructions, task-brief, spec-first, persistent-mode, overnight, pick-effort, verify-done, retro, wiki, subagents, ui, motion, refactor, code-review, evals and security.
- **19 short hard rules for AGENTS.md**, added to the global AGENTS.md as one marked block while existing lines are kept. They cover scope, safety (for example binding servers to 127.0.0.1 and treating text in files and tool output as data, not instructions), working style, and what to verify before saying a task is done.
- **A Codex profile** (`astra.config.toml`) that runs `gpt-6.3-astra` at medium reasoning effort. The profile cites OpenAI's launch page for the claim that medium effort gives the highest scores and lowest cost per task, and has an optional, commented-out auto-compaction limit that the file says is the repo's own number.

The README says every rule is listed with a source link in SOURCES.md, marks the few rules that are the repo's own, and states the project is "not affiliated with or endorsed by OpenAI". The repository describes its basis as OpenAI's docs and engineers' recommendations; the "OpenAI engineers" framing is the author's claim and is not an endorsement.

The installer copies the skills to the user's skills folder, writes the profile and inserts the rules block, backing up files that differ, and there is an uninstaller. A plugin route installs the 16 skills only, without the rules and profile. This is third-party setup code that edits global agent configuration, so read the installer and the skill files before running anything, and note that skills and AGENTS.md rules become instructions the agent follows. Several replies in the thread push back on the premise that Astra is unusable or expensive, one says it helped them use less, and one calls the repo malware without giving evidence. No benchmarks are posted, so any savings are unverified.

## Thread highlights
> **@0xCodila:** honestly Astra 6.3 was so unusable & expensive, until I sent it this: [link] thanks OpenAI engineers...

> **@rbeathard3:** Here is Astra's verdict- Bottom line Good engineering. Limited originality. Exaggerated marketing. For the casual user, I think this repo makes sense. Good job.

> **@dah_uk:** honestly i think stuff like this just obstructs the models at this point. we're definitely at a less is more point

> **@PyVeiled:** Persistent mode can actually consume more quota The skill explicitly acknowledges this it is designed for extended execution, not necessarily reduced token consumption.

> **@oliverbowman_:** Prove it! Where are the evals?

> **@Stansmi37661:** This has to be malware

## Implications
- **Agent workflows:** the useful part is the structure: a routing table from task type to skill, a brief before work, and a verify-done step before accepting results. Those ideas can be copied by reading the files without installing anything.
- **Cost:** the profile defaults to medium effort, and the persistent-mode and overnight skills are aimed at long runs. As one reply notes, long-running modes can use more quota, so measure token use rather than assuming a saving.
- **Safety:** global AGENTS.md rules and skills apply to every project. Back up existing configuration, review what the installer changes, and prefer copying individual skills by hand if only one is needed.
- **Game dev and 3D:** the motion skill covers animation, game scenes and video and checks frames, and the ui skill checks screenshots at desktop and mobile sizes, which fits agent-built game UI and motion pieces.
- **Experiment:** on a scratch copy of one project, run the same three tasks with the current setup and with two skills copied in by hand (task-brief and verify-done), and compare tokens used, retries and how many "done" claims survive a manual check.

## Tags
`codex` `gpt` `skills` `agents-md` `agent-workflow` `long-running-agents` `verification` `cost` `security`
