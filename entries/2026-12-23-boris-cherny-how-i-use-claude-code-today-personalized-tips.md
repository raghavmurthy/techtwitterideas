# Boris Cherny's "how I use Claude Code today" thread, and a tip to have Claude turn it into advice from your own history

**X post:** https://x.com/daniel_mac8/status/2135834949953434081  
**Author:** Dan McAteer (@daniel_mac8), founder of Attention Heads and columnist at Latent Space, per the X bio · posted 2026-12-23 (UTC) · 3,715 likes, 90 replies  
**Source:** the post, the quoted thread by Boris Cherny (https://x.com/bcherny/status/2135821781680509089), Boris Cherny's replies, and replies

## What it is
Dan McAteer points to a thread by Boris Cherny, who says he created Claude Code in 2024, on how he uses it now. McAteer suggests choosing Opus 5.6 with high reasoning, giving Claude Code the link to the thread, and asking it to read the whole thread and, based on the user's own Claude Code history, suggest ways to become more productive. He says this gave him many useful tips.

Boris Cherny's thread has twelve points:
1. He does 95% of his work in Projects and 5% in Tag, instead of many terminal tabs with several checkouts; Claude orchestrates subagents and asks for help when needed. He notes many colleagues still prefer the CLI.
2. He runs everything in the cloud, which lets Claude run for hours, days or weeks unattended; local sessions remain for local-only tasks.
3. He uses auto mode for everything, where a second Claude decides whether a tool call is allowed, and adjusts permissions when it blocks something wrongly.
4. He gives Claude a way to check its work end to end, such as the iOS simulator, the Chrome extension or a Docker container, ideally through "verify" skills in the codebase.
5. He uses scheduled routines for maintenance such as deleting dead code, fuzzing, fixing flaky tests, speeding up CI, reducing bundle size and updating docs.
6. He states goals without prescribing steps, giving Claude a high-level prompt like a coworker.
7. He gives Claude the tools and MCPs he uses, such as GitHub, Datadog, Slack, BigQuery and Google Docs, so it sees the same context.
8. He documents product principles, design principles and threat models in the repository, noting that threat models stop Claude from being overly conservative.
9. He automates code review, stewarding and approvals, saying Claude's reviews are more thorough than a person's would be.
10. He uses Claude for optimisation, combined with end-to-end verification.
11. He asks for explanatory videos and interactive artifacts to understand new codebases and complex systems.
12. He asks Claude for things that seem too hard, and suggests trying again in a month or two if it cannot do them yet.

In replies, Boris says to start by deleting CLAUDE.md files and other scaffolding and turning off graph MCPs, then add them back only if the model repeats mistakes, because modern models need less of this. He lists three main points: give Claude a way to test the app end to end, make sure it does so, and have it check edge cases with a workflow and the verify skill. He says he no longer uses separate agents and lets Claude figure it out.

Replies to McAteer's post note that tailoring advice to personal history avoids copying rules for problems one never had. Others doubt Claude can read full X threads, question the "100x" wording, or say the method suits someone with abundant tokens.

## Thread highlights
> **@daniel_mac8:** Based on my Claude Code history, give me actionable insights to make me 100x more productive with Claude Code.

> **@bcherny:** This might be the one tip that is still as relevant today as it was a year ago.

> **@bcherny:** Start by deleting your CLAUDE.md’s and other scaffolding, and turning off graph MCPs. Then see how the latest model does. Introduce it back bit by bit if you see Claude making the same mistakes repeatedly.

> **@aixmatteo:** the based on my history part is what makes it work / most ppl copy someone's setup and end up with rules for problems they never had

## Implications
- **Agent workflows:** the thread shifts from detailed instructions and heavy scaffolding toward goals, verification and fewer rules; advice is more useful when filtered through actual session history.
- **Verification:** end-to-end checks through simulators, browsers or containers recur as the central tip.
- **General 3D and game dev / Blender/Unity:** simulator-based verification is relevant to game builds, where an agent can run the game and inspect results.
- **Limits:** X threads may not be readable by every coding agent, as one reply says, so pasting the thread text may be needed.
- **Experiment:** ask a coding agent to review recent session history against the twelve tips, pick the two suggestions that address repeated mistakes, and compare task completion before and after for a week.

## Tags
`claude-code` `agent-workflow` `verification` `skills` `coding-agents` `productivity` `mcp` `automation`
