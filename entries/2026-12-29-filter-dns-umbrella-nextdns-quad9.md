# Filter DNS as a daily security step: Cisco Umbrella or OpenDNS, NextDNS, and Quad9

**X post:** https://x.com/mlosap/status/2137969340271989192  
**Author:** mlo (@mlosap), CISO at Palantir, with opinions described as his own in the X bio · posted 2026-12-29 (UTC) · 7,609 likes, 261 replies  
**Source:** the post, the post it replies to, and replies

## What it is
mlo starts a daily series of cybersecurity advice, one post a day, in response to calls for help received over the previous week. The opening post says the tips are in no particular order of importance. This post is marked 2/2 and gives the first tip: filter DNS.

The recommendation names Cisco Umbrella / OpenDNS, NextDNS and Quad9. The author says filtering is easy to set up and disrupts a lot, calls it the best value for the effort, and suggests buying the subscription, turning on the security features, and ingesting the logs. The post does not compare the three services, list which threats DNS filtering blocks, or give setup steps.

Replies add practical notes rather than a rebuttal of the tip. One says to put Quad9 on the router so every device at home gets it. Another says a walkthrough was enough to set it up on a Mac and an iPhone. A further reply says DNS filtering is useful but needs an exception path, recalling a case where an inference domain was blocked incorrectly. Those are replies, not the author's follow-up; the author's own posts in the thread are the series opener and this DNS tip.

## Thread highlights
> **@mlosap:** I'm going to post daily cybersecurity advice. One post a day - something you can do to strengthen your posture. This is in response to the number of calls for help I've gotten over this last week. They're in no particular order of importance but provide value in some way. 1/2

> **@mlosap:** 2/2 Today - Filter your DNS. Cisco Umbrella / OpenDNS NextDNS Quad9 Its easy to set up and distupts SO much. Easily best value for your buck... Buy the subscription, flip on the security features, ingest logs and profit.

> **@hussainasgharsk:** put quad9 on the router, then every device at home gets it

> **@henryzom:** The DNS filtering does but we need an exception mechanism because I distinctly remember an occasion where opencode inference domain was incorrectly blocked.

## Implications
- **General 3D and game dev:** not discussed directly. A studio or solo setup that already logs network traffic can add DNS filtering as a low-effort control, with a way to allow a domain that was blocked by mistake.
- **Blender/Unity:** not discussed.
- **Agent workflows:** agents and coding tools call external domains. A reply notes that a filtering service can block a legitimate inference domain, so logs and exceptions matter if filtering is turned on around those tools.
- **Model compression:** not discussed.
- **Experiment:** turn on DNS filtering for one machine or router, enable the security features, and review a day of logs. Note any blocked domain that a coding tool or game service actually needed, and record how an exception would be added.

## Tags
`security` `dns` `checklist` `ops`
