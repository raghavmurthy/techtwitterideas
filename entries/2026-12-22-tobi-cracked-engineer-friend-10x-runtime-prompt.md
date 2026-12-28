# Tobi's "cracked engineering friend" prompt: ask for a 10x runtime gain, and a reported 6x result

**X post:** https://x.com/shenpengwdh/status/2135331293139198435  
**Author:** 沈鹏, Peng Shen (@shenpengwdh), founder of Waterdrop and co-founder of Meituan Food Delivery, per the X bio · posted 2026-12-22 (UTC) · 8,030 likes, 105 replies  
**Source:** the post, the attached interview clip, and replies

## What it is
Peng Shen shares a prompt that Shopify CEO Tobi Lütke (@tobi) had described using. Shen calls it a case of "wish-making" programming: tell the model that a very capable engineer friend looked at the work and said runtime could be 10 times faster, that the speedup cannot be found, and ask for help. Shen says the model's reply was an apology that 10 times was not possible, and that it had improved the speed by 6 times.

The post also points to lauren (@poteto), who has said requests to AI should be a bit fantastical, such as asking for 100 times the speed, or for half the code to be deleted while keeping every feature. Shen asks whether others have tried prompts like this, says the plan is to try it, and invites people to share prompts.

The attached clip is an interview with Tobi, with Chinese and English subtitles. He introduces another prompt along those lines. He recounts saying that a really capable engineering friend looked at the code and said there was a 10x improvement in runtime speed. After a while, the reply is that it cannot find it, and is sorry. He then says the result ended up six times faster, in a place that did not seem to have room left. He calls this insufficiently ambitious prompting, says the situation is becoming more common, and states the core point: asking someone to do a particular thing is different from handing over a problem and letting them solve it, which can produce a result that could not have been imagined.

Replies split between enthusiasm and caution. One says the useful part is a concrete target plus a bit of provocation, and that similar wording made a model look for bottlenecks and change algorithms, more than a plain request to optimise. Another says the goal can be a wish, but acceptance cannot: run a benchmark and record timings before and after before claiming a multiple. Another reports trying a similar wish and getting a result that was twice as slow, and now wants the bottleneck explained before changes. Another says to state the outcome, not the steps.

## Thread highlights
> **@shenpengwdh:** 刷到Shopify CEO @tobi 分享了他最近常用的prompt，哈哈，怎么不算“许愿式编程”的成功案例呢

> **@shenpengwdh:** “Hi，我一个特别厉害的工程师朋友看了我们这摊东西，说运行速度能提升10倍，我怎么都找不到。你能帮忙吗？”

> **@shenpengwdh:** 结果AI的回复是：“抱歉，10倍做不到，只提升了6倍”

> **@yl72195:** 目标可以许愿，验收可不能许愿。先跑个基准、记下改动前后的耗时，再谈快了几倍，才分得清 AI 是真把性能榨出来了，还是只换了个说法。

> **@wushuiwang:** 哈哈这个许愿我也干过 对着AI说朋友说能快十倍 结果它给我改完慢了两倍 我现在不敢这么许愿了 先让它把瓶颈说清楚再动手 不然纯靠气氛编程

## Implications
- **General 3D and game dev:** a frame-time or load-time target stated as an outside claim, rather than a list of edits, may push an agent to look for structural costs. The reported 6x is Tobi's anecdote, not a measured result in this thread.
- **Blender/Unity:** the same framing could be tried on a slow editor script, bake, or scene load, but only against a recorded baseline, because replies report both large gains and a slowdown.
- **Agent workflows:** the clip's distinction is between specifying the steps and handing over the problem. Pair an ambitious target with a check that the behaviour is unchanged.
- **Model compression:** not discussed. Runtime speed is the subject, not model size.
- **Experiment:** time one slow script, ask an agent for a 10x runtime improvement using the "engineering friend" framing, then rerun the same timing and the existing tests, and keep the change only if it is faster and still correct.

## Tags
`prompts` `prompting` `performance` `coding-agents` `agents`
