# Jane Street's Socratic tutor skill with Gemini: learning by being questioned one step at a time

**X post:** https://x.com/KyrieBlunders/status/2132119732816105748  
**Author:** Vishal (@KyrieBlunders), kernel developer and machine learning engineer at Sync Labs, per the X bio · posted 2026-12-13 (UTC) · 3,146 likes, 38 replies  
**Source:** the post, the author's replies and replies from others

## What it is
A recommendation for using a Socratic tutor skill published by Jane Street in its public agent skills repository (linked by the author in a reply: https://github.com/janestreet/agent_skills/tree/master/socratic-tutor) together with Gemini. The author says that with this skill the model does not lecture but questions the learner, one question at a time, first about things they thought they knew and then about gaps they did not know they had, until the topic is well understood. The closing remark jokes about levels being "earned, not given".

In replies the author says the combination works best when the learner already has slight familiarity with the topic, and that most learning work could move to Gemini without completely dropping Claude. Other replies agree the approach is not just hype and works best with some prior familiarity, one person found Gemini's explanations clearer than Claude's even after cleanup prompts, and another points to a separate learning harness project.

## Thread highlights
> **@KyrieBlunders:** it doesn't teach you, it interrogates you. one question at a time about things you thought you knew, then things you didn't know you didn't know, until it's like the back of your hand.

> **@KyrieBlunders:** slight familiarity with the topic and gemini drilling you to answer questions, this alone will teach your a lot

> **@adarsh4312:** Yeah it is not even hype, but i think it is best used when you have slight familiarity with concepts and need depth

## Implications
- **Learning technical topics:** a questioning tutor can expose shaky understanding of engine internals, rendering or model compression better than a summary.
- **Agent workflows:** skills are portable instructions; the same skill can behave differently across models, so compare before adopting.
- **Blender/Unity:** useful for checking understanding of concepts such as transforms, lighting or garbage collection before relying on generated code.
- **Experiment:** pick one topic with some familiarity, such as Unity's rendering pipeline, run a Socratic session on two models, and afterwards answer a short quiz to compare retention.

## Tags
`skills` `learning` `gemini` `agents` `workflow`
