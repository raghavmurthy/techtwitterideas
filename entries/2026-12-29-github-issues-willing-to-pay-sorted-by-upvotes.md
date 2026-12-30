# Finding apps people say they will pay for by searching open GitHub issues, sorted by upvotes

**X post:** https://x.com/a_shimanski/status/2137857024365035644  
**Author:** Artyom Shimanski (@a_shimanski), a founder shipping things, per the X bio · posted 2026-12-29 (UTC) · 806 likes, 38 replies  
**Source:** the post, the author's replies and replies in the thread

## What it is
Artyom Shimanski, writing as @a_shimanski, describes a way to look for product ideas that people have already said they would pay for. The method is to open GitHub issue search and look for open issues containing the phrase "willing to pay", sorted so the issues with the most thumbs-up reactions come first. He says that search returns about 7,100 open issues, most upvoted first, and gives one example: a person wants to pay for a Gantt chart, and 894 people upvoted that request.

In replies he treats the list as a signal rather than a sale, and says the comments are where people say what they need. He also says some of the people in those threads are not developers, and that there is boring work there that still involves real money.

Replies add limits. One reply says the upvotes are for the feature request, while the word "pay" may appear in only one comment, and that the top hit is the core-js maintainer's "So, what's next?" post. The same reply says many of the requests can only be fixed by Microsoft, Anthropic or GitHub. Another reply says about half of a similar search was old. A third reply opened the Gantt thread and says the request is narrower than building a project management app: people want a React component for apps they already have, and the surrounding stack and licence may matter as much as the missing feature. Other replies suggest related phrases, such as "pay for this", "gladly pay", "sponsor this" and "bounty", and one reply points to a dashboard that collected ideas people said they would pay for.

## Thread highlights
> **@a_shimanski:** easiest way to find an app people will pay for:
> **@a_shimanski:** 1. go to GitHub search
> **@a_shimanski:** 2. paste this:
> **@a_shimanski:** is:issue is:open "willing to pay" sort:reactions-+1-desc
> **@a_shimanski:** 7,100 open issues, most upvoted first
> **@a_shimanski:** one person there wants to pay for a gantt chart. 894 people upvoted it

> **@a_shimanski:** true, it's a signal not a sale

> **@a_shimanski:** lol check the comments, people say what they need

> **@a_shimanski:** some of them aren't devs at all

> **@studyhourlabs:** The list is a weak guide to what people will pay for: the upvotes are for the feature request, and "pay" may appear in just one comment. The top hit is the core-js maintainer's "So, what's next?" post, and many others can only be fixed by Microsoft, Anthropic or GitHub.

> **@researcherzt8:** opened the Gantt thread. the request is narrower than "build a project management app": people want a React component for apps they already have. the surrounding stack and licence may matter as much as the missing feature.

> **@sprinkle3333333:** tried this once, half of them were ancient. the gantt one with 894 likes is hard to ignore though

> **@mubaxhar_ali:** Probably these are few more (not tested, used Neon): "pay for this" "gladly pay" "shut up and take my money" "sponsor this" "bounty" "paid version" "commercial license"

## Implications
- **General 3D and game dev:** the same search can be narrowed to game, editor or asset repositories, but the thread does not do that. A highly upvoted request is not evidence that the people upvoting it would pay, and some requests are for a component inside an existing tool rather than a new app.
- **Blender/Unity:** not discussed. Issue threads on Blender add-ons or Unity packages could be read the same way, with the licence and the host tool checked before treating a request as a product.
- **Agent workflows:** an agent can collect open issues that mention willingness to pay, then read the comments to see what is actually being asked for, drop stale threads, and separate requests that only a platform owner can fix. The author's own caution is that the ranking is a signal, not a sale.
- **Model compression:** not discussed.
- **Experiment:** run the open-issue search for "willing to pay" sorted by thumbs-up, open the ten most upvoted threads, and for each one record the date, whether payment is stated by more than one person, and whether the ask is a new product or a missing piece of an existing tool.

## Tags
`product-research` `github` `indie-dev` `market-research` `issues` `startups` `agents`
