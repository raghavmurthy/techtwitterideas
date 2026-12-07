# A prompt that audits agent-facing docs, converts rules into checks, and ablation-tests what's left

**X post:** https://x.com/poteto/status/2128595523787431957  
**Author:** lauren (@poteto) · posted 2026-12-03 (UTC) · 10,311 likes, 265 replies  
**Source:** the post, the post it replies to (https://x.com/poteto/status/2128593148456898836), and replies

## What it is
The author argues that most unstructured text in a codebase (AGENTS.md, skills, editor rules, architecture docs) is a liability for coding agents: if you run evals you may find it hurts model performance, and it is better to make things obvious in code so no prose is needed. She then shares a long prompt that tells an agent to prove this empirically on a repo. Paraphrased, it has four stages:

1. **Inventory.** List every doc, rule and skill file with its byte size, and sort each claim into three buckets: restates code or types (delete), mechanically enforceable (turn into a lint, compiler check, typed API or test, then delete the prose), or an irreducible judgment call (keep only if concise).
2. **Prune and enforce.** Move enforceable rules into CI first, delete dead prose, and shrink root instructions to what automated checks cannot catch.
3. **Blinded ablation eval.** Pick one or two real tasks with an objective rubric, pre-register a prune rule before running (her example: drop the larger text set unless its median beats the smaller set by at least 2 points), and run 3 fresh replicates per condition on clean commits that differ only in the text: full instructions, domain-only instructions, and minimal root instructions with no skills. Audit transcripts for which files were actually opened, and grade blinded diffs and built artifacts with a separate judge model plus automated probes.
4. **Report and delete.** Publish a scorecard of which docs were never opened and where extra text helped or hurt, delete whatever fails the prune rule, and turn recurring failures into tests or lints rather than new prose.

In replies, one user who ran the prompt on a mature codebase reported blind spots; the first fix they suggest is to keep repo-development guidance separate from prompt and skill files that an app ships to its own users, so the audit doesn't prune shipped product assets. Most other replies are people forwarding the prompt to their own agents.

## Thread highlights
> **@poteto:** increasingly feel like most if not all of the unstructured text you have in your codebase is a liability

> **@poteto:** if you're being disciplined about it you should run evals. you may be surprised to see that it can hurt model performance

> **@poteto:** much better to make it obvious in code so no text is needed

> **@ILL_3306:** Great prompt, but running it on a mature codebase exposed three blind spots worth patching in the instructions

## Implications
- **Instruction files have a measurable cost:** every line in an always-loaded rules file competes for context, so treat it like code with tests rather than a growing wiki.
- **Unity and Blender projects fit the "convert to checks" step well:** naming rules, folder layout, import settings and scene conventions can become editor validation scripts or CI checks instead of prose an agent may skip.
- **Pre-registering the prune rule** keeps the eval honest; without it, it is easy to keep the docs you like.
- **Experiment:** take one real task (for example, adding a new UI screen in a Unity project), run it three times with the full rules file and three times with a minimal one on identical commits, grade the diffs blind with a different model, and delete any rule section that doesn't move the median score.

## Tags
`agent-workflow` `agents-md` `evals` `linting` `testing` `skills` `context` `code-quality` `unity`
