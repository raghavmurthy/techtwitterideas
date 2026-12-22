# Four skill-writing tactics from the SKILL.md in Anthropic's open-source Rattle repo

**X post:** https://x.com/daniel_mac8/status/2134066785498357940  
**Author:** Dan McAteer (@daniel_mac8), founder of Attention Heads and columnist at Latent Space, per his X bio · posted 2026-12-18 (UTC) · 318 likes, 14 replies  
**Source:** the post, its four images, and replies in the thread

## What it is
Dan McAteer argues that open-source repositories from AI labs are a goldmine, because a SKILL.md in Anthropic's Rattle repo shows how the engineers building AI instruct the model in a real project. The four tactics are shown in images quoting `skills/rattle/SKILL.md`:

1. **Tell the model how many tries to expect.** The quoted skill says open goals are normal, a missing library lemma is no dead end and should be stated and proved, and that it should expect twenty runs or more; under a time limit it should read the clock instead of guessing. His takeaway: if a task usually takes 20 attempts, tell the agent that before it gets stuck on attempt 3.
2. **Spell out how it could cheat.** The skill forbids getting a pass by weakening a contract, strengthening a requirement, or adding axioms or unproved assumptions unless asked, and asks the model to say which goal is open and why if a claim can't be proved. His takeaway: write down what the agent could change to get a passing score without doing the work.
3. **Break it on purpose.** The skill says a contract can be too weak and still prove, so each case should be covered and then the body broken on purpose to check the build refuses it. His takeaway: introduce a bug the tests should catch and see whether they still pass.
4. **Show it what to copy.** The skill includes a table mapping task types (claims about standard input and output; recursive enums, parsers and compilers; a type with an invariant and a model) to example files in the repo to start from. His takeaway: pick three recurring tasks and point the agent at the best example of each in the repo.

## Thread highlights
> **@Lucas_xhub:** A lab's SKILL.md is the cheapest code review there is: you see what they had to forbid, not just what they ask for. The description line matters most to me — when it fires, not what it does. A vague trigger runs the right skill on the wrong task.

> **@CristiVlad25:** best if you have a monitor outside of it to check compliance and course correct.

> **@ai_founder_ks:** This is a goldmine. The labs are literally publishing their agent instructions now. The "spell out how it could cheat" one is my favorite - that cheat list is basically your audit trail.

## Implications
- **Agent workflows:** these are cheap additions to any skill file: an expected attempt budget, an explicit list of shortcuts that don't count, a deliberate-break check, and pointers to good examples.
- **Verification:** listing the ways an agent could fake success pairs well with an outside check, since instructions alone don't guarantee compliance.
- **Game dev and 3D:** the same pattern fits asset or scene tasks, for example naming shortcuts such as lowering render settings or hiding missing parts, and pointing at one approved asset as the example to copy.
- **Model compression:** not addressed in the post.
- **Experiment:** add an "expected attempts", a "doesn't count as done" list and one example file reference to a skill used for a repeated task, then compare how often the agent stops early or passes by weakening the check, over five runs.

## Tags
`skills` `claude` `anthropic` `agent-workflow` `verification` `prompting`
