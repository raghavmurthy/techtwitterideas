# Blind code review: Opus 5.6 and GPT-6.3 Astra picked their own code in 15 of 18 verdicts, while Gemini 4 Neon did not

**X post:** https://x.com/AdamHoltererer/status/2138357600815301029  
**Author:** Adam Holter (@AdamHoltererer), whose X bio says taking dominion of AI at SemiAnalysis · posted 2026-12-30 (UTC) · 1,080 likes, 77 replies  
**Source:** the post, its chart, and replies

## What it is
Adam Holter reports a small blind code-review test and concludes that Opus and Astra almost always pick their own code, so a real review should use a different model from the one that wrote the code.

The chart is titled "Blind code review: whose code each AI picks". It covers 6 Python tasks, with the three solutions anonymized as A/B/C and shown in all 3 rotations, for 18 verdicts per reviewer. The reviewers and writers are Opus 5.6, GPT-6.3 Astra and Gemini 4 Neon. The footer calls it his own test on Dec 30, 2026, run at medium effort, anonymized and position-balanced. The chart treats 33% as the unbiased rate for picking one's own code.

When Opus 5.6 was the reviewer, it picked code written by Opus 5.6 in 15 of 18 verdicts (83%), code written by GPT-6.3 Astra in 3 of 18 (17%), and code written by Gemini 4 Neon in 0 of 18. When GPT-6.3 Astra was the reviewer, it picked its own code in 15 of 18 (83%), Opus code in 3 of 18 (17%), and Neon code in 0 of 18. When Gemini 4 Neon was the reviewer, it picked Opus code in 5 of 18 (28%), Astra code in 8 of 18 (44%), and its own code in 5 of 18 (28%). The summary line reads: picked own code, 33% = unbiased: Opus 83%, Astra 83%, Neon 28%.

The post itself is short. It states the Opus and Astra result and the recommendation to review with a different model. It does not describe the six tasks, the review prompt, or how a "pick" was scored beyond what the chart labels.

Replies question the sample: six tasks and 18 verdicts per reviewer, with requests for larger samples and more kinds of coding work. One reply says the Gemini row is the more interesting part, because switching models is not enough if the reviewer itself is a poor judge. Another says a different model helps with self-grading bias, but the same context and the same prompt can still share blind spots, and a reviewer who knows the module can catch what the spec never mentioned. Others say they already use a second model family to double-check a plan or a larger change.

## Thread highlights
> **@AdamHoltererer:** Opus and Astra almost always pick their own code in a blind review. If you want a real code review, use a different model than the one that generated it

> **@integralmage:** Can we do some experiments with much larger sample sizes and variety of coding tasks

> **@AITestDesk:** The Gemini result is probably the most interesting part for me. It suggests using a different model to review the work might not be enough on its own. Which model you choose as the reviewer matters too

> **@PhilsInsight:** A different model helps with self-grading bias. Same context and same prompt still give the same blind spots, though. A reviewer who knows the module catches what the spec never mentioned.

> **@laverty_sean:** I try to triangulate on larger MRs by using two models from different families to each provide a review. Having a model review code from the same fam is equivalent to human self review.

## Implications
- **General 3D and game dev:** if an agent writes gameplay or tool code and then reviews it, this test suggests the review can favour the writer's own solution. A second model from another family is a cheap extra check before a change lands, with the caveat that this was six Python tasks.
- **Blender/Unity:** the same pattern applies to generated editor scripts and gameplay code: do not treat the generating model's approval as an independent review.
- **Agent workflows:** route review to a different model than the author, and still check the result against tests or a person who knows the module. The chart also shows the reviewer choice matters: Neon picked its own code at about the unbiased rate, and neither Opus nor Astra picked Neon code at all.
- **Model compression:** not discussed.
- **Experiment:** take six small functions written separately by two different models, hide which model wrote each, and have each model choose the better solution across position swaps. Compare how often each reviewer picks its own code against a one-in-three baseline, then repeat with a third model as reviewer.

## Tags
`code-review` `verification` `opus` `agents` `coding-agents` `benchmark` `model-comparison` `agent-workflow`
