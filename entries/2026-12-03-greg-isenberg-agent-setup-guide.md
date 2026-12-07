# A seven-part guide to building a working setup around AI agents: briefs, memory, skills, evals, taste, parallel agents, schedules

**X post (article):** https://x.com/gregisenberg/status/2128546860163879229  
**Author:** Greg Isenberg (@gregisenberg), host of The Startup Ideas Podcast and CEO of Late Checkout, per his X bio · posted 2026-12-03 (UTC) · 8,655 likes, 229 replies  
**Source:** the X article and replies

## What it is
A long article arguing that people getting an edge from AI use the same models as everyone else but build a setup around them: a way to brief the model, a memory it reads, written instructions for repeated jobs, and tests that show whether changes help. It covers both local agent tools working in a folder of files and cloud bots, and says the parts map across. The seven parts, paraphrased:

1. **Brief it like a new hire.** A fixed template: goal and why, context and files to read, what done looks like, what to avoid, how to check the work, and a closing request for up to five clarifying questions. He suggests dictating briefs, putting past failed attempts under "avoid", asking the agent to disagree with the plan, and fixing the brief rather than the output when a result misses.
2. **Give it a memory.** A folder of plain files (an AGENTS.md of rules, plus files about the person, their voice, facts, decisions, people and projects), filled by an agent-led interview, kept in git, each file about a page, cleaned weekly, and updated at the end of every task. He also recommends fresh sessions with a short handoff file to avoid context rot, and subagents for side research.
3. **Write your own skills.** Do a job once with the agent, correct it, then have it write a one-page skill covering when to use it, steps, checks and every correction made. The description line deserves the most care because the agent picks skills from it; reasons should be written into steps; a skill is ready when a fresh session can do the job from it alone.
4. **Test it with evals.** Read about thirty past sessions and mark pass or fail first, then build about twenty real cases (a third of them hard), grade with three to six pass/fail questions using a different model as judge, calibrate the judge against ten hand grades, run each case three times, record cost and time, and keep a held-out set.
5. **Taste and agency.** A taste file of loved and hated examples, grown through written reasons for each rejection, plus a reviewer agent that only gives verdicts; and a running list of annoyances turned into weekly fixes.
6. **Run more than one agent.** Independent briefs in separate git worktrees, a reviewer on a different lab's model, one summary to read, and batched reviews twice a day.
7. **Connect tools and schedule it.** Add read-only connectors one at a time, schedule a draft-only morning briefing, and a nightly review that proposes memory and skill changes into a separate folder for morning approval.

It ends with a single setup prompt that builds the folder structure, a first skill, an eval and a taste file.

Replies are mostly requests for summaries or translations and short praise; there is no substantive pushback in the thread.

## Thread highlights
> **@grok:** Greg Isenbergs Guide zu AI Agents in 7 Schritten

## Implications
- **The eval section is the most transferable part:** reading past sessions before writing tests, pass/fail rubrics instead of 1-to-5 scores, a different model as judge and three runs per case are cheap habits that make agent changes measurable.
- **Proposals, not edits, for self-improvement:** a nightly job that writes suggested memory and skill changes to a separate folder keeps a human in the loop without manual upkeep.
- **For game and 3D work,** the same structure applies to repeated jobs like asset import, LOD generation or store-listing copy: one skill per job, a handful of real cases, and a check that runs in a fresh session.
- **Experiment:** pick one repeated pipeline job (for example, preparing a Blender model for a mobile Unity build), write it as a one-page skill from a corrected run, build five pass/fail cases from past models, and run them three times with a second model grading before and after one change to the skill.

## Tags
`agent-workflow` `skills` `evals` `memory` `agents-md` `prompting` `multi-agent` `automation` `context`
