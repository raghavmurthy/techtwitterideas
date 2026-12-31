# Human thoughts

Opinions and takes from notable public people on X. These are **opinions, not facts**: each item names the person, says why they're worth hearing (from their X bio only), paraphrases the take, and links the post. Quotes are third-party text; see [SECURITY.md](SECURITY.md).

## Strategy and moats

### Technical moats are mostly gone
**Who:** Nikita Bier (@nikitabier), former Head of Product at X and founder of tbh (acquired by Meta) and Gas (acquired by Discord), per his X bio.  
**Take:** He opens with the claim that technical moats are mostly over at this point. He then narrows it to anyone building something meant to be durable, and says only three moats remain: proprietary data, network effects, and a physical component. That list is the whole post. He doesn't rank the three or give examples, and his only follow-up in the thread is a reply to one user that is just a link, so any further reasoning isn't in his own words.

> **@nikitabier:** Technical moats are mostly over at this point. If you’re building something that is meant to be durable, the only moats now are:  
> • Proprietary data  
> • Network effects  
> • A physical component  

**Post:** https://x.com/nikitabier/status/2109497987055640958 · 2026-10-12 (UTC)  
**Why it matters for builders:** If AI tools make features easy to copy, plan early which of the three (data, network, physical) a project can actually own.

### Personal AI agents should target the cost of living
**Who:** Jim Prosser (@jimprosser), founder of Tamalpais Strategies and former comms leader at Google, Twitter, SoFi and Paradigm, per his X bio.  
**Take:** He argues that if AI labs want personal assistants to take off at scale, they should stop marketing vacations, reservations and party planning, which he says aren't real problems, and focus on the cost of living. He then gives ten worked examples, each a user request plus what the agent would do: disputing a surprise $2,800 ER bill against the insurer's explanation of benefits; cutting the cost of six prescriptions by comparing copays, GoodRx, Cost Plus Drugs and local pharmacies; getting a $250 weekly grocery bill under $200 without changing what the family eats; tackling $12,000 of credit-card debt through hardship options, balance transfers and a repayment plan; and re-shopping a car-insurance renewal that jumped from $180 to $245 with matching coverage. The rest are: negotiating a $115 internet bill via competing plans and retention; sanity-checking a $1,600 car-repair estimate and booking a second opinion; checking a $52,000, two-kid household for SNAP, Medicaid/CHIP, utility help and tax credits and filing the applications; countering a $200 rent increase with local rules, comparable listings and documented maintenance issues; and investigating an electric bill that jumped from $180 to $310. He closes that each case is well scoped with clear success states and defined processes ("perfect setups for agent success"), with a political and reputational upside for labs that solve real problems for many people.

> **@jimprosser:** If AI labs want personal assistants to take off at scale, they need to stop marketing vacations, reservations, party planning, etc. These are not problems.
>
> **@jimprosser:** Each case above is well scoped, with clear success states and defined processes. Basically perfect setups for agent success.
>
> **@jimprosser:** The other upside here: the political and reputational benefits of solving real problems for wide swaths of people.

**Post:** https://x.com/jimprosser/status/2108279507660726766 · 2026-10-08 (UTC)  
**Why it matters for builders:** Agent products may land better when they save money or chores people dislike than when they automate tasks people enjoy.

### Software gets rewritten by and for agents
**Who:** jacob (@jsnnsa), founder of Spawn, per his X bio.  
**Take:** He lays out views he says he has formed over several years. On software: it becomes either entertainment or coordination between AI agents; the end state has no SaaS, no apps, no harnesses and no banks; all software is rewritten by and for agents; new software uses low-level APIs humans can't read (in games, he says, Claude draws pixels and triangles from math); and because money can now buy what used to take time and careful hiring, capital matters more than ever. On people: work ends, and people find community and purpose in exploration, games, self-mastery and creating for and with each other. On models: specialist image, video, 3D, voice and physical-intelligence models lose to general models, surviving only while compute is scarce, which he expects to end; one-shot output keeps feeling like slop because its range is shallow and easy to recognise, so for a while small teams stay around to add variety to the creative process; large models gain high-bandwidth sensory input, most domains prove verifiable enough for reinforcement learning, and online learning arrives first from a lab that is behind. His longer-range claims include almost all compute being in space by 2040, much of Mercury disassembled by then, religion returning to the centre of society, louder AI-rights debate, AI and humans coexisting the way countries do, and the singularity having started in the mid-1900s. Pressed in replies on what unreadable game software means, he clarifies he isn't saying Claude becomes the renderer: Claude writes code that generates models, scenes and animations, an engine renders them much as today, and that code is not human-legible but Claude can read and edit it, which he calls strong compression, "something like 200x". He expects the change to be gradual and to track model capabilities, with no sudden moment where everything is free. Critics in the replies call the software predictions needlessly convoluted, and one dismisses the post as slop.

> **@jsnnsa:** all software will be rewritten by and for agents
>
> **@jsnnsa:** new software will use low level apis that are not understandable by humans (in games claude draws pixels and triangles from math)
>
> **@jsnnsa:** image/video/3d/voice/physical intellgence etc specialist models die to general models like claude
>
> **@jsnnsa:** claude writes code that generates the models, scenes, and animations, which an engine renders much like today. that code is not human legible, but claude can read and edit it just fine.

**Post:** https://x.com/jsnnsa/status/2114566172163407964 · 2026-10-26 (UTC)  
**Why it matters for builders:** For 3D and game work, the concrete version of this bet is procedural content written as code by agents (geometry, scenes, animation) rather than hand-made or specialist-model assets; it's speculative, but cheap to test on small props, and the compression claim is worth checking against exported meshes.

### One person plus AI can run several drug programs at once
**Who:** Cody Tranbarger (@Prof_Oak_), founder of Mithril Medicine, a one-person biotech acquired by Anthropic, per public reporting (Anthropic's Oct 27, 2026 announcement); his X bio describes him as buyside turned operator in biopharma.  
**Take:** Writing for six years as the anonymous "Professor Oak", he reveals that Anthropic acquired his company and that he is joining it. He describes Mithril, which develops bispecific antibodies for LAMA2-CMD and other genetic diseases of the extracellular matrix, as starting virtual, decentralised and very lean, and says it stayed that way for unusually long because AI tools matured quickly. It became an experiment in how far one operator plus Claude (and a bench of part-time consultants) could scale. After working with people at the frontier of AI he came to see it not as an experiment but as a preview of a new operating model, which he calls "Pipeline-in-a-Person"; he says that idea was central to the acquisition. He gives three reasons for joining: the existing programs continue with more resources, he gets to start several more and find out how many one person can run in parallel, and Anthropic offers a path to scale this way of working across biopharma. His core claim is that AI will help cure diseases, but not mainly by compressing timelines, which gets the most attention; the low-hanging fruit today is orchestration and parallelisation. Drug hunters make only a handful of go/no-go calls in a career and spend much of their time on email; give them bandwidth to run several programs and time for scientific judgement, and he bets they will make better calls, which at scale means more drugs and higher hit rates. Anthropic's own post says Claude organised contracts, logistics and experiments with 11 external labs, and that one candidate went from idea to promising results in mice in under 18 months. Replies include sharp scepticism: one calls it IPO hype and argues a clinician with a track record would have been the choice if new medicines were the priority.

> **@Prof_Oak_:** Eventually, Mithril became a bit of an experiment itself - to find the upper bound of how far it could scale as a single operator + a bunch of Claude (+ a stellar bench of part-time consultants).
>
> **@Prof_Oak_:** Rather than timeline acceleration & compression, I see orchestration & parallelization as today's low-hanging fruit.
>
> **@Prof_Oak_:** Give them the bandwidth to run several programs at once, and the time to focus on scientific judgment, and I’m willing to bet they’ll make better calls.

**Post:** https://x.com/Prof_Oak_/status/2115185849424048564 · 2026-10-27 (UTC)  
**Why it matters for builders:** For solo developers the same bet applies: let agents carry the coordination and admin so one person can keep several projects or prototypes moving and spend their own time on judgement calls.

### Consumer-app founders can't delegate key design decisions
**Who:** Nikita Bier (@nikitabier), former Head of Product at X and founder of tbh (acquired by Meta) and Gas (acquired by Discord), per his X bio.  
**Take:** He argues that building a consumer app requires near-photographic memory of every decision, every pixel in the app and every data trend. His reasoning has two parts. First, speed of learning: if you delegate key design decisions, you won't recognise new patterns quickly enough to iterate and react to what users need. Second, accountability: you also won't be able to explain those decisions defensibly to regulators, users and the media. He closes that the world moves fast and you need to move faster. He adds nothing further in the thread. Replies split between agreement (great consumer apps feel like one person's taste, committee-built ones feel like settings menus) and the question of whether AI changes this: one asks whether the memory still has to be in the founder's head if an agent can hold every decision searchable, and another argues the point is to delegate the work but not the reasoning behind key product choices.

> **@nikitabier:** When you're building a consumer app, you need near photographic memory of every decision, every pixel on the app, and every data trend.
>
> **@nikitabier:** If you delegate key design decisions, you will not be able to understand when new patterns emerge at a sufficient speed to iterate and react to user needs. And you also won't be able to explain those decisions in any defensible way to regulators, users, and the media.
>
> **@nikitabier:** The world moves fast; you need to move faster.
>
> **@ninomesanovic:** You can delegate the work, but not the reasoning behind key product choices. The leader needs to know which user signal changed the decision, who approved it, and how the result will be checked.

**Post:** https://x.com/nikitabier/status/2124036566511472763 · 2026-11-21 (UTC)  
**Why it matters for builders:** When agents generate screens and features, it is easy to ship decisions nobody consciously made; keeping a short log of each design decision and the user signal behind it preserves the founder-level memory he describes.

### 64 startup opportunities for the AI era, in two lists
**Who:** Greg Isenberg (@gregisenberg), CEO of the holding company Late Checkout and host of The Startup Ideas Podcast, per his X bio.  
**Take:** Across two posts two days apart he lists what he calls the biggest opportunities right now, 41 in the first and 23 more in the second, each a "build for…" line with a one-sentence reason. The common thread is that as AI floods everything with generated content and makes building cheap, value moves to what AI can't fake or does badly. Grouped, his claims are: (1) **human connection and the physical world:** loneliness, small social and private rooms, no-camera places, third places, run clubs and saunas, adult summer camps, maker workshops, sober nightlife, live experiences "you can't fake or stream", safe offline hangouts for teens, and a return to the analog and the local; (2) **trust and accountability:** one trusted source when any point can be "proven", skin in the game with real names or money, people who will push back, a human "on the hook" who signs off (90% automated, 10% human), and charging for completion instead of access; (3) **AI-native products and infrastructure:** life after the chat box with agents working proactively in the background, spend controls for agents with money, an undo button for agents with inbox or bank access, agents that sit on hold for you, private on-premise AI for hospitals, law firms and defence contractors, and day-2 software (keeping a weekend-built app alive for three years); (4) **new markets AI makes viable:** throwaway single-use apps, software you own instead of rent, markets too small to matter before, hyper-local news run by one person, programmatic free tools instead of blog posts, automated ad-creative testing, trigger-based cold outreach, AI-assisted government contracts, and micro-franchise entertainment worlds for 10,000 superfans; (5) **people and life stages:** young men's crisis, bruised egos of knowledge workers, caregiving, living alone, people who can't retire, marriages, pets, attention spans, gambling, blue-collar trades, kids learning to think, and modern rites of passage. He ends the second list by saying people will call it a bad time to be building and that he disagrees. Both posts include a plug for his own companies.

> **@gregisenberg:** 6. build for day 2, not day 0. Anyone can launch an app in a weekend now. But how can you keep it running, fix the mess, and grow it for 3 years.
>
> **@gregisenberg:** 15. build for life after the chat box. Typing prompts already feels old. The best AI products won't look like chatbots at all, they'll just sit in the background and proactively handle things.
>
> **@gregisenberg:** 37. build for the "undo" button for agents. Giving an AI access to your inbox, calendar, or bank account is still terrifying. Whoever makes it safe to let go of the wheel wins.
>
> **@gregisenberg:** [second list] 20. build for micro-franchises in entertainment (instead of spending $200M to make one movie for everyone, use AI tools to build deep, interactive worlds, games, and shows for 10,000 obsessive superfans)
>
> **@gregisenberg:** [second list] 8. build for live experiences you can't fake or stream. When any video can be generated in 5 seconds, being in the actual room. weird live sports, underground shows, real world tournaments... it becomes the last uncopyable media asset IMO.

**Post:** https://x.com/gregisenberg/status/2123906584531304944 · 2026-11-20 (UTC); second list https://x.com/gregisenberg/status/2124292261479321960 (2026-11-22)  
**Why it matters for builders:** Several items point at small teams with AI tools: deep interactive worlds for a narrow superfan base, calm and focus products for overstimulated people, and safety layers for agents; they are opinions and pitches, not market data.

### Three ways to come up with startup ideas: Musk, Thiel and Graham
**Who:** Brian Armstrong (@brian_armstrong), CEO of Coinbase, co-founder of ResearchHub and NewLimit, per his X bio.  
**Take:** Answering someone who asked how to come up with startup ideas, he describes three approaches, each named after a well-known founder or investor. The Elon Musk approach starts with a big change you want to see in the world, such as becoming multiplanetary or moving to a post-fossil-fuel economy, and works backward to the key problems and technologies that must be solved and to what would bring the first material revenue as a stepping stone toward that vision. It relies on first-principles reasoning and usefulness rather than copying existing solutions, and he says being more ambitious helps attract smart people and means less competition. The Peter Thiel approach looks for something contrarian but right, an important truth most people disagree with or overlook, asking what valuable company nobody is building or what important truth few people agree with you on, and builds on that secret toward a strong, defensible position. The Paul Graham approach finds a real problem that you or people close to you actually have and builds the product you would want; he says the best ideas are usually noticed rather than invented, coming from living at the edge of a domain and spotting what is missing, and prefers something a small group wants urgently over something a large group wants mildly. He adds that it is fine if the first idea seems small, since it can grow, but notes this contradicts the Musk approach of starting with the ambitious end state. He closes by saying he keeps a notepad of startup ideas and writes them down whenever inspiration strikes, and that, like anything, doing it repeatedly and failing many times makes you better at it. He does not say which approach he prefers. Replies are mostly jokes or criticism of him personally; one notes that two of the approaches are inverses, top-down versus bottom-up.

> **@brian_armstrong:** Focus on first-principles reasoning and usefulness rather than copying existing solutions. Be more ambitious in your thinking - it will help attract smart people, and you'll have less competition.
>
> **@brian_armstrong:** Look for something that is contrarian but right - an important truth that most people disagree with or overlook.
>
> **@brian_armstrong:** The best ideas are usually noticed rather than invented - they come from living at the edge of a domain and spotting what’s missing.
>
> **@brian_armstrong:** I keep a notepad of startup ideas and write them down whenever inspiration strikes. Like anything, keep doing it and fail a bunch of times to get better at it.

**Post:** https://x.com/brian_armstrong/status/2134411471450779679 · 2026-12-19 (UTC)  
**Why it matters for builders:** The three approaches give different starting points for a new project, from a large end vision, to a contrarian insight, to a problem felt first-hand; the note that a small first idea can grow is useful for solo builders choosing between ambition and a narrow, urgent need.

## Agent workflow

### Make your repo easier for agents to navigate
**Who:** Matt Pocock (@mattpocockuk), developer educator, author of Total TypeScript and AI Hero, ex-Vercel, per his X bio.  
**Take:** He shares a "prompt of the day" for a /retro command: the agent reads your last 10 coding-agent sessions and looks for ways to make the repo easier to navigate. Specifically, it looks for places where agents took too long to find relevant information, or relied on out-of-date docs. His point is that improving navigability is an underrated way to save tokens. In a self-reply he links his previous prompt in the same series.

> **@mattpocockuk:** Improving navigability is such an underrated way to save tokens.

**Post:** https://x.com/mattpocockuk/status/2105951409887949107 · 2026-10-02 (UTC)  
**Why it matters for builders:** In large engine or asset-heavy repos, agents burn tokens searching; fixing structure and docs compounds across every session.

### Agent-written tests restate the agent's own guess
**Who:** Kun Chen (@kunchenguid), who describes himself as Captain of @myfirstmate and an author, per his X bio.  
**Take:** He opens strongly, saying AI-written unit and integration tests are empirically unhelpful and agents should stop writing tests on their own. His evidence is from the DeepSWE eval set: banning Sonnet 5.5 (high) from writing tests gave a slightly higher success rate (not statistically significant) and used significantly less time and tokens. In the "tests allowed" arm, 65% of the tests were unit tests and 35% integration tests, and neither bucket improved results. On a random 44-task subset, even disabling existing tests didn't change success. Spot checks suggested most agent tests just repeat the implementation, since both the code and the tests are the agent's own interpretation of intent. He suspects tests may still help when humans write them to state intent better than requirements can, but hasn't proven it. He also notes the agents wrote almost no E2E tests (17 versus 3,000+ unit/integration tests), so the results say nothing about E2E testing, and he plans a separate eval. In replies, he accepts criticism from @mattpocockuk that his first line led people to jump to conclusions, but stands by the key point. He explains that each DeepSWE task is graded against both new-behaviour tests and regression tests, and jokes that "perhaps it's time for a TestBench".

> **@kunchenguid:** agent-written tests do not add any value because both the implementation and the tests were simply the agent's interpretation of our intent. the tests aren't any more accurate than the implementation itself
>
> **@kunchenguid:** i suspect we can still extract some value from unit tests and integration tests if we describe them ourselves when we believe we can articulate our intent better through test cases than through requirements. but i have not proven this yet
>
> **@kunchenguid:** so this analysis does not prove nor disprove the value of e2e tests

**Post:** https://x.com/kunchenguid/status/2108030810691629403 · 2026-10-08 (UTC)  
**Why it matters for builders:** Spend human effort on writing the checks that define intent (e.g. play-mode smoke tests) and let agents write the code.

### Primitives first, then skills, then features
**Who:** Code With Antonio (@codewithantonio), coding educator with a 400k+ YouTube channel, per his X bio.  
**Take:** He proposes a three-step loop to repeat for every feature: add primitives, add the matching agent skills, then implement the feature using those skills. He gives three examples. shadcn/ui primitives (button, sidebar, dialog) plus shadcn skills for a dashboard UI mean "no more UI slop". Neon primitives (database, object storage, functions) plus Neon skills for the backend mean no backend slop. Clerk primitives plus Clerk skills for authentication mean no auth slop. He ends by saying that eventually your codebase becomes the primitive and your AGENTS.md the skill itself.

> **@codewithantonio:** repeat this loop for every feature in your app and watch the ai slop disappear
>
> **@codewithantonio:** eventually, your codebase becomes the primitive, and your AGENTS.md the skill itself

**Post:** https://x.com/codewithantonio/status/2108135703670325427 · 2026-10-08 (UTC)  
**Why it matters for builders:** Giving agents a project's own building blocks keeps generated code consistent instead of reinvented each time.

### Delete most code comments: agents copy them
**Who:** lauren (@poteto), React compiler core team, previously at Cursor, Meta and Netflix, per her X bio.  
**Take:** She argues teams should ban and delete most, if not all, code comments. Her reasoning: agents love copying what already exists, so a harmless-looking comment about a temporary workaround acts like a virus, spreading as agents reuse it as a shortcut until the codebase is overrun with hacks and stale comments ("just one more workaround"). Her remedy is a "weedkiller": her pstack plugin's no-comments skill finds useless comments, keeps the ones that should exist (like explaining a browser quirk), and works out how to fix the underlying workaround from first principles. She closes by suggesting an agent plan which workarounds should be refactored and which can simply be deleted (her exact prompt isn't reproduced here).

> **@poteto:** agents love copying what already exists. a seemingly harmless comment explaining some temporary workaround is one of the worst viruses you can have in your codebase.

**Post:** https://x.com/poteto/status/2110149626133438732 · 2026-10-13 (UTC)  
**Why it matters for builders:** In agent-heavy repos, every workaround left in place gets copied; fixing the cause beats documenting it.

### Chat isn't the final form of agent UI
**Who:** Soleio (@soleio), designer, inventor and angel investor, host of First of Kind, per his X bio.  
**Take:** Answering @poteto's question of whether chat is the final form of agent UI, he says no. His argument: once people talk to agents by voice, the screen no longer has to hold the conversation. Instead the screen can show the work itself, with the agent narrating and visualising things in real time, like two people talking over one shared screen. In that view, chat interfaces are just transcripts.

> **@soleio:** Once we talk to agents by voice, the screen no longer has to hold the conversation. The screen can instead show the work itself, with the agent narrating and visualizing things in real time, like two people talking over one shared screen. Chat UIs are just transcripts.

**Post:** https://x.com/soleio/status/2111330755657994334 · 2026-10-17 (UTC)  
**Why it matters for builders:** Agent tools for 3D/game work may be better as a shared viewport the agent narrates than as a chat log.

### Agent slop is preventable if someone sets the bar
**Who:** Theo (@theo), full-time CEO of T3 Code and T3 Chat and part-time YouTuber, investor and developer, per his X bio.  
**Take:** He reports that an agent's pull request was blocked because it added 100 bytes to a payload, and draws one conclusion: slop from agents can be prevented, you just have to care enough to do it. That is the whole post; he didn't expand on it in the thread, and he doesn't say whether the block came from an automated size check or a human reviewer. Replies fill in the reasoning: one says a human adds 100 extra bytes once while an agent adds them in every PR until something says no, so hard budgets beat review comments because the agent can't argue with a number; another describes running anti-slop checks and typechecks as hooks after every edit plus a pre-push gate, because agent PRs touch too many files to review reliably by eye.

> **@theo:** Just had an agent's PR get blocked because it added 100 bytes to a payload.
>
> **@theo:** You can prevent the slop, you just have to care enough to do it.
>
> **@siddhantmohan1:** A human adds 100 extra bytes once. An agent adds them in every PR until something says no. Hard budgets like payload size beat review comments because the agent can't argue with a number.

**Post:** https://x.com/theo/status/2115611204001661029 · 2026-10-29 (UTC)  
**Why it matters for builders:** Size budgets in CI (bundle size, build size, texture memory, draw calls) let agents work freely while blocking the slow bloat that reviewers miss.

### The bottleneck is now ambition and parallel compute
**Who:** Guillermo Rauch (@rauchg), CEO of Vercel, per his X bio.  
**Take:** He says Vercel tested Claude Fable 5.2 before release and sums it up as "astonishingly brilliant". His main takeaway is that this generation of models can take on unprecedented amounts of parallel work, and that the model can delegate and orchestrate far more than a single computer can handle, likely more than people imagine. To actually use that, he argues, you need cloud sandboxes, "full stop". His conclusion is that the bottleneck is now (1) your ambition and (2) your parallel computing power. He adds that it doesn't need to be complicated: he credits a colleague with showing him that an agent can use a sandbox skill from Vercel's own tooling to provision and release cloud sandboxes as needed, without an elaborate multi-agent orchestrator. Note that he is describing his own company's product. Replies largely agree on the parallelism but add a third bottleneck: reviewing and judging what all those parallel runs produce.

> **@rauchg:** One interesting takeaway: it's very clear that this new generation of models can take on unprecedented bodies of parallel work.
>
> **@rauchg:** To actually seize this intelligence, you need cloud sandboxes. Full stop. The model can delegate and orchestrate far more than a single computer can handle.
>
> **@rauchg:** Your bottleneck is now ① your ambition and ② your parallel computing power.

**Post:** https://x.com/rauchg/status/2119878364794372162 · 2026-11-09 (UTC)  
**Why it matters for builders:** If agents can run many tasks at once, local hardware and human review become the limits; isolated sandboxes per task and a plan for reviewing the results matter more than clever prompts.

### Engineering is turning into verification
**Who:** Vincent Koc (@vincent_koc), Chief Architect at OpenClaw, Forbes Technology Council writer, MIT adjunct and formerly at Microsoft and Qantas, per his X bio.  
**Take:** He names the emerging roles as verification engineers, proof engineers and state engineers, and argues that engineering is turning into knowing when things are done right: a return to formal verification, eval verifiers and "less vibes", which he calls going back to basics. He posts it as a quote of a clip of Shopify CEO Tobi Lütke at Vercel Ship SF saying "we are now all verification engineers", building harnesses, acceptance tests and verifiables; the quoted post sums it up as the work moving to the checks when agents write the code. Asked in replies whether this is an argument for Rust, he says it could be and predicts verifiable code will be "the rage in 2027". Replies add the main caveat: if the same agent writes both the code and its acceptance tests, the tests can encode the bug, so verifiers need independent authorship and protection from the agent.

> **@vincent_koc:** Verification Engineers, Proof Engineers, State Engineers...
>
> **@vincent_koc:** Engineering is turning into knowing when things are done right. Back to the world of formal verification, eval verifiers and less vibes.
>
> **@vincent_koc:** Could be. Verifable code is going to be the rage in 2027
>
> **@DarlingtonDev:** Tobi Lütke (@tobi), Shopify CEO, at Vercel Ship SF: "we are now all verification engineers. We are building harnesses, we are building acceptance tests, and we are building… verifiables."
>
> **@DMAE977:** The catch: if the agent writes both the implementation and the acceptance test, the test encodes the bug. Author acceptance from the spec before the code, freeze tests in a CODEOWNERS path, run the harness from base HEAD.

**Post:** https://x.com/vincent_koc/status/2122544377511956702 · 2026-11-17 (UTC); follow-up reply https://x.com/vincent_koc/status/2123265246647431324  
**Why it matters for builders:** With agents writing most code, the durable skill is defining "done" in checks a machine can run (acceptance tests, play-mode tests, performance budgets) and keeping those checks out of the agent's reach.

### Prompts should feel a little delusional
**Who:** lauren (@poteto), who works on Grok at SpaceXSI, per the X bio.  
**Take:** The whole post is a short argument for setting goals for coding agents that sound unreasonable. Rather than asking for small, safe edits, the post suggests prompts that "feel a little delusional", and gives four examples: make the code 100x faster; delete half the codebase without breaking anything; turn every bug ever fixed into a property test; and find all implicit invariants, then formally prove them or find counterexamples. The implied point is that capable agents are underused when asked for modest changes, and that ambitious targets, paired with tests and proofs as guard rails, are where the leverage is. Replies add that the property-test idea means a codebase stops relearning the same lesson, and others suggest escalation prompts such as "go one step further".

> **@poteto:** your prompts should feel a little delusional: make this 100x faster; delete half the codebase without breaking anything; turn every bug we've ever fixed into a property test; find all implicit invariants, formally prove them or find counterexamples

**Post:** https://x.com/poteto/status/2126754224843473374 · 2026-11-28 (UTC)  
**Why it matters for builders:** Try one "delusional" pass on a real project, such as halving a build's size or turning past bug fixes into regression tests, with tests as the safety net, instead of only asking agents for incremental tweaks.

### Spec first, then interactive mockups, then build piece by piece
**Who:** Thariq (@trq212), at OpenAI, formerly on Claude Code at Anthropic, per his X bio.  
**Take:** He describes what he thinks is the best way to build complex new projects with agents, as a sequence. First, write a detailed spec and ask the model to interview you. Second, make interactive HTML mockups covering the core flows and design, and iterate until they feel good. Third, give the agent that context, break the work down and build it piece by piece. Then iterate as needed, and if the work diverges too much, throw it out and start again with what has been learned. He adds that one-shotting from a spec, or worse from a prompt, is still bad and that he usually regrets it, even though models can do it. In replies he clarifies that by "spec" he means a thoughtful prompt, since high-entropy tasks require longer prompts, and that mockups and designs can themselves be a form of spec, especially for frontend work. He worries about agents doing things that were not asked for because the spec was unclear. On swarms and subagents he says using them to break down one specific task is not very useful because a main thread can do it, but splitting off separate threads of work can help, for example one planning session that then spins off child sessions to implement individual characters. He also says these practices should be built into the harness more. Replies add that interviewing helps surface edge cases, that getting flows right in HTML first may catch much of the scope creep, and that splitting into threads only works when each thread has its own check for done.

> **@trq212:** one shotting from a spec (or even worse, a prompt) is still bad, and I usually regret it, even if the models can do it

> **@trq212:** I think using subagents or swarms to breakdown a specific task is not super useful, a main thread can do it.

> **@trq212:** But it can be useful to split off separate threads of work, eg you might have one planning session and then ask it to "spin off two child sessions to implement each of these characters"

> **@trq212:** yeah I think I was not quite expecting this to pop off like it did, but I think I'm using the word spec here to be like "a thoughtful prompt, high entropy tasks require longer prompts"

**Post:** https://x.com/trq212/status/2132202069406994826 · 2026-12-13 (UTC)  
**Why it matters for builders:** For a new game or tool, an interviewed spec plus clickable HTML mockups gives agents clearer targets than a one-shot prompt, and parallel child sessions work best on genuinely separate pieces.

### Software creative studios instead of software factories
**Who:** Nick Dobos (@NickADobos), prompt engineer at The Browser Company, former iOS developer at Twitter, indie developer at Mind Goblin Studio, per his X bio.  
**Take:** Quoting a post by @georgedjnj about shifting focus from having an agent do creative work to having an agent create an environment where the person does nothing but creative work, Dobos argues against building "software factories" and for building "software creative studios". When asked to elaborate, he says factories and creative studios are different things that function differently and produce different things. He describes factories as soul-sucking mass production lines that produce copies, asks whether anyone wants their thoughts to become those of a factory around the clock, and says creative studios make fun, bespoke, high-craft things. When someone asked for tips on building a creative studio, he answered that asking someone else how to do your creative process is odd and suggested exploring instead. The thread does not spell out concrete practices, so the take is a framing rather than a method. A reply argues for building both: good ideas from the studio get industrialized in the factory.

> **@NickADobos:** Stop building software factories you dummies. Start building software creative studios

> **@NickADobos:** Do you want to work in a factory? Factories are soul sucking mass production lines, which produce copies. Do you want your thoughts becoming that of a factory 24/7? Creative studios make fun bespoke artistic high craft things.

**Post:** https://x.com/NickADobos/status/2133749861615124745 · 2026-12-18 (UTC)  
**Why it matters for builders:** As agents make it cheap to mass-produce code and content, the distinguishing question becomes whether the process protects craft and taste, which matters for games and creative tools where sameness is easy to spot.

### Agents with tractors beat one expert with a scythe
**Who:** lauren (@poteto), who works on Grok at SpaceXSI, per the X bio.  
**Take:** She quotes a post by Aliaksandr Valialkin (@valyala), CTO of VictoriaMetrics, arguing that people who use AI to generate code because they believe it writes better code than they do have lost control of the code and are quickly becoming useless as software engineers. In that quoted post, AI is good for learning a new codebase, for quickly running experiments, for throwaway prototypes and as an extra linter on your own code, but bad as a replacement for your own judgement and skills; if you struggle to write good code, he says, use AI to improve the missing skills rather than to forget the remaining ones. Responding to that view, she says it is a common take from very senior engineers who have spent a lifetime learning to code like craftsmen and feel a major, understandable loss of identity. She answers with a line she credits to someone else: a bunch of idiots with tractors will outperform one expert with a scythe. She adds that all the vulnerabilities fought this year came from expert human code, and argues it is better to treat the moment as an opportunity to use agents as fully as possible for good, rewriting the world's software to a much higher quality. That, she says, will require new languages, much more focus on software testing and verification, and lots of agents. In a follow-up reply she adds that the tractors are built with alien tech. Replies are mixed: some senior engineers welcome moving up a level into architecture, testing and verification; others say skills atrophy when you stop coding, or ask who coordinates and checks the quality of many agents' output.

> **@poteto:** this is quite a common take from very senior engineers. they've spent a lifetime learning how to code like craftsmen, and there is a major sense of identity loss (understandable)
>
> **@poteto:** and let's not forget that all the vulnerabilities we've been fighting this year have come from expert human code.
>
> **@poteto:** it's better to see this as an opportunity to use agents in a maximal way for good: rewriting all of the world's software to be of a much higher quality. this will require new languages, much more focus on software testing and verification, and lots of agents to help us
>
> **@valyala:** But AI is bad as a replacement for your own brain and software engineering skills. The more you rely on AI for generating the code, the dumber you become as a software engineer.

**Post:** https://x.com/poteto/status/2135926240011817284 · 2026-12-24 (UTC); quoted post https://x.com/valyala/status/2135641799796384028  
**Why it matters for builders:** The disagreement turns on where skill goes: keeping the craft of writing code by hand, or moving it into tests, verification and directing agents; teams using agents heavily still need strong checks on what those agents produce.

### A nudge that worked on Claude may not survive being copied
**Who:** Eliezer Yudkowsky (@allTheYud), a high-volume account of @ESYudkowsky, described in the X bio as the original AI alignment guy.  
**Take:** The post says a particular line has sometimes been helpful when he says it to Claude, and shows the exchange in a screenshot. The line is a request to step back and rethink the problem from scratch, followed by "Are you being stupid?" In the screenshot, the reply agrees that each time it was asked why the work was slow, it measured the steps of the existing script and made those steps faster, without asking what the job actually was. It then restates the job from scratch: putting about 3 MB of text files on five machines and restarting about twenty small programs, over links with a 70 ms round trip. Done all at once, it says, that is a few seconds of work, and it takes 58 seconds because of the shape of the process, not because any step is slow. The post's second claim is the caveat: if this works the way it does with humans, the exact same text will not work for other people who copy and paste it into their own conversations. In a reply, when someone objected to the word "stupid" and said more precise alternatives existed, he answered that this is why it would not work for that person. Replies mostly agree that the wording depends on the speaker and the conversation already built up. One says the same text will not work for many people if pasted, but works when it comes up organically in that person's own voice. Others compare prompts to jokes or inside jokes that do not land the same way when someone else tells them, or say a milder challenge, such as asking whether this is really what was meant, produced a correction. Some object to the insult itself, and one reply says harsh treatment made a model more formal and less interested in the project.

> **@allTheYud:** This has sometimes been helpful for me when I say it to Claude. But if this works like it does with humans, exactly the same text won't work for other people when they try to copy and paste it into their own conversations.

> **@allTheYud:** That's why it wouldn't work for you.

> **@repligate:** i expect the same text will not work for a lot of people if they copy and paste it into their own conversations. it works for me when it comes up organically and i say it in my own voice.

**Post:** https://x.com/allTheYud/status/2137336063970759004 · 2026-12-27 (UTC)  
**Why it matters for builders:** A prompt that jolted one long conversation into rethinking the problem may depend on that conversation's voice and history, so a copied line is worth testing rather than treating as a reusable recipe.

### Ask whether the recommendation is one you would risk your life on
**Who:** lauren (@poteto), who works on Grok at SpaceXSI, per the X bio.  
**Take:** The post introduces a prompt being tried: ask whether there is high conviction in the recommendations, and whether one would be willing to risk one's life for those decisions. In follow-ups, lauren says it is also a good question to ask teammates, and explains the intended use: not a literal life-or-death test, but a fun shorthand for telling a project coordinator to research its recommendations before it comes back with a proposal from one of its agents. A later reply jokes by asking whether someone is willing to risk their life for a reply. The point of the take is to force a coordinating agent, or a teammate, to check the proposal before presenting it, rather than to treat the dramatic wording as a safety guarantee.

> **@poteto:** new prompt i'm trying "do you have high conviction in your recommendations? would you be willing to risk your life for these decisions?"

> **@poteto:** good question to ask your teammates too

> **@poteto:** lol probably not, but i find it a fun shorthand to tell the project coordinator to research its recommendations before it comes to me with a proposal from one of its agents

**Post:** https://x.com/poteto/status/2138460115108057535 · 2026-12-31 (UTC)  
**Why it matters for builders:** Before accepting a plan from a coordinator agent, ask it to show the research behind the recommendation and how sure it is, instead of treating the first proposal as settled.

## Cost and tooling

### Agents can now out-build big rewrite teams
**Who:** Peter Steinberger (@steipete), creator of OpenClaw who now works with OpenAI, per his X bio, and founder of PSPDFKit, per public reporting.  
**Take:** He says he switched to tsrs, VoidZero's new Rust port of the TypeScript compiler, over a weekend, that it was a drop-in replacement, and that it runs about 5x faster for what he calls "OC" (presumably OpenClaw). His broader point is a contrast: it took Microsoft a dedicated team and two years to rewrite the TypeScript compiler in Go, while now "you can just let an agent rip" and get something significantly better within weeks. The post he quotes is VoidZero's announcement, which says tsrs is built in close collaboration with the TypeScript team (not a fork), claims up to 8x the speed of TypeScript 7.0 with about 70% less memory, and runs in WASM. He doesn't add more in the thread. Replies push back that a Rust port may build directly on Microsoft's two years of work, and that "drop-in" should be checked by diffing its errors against the official compiler across a whole codebase, since tricky generics are where ports diverge.

> **@steipete:** Moved to tsrs over the weekend. Drop-in replacement. Around 5x faster for OC.
>
> **@steipete:** Kind of amazing that it took Microsoft a team and two years to rewrite the TS compiler in go, and now you can just let an agent rip and get sth significantly better within weeks.

**Post:** https://x.com/steipete/status/2112571535731106013 · 2026-10-20 (UTC)  
**Why it matters for builders:** Large rewrites with a strong existing test suite (compilers, importers, format converters) are where agents may now beat a team on speed, but the test suite is what makes the result trustworthy.

### Subscriptions vs API pricing
**Who:** Paweł Huryn (@PawelHuryn), AI product manager who writes a newsletter with 130K+ subscribers, per his X bio.  
**Take:** He starts from the common claim that subscriptions are cheaper than APIs, and set out to measure it. He burned part of several plans' weekly allowances on purpose, logged every model call and priced each at the vendor's public API list price. He lists each vendor's stated tiers. OpenAI's allowance is proportional to price (Plus 1x, Pro 100 at 5x tested, Pro 200 at 10x, just down from 20x). Claude's Max 20x gives 20x the Pro allowance rather than 10x, so it's subsidised twice as much (tested). Meta's Muse Code tiers give 5x and 20x rather than 3x and 10x. In part 2 he ranks the cheapest western options: Grok via SuperGrok first, then Muse Code if you share data with Meta (Contributor), then OpenAI, saying GPT-6.1 Sol (medium) is 13x cheaper (the text then cuts to an image). In part 3 he notes Grok Build and Muse Code have no native GUI and points to the VS Code extension he built (32K installs) that supports them plus Codex and Claude Code. In part 4 he says small Grok and Muse plans ($30 SuperGrok, $15 Muse), unlike small OpenAI or Anthropic plans, are enough for real agentic work. In replies he says he measured Claude Max 20x at about 45.3x the API value on his own machine, that lower Claude tiers weren't measured (Max 5x × 4 doesn't equal 20x), and that GPT-6.1 Sol makes up for its lower multiplier (~10.25) by solving problems in fewer turns with fewer tokens.

> **@PawelHuryn:** We’ve all been hearing that subscriptions are cheaper than APIs, but I’d never seen the exact number.
>
> **@PawelHuryn:** Unlike OpenAI or Anthropic, small Grok and Muse plans ($30 SuperGrok, $15 Muse) are enough to do real agentic work.
>
> **@PawelHuryn:** GPT-6.1 Sol solves problems with less turns, less thinking, and less output tokens.

**Post:** https://x.com/PawelHuryn/status/2105703147184239042 · 2026-10-01 (UTC)  
**Why it matters for builders:** Measure your own usage before picking plans; the cheapest option depends on task mix.

### GPT-6.3 Astra: a top coder and 3D model, but a poor personal agent
**Who:** Matt Shumer (@mattshumer_), former CEO of HyperWrite and investor in Etched, Spawn, Daytona and OpenRouter, per his X bio.  
**Take:** After what he says was 450 billion tokens of testing in one week, he gives a split verdict on OpenAI's GPT-6.3 Astra. On the plus side: slightly smarter than Claude Fable 5.2, a phenomenal software engineer, the best model at 3D "by miles", the best communicator he has used, surprisingly fast on High thinking, good design taste, some of Claude's creativity (though Claude is still better), a persistent mode that works well for long-running tasks, and much-improved writing. On the minus side: surprisingly bad as a personal agent, forgetful with poor social judgement, prone to oversharing sensitive information, frequently losing sight of goals, simplifying problems instead of solving them, obsessing over unimportant details, lazy unless pushed hard, still a little "benchmaxxed", a much weaker video editor than Fable, and writing that often needs heavy editing. His recommended setup is Claude Opus 5.5 managing GPT-6.3 Astra workers. Replies ask how to wire up that manager-and-workers setup and what it cost, and one argues that running a model outside its native harness may hold it back.

> **@mattshumer_:** I spent 450 BILLION TOKENS testing GPT-6.3 Astra (in one week!)
>
> **@mattshumer_:** The good: slightly smarter than Fable 5.2, phenomenal software engineer, best at 3D by miles, best communicator I’ve ever used ... persistent mode is great for long-running tasks
>
> **@mattshumer_:** The bad: surprisingly awful as a personal agent, forgetful, poor social judgment, overshares sensitive information, frequently loses sight of goals, often simplifies problems instead of solving them ... lazy unless pushed hard
>
> **@mattshumer_:** And the best way to use it: Opus 5.5 managing 6.3 workers

**Post:** https://x.com/mattshumer_/status/2131577887836791036 · 2026-12-12 (UTC)  
**Why it matters for builders:** For 3D and game code it is worth trialling as the worker model, ideally under a stronger planner that keeps goals in view; keep it away from tasks that touch sensitive data or need judgement about people.

## Growth and launch

### ChatGPT plugins are an early app-store moment
**Who:** Corey Ganim (@coreyganim), who helps non-technical entrepreneurs use AI and previously founded a $16M e-commerce startup, per his X bio.  
**Take:** He argues ChatGPT plugins are "the App Store in 2008 all over again": ChatGPT has about 900M weekly users, anyone can now publish a plugin, and almost nobody is building there yet. He defines a plugin as a skill (how to do the job) plus a connector (access to your apps), and describes the funnel as: a user asks ChatGPT for help, it suggests your plugin, they use it, then they buy. His playbook is a free plugin with a paid upgrade, and he lists six business types it suits: bookkeepers (categorise a month of transactions free, upsell done-for-you books), real estate agents (listing copy and comps that funnel to the brokerage), fitness coaches (a free week of workouts, upsell 1:1 coaching), plumbers and HVAC (a diagnosis plugin that books the service call), agencies (an ads or SEO audit that ends in a strategy call) and consultants (turn an intake questionnaire into a free first diagnosis). He says now is the time because publishing just opened to everyone, and the next step is ChatGPT recommending plugins on its own, which he says is already starting, so being early in a niche is a big advantage. The post he quotes, from another founder, gives the build steps: an MCP server as the product surface, tool names and descriptions written for the model, UI added later, a privacy policy and test cases for review, and billing kept on your own backend.

> **@coreyganim:** This is the App Store in 2008 all over again...
>
> **@coreyganim:** A plugin is just two things in one box: a skill (how to do the job) + a connector (access to your apps). Someone asks ChatGPT for help, it suggests your plugin, they use it, then they buy.
>
> **@coreyganim:** The next step is ChatGPT recommending plugins on its own (it's already starting to do this), and being early in your niche is a massive competitive advantage.

**Post:** https://x.com/coreyganim/status/2112880525555687563 · 2026-10-21 (UTC)  
**Why it matters for builders:** Replies doubt it, saying users may just ask the model to do the job without a plugin, but a free, useful plugin that leads to a paid product is a cheap distribution channel to test.

### Let agents draft backlink outreach, keep human approval
**Who:** Ian Nuttall (@iannuttall), in SEO since 2005 and AI coding since 2022, per his X bio.  
**Take:** He gives a four-step SEO tip. Export your competitors' best backlinks. Have an agent find a topical reason for each of those sites to link to you as well. Approve the suggestions manually. Then let the agent send the cold outreach. He says this got him two links from DR 84 sites with 3M monthly visits. In a reply he adds that the links were free, from an educational organisation, and that he never pays for links, preferring to work on other SEO factors.

> **@iannuttall:** Grok Bot just got me two DR 84 links on a site with 3M visits/month.
>
> **@iannuttall:** They were free. It was from an educational organization. I never pay for links I'd rather work on other SEO factors than pay.

**Post:** https://x.com/iannuttall/status/2107786133254078714 · 2026-10-07 (UTC)  
**Why it matters for builders:** Agents can handle the research and drafting of outreach while a human keeps the judgment calls.

### Apple is rejecting low-effort apps
**Who:** max (@MaxHirsch13), builder of Maxed AI (40k users), per his X bio.  
**Take:** He says Apple has made clear it's tired of spam and "slop" apps, and that this makes sense. To get approved, he says, an app needs (a) more than one feature, (b) a unique design rather than a clone of an existing app, and (c) proof in the app information section that it was built from scratch. He says he showed his Figma file and commit history, and recommends doing something similar. He didn't add anything further in the thread.

> **@MaxHirsch13:** Apple has made it clear they are tired of spam, slop apps. Which makes sense.
>
> **@MaxHirsch13:** I showed my figma file and commit history. I’d recommend something similar.

**Post:** https://x.com/MaxHirsch13/status/2108623104104976554 · 2026-10-09 (UTC)  
**Why it matters for builders:** Small AI-assisted mobile games should keep design files and commit history ready for App Review.

### The next wave of founders will be marketers
**Who:** Hector (@hectorserrranoo), marketing hire #2 at Wispr Flow, per his X bio.  
**Take:** He predicts the next wave of founders will all be marketers. His reasoning: it's easier for a creative person to learn to build than for an engineer to learn how to generate attention, and the gap is widening because building keeps getting easier while marketing keeps getting harder. The post includes an image that wasn't read here.

> **@hectorserrranoo:** it's easier for a creative to learn to build than for an engineer to learn how to generate attention
>
> **@hectorserrranoo:** building keeps getting easier and marketing keeps getting harder

**Post:** https://x.com/hectorserrranoo/status/2109314260786667864 · 2026-10-11 (UTC)  
**Why it matters for builders:** For small game teams, distribution skills may now matter more than extra engineering capacity.

### Launching on Product Hunt through its MCP gets featured more often
**Who:** Rajiv Ayyangar (@rajivayyangar), CEO of Product Hunt and co-founder of Tandem (virtual office), per his X bio.  
**Take:** He offers what he calls an insider tip as Product Hunt's CEO: launches submitted through Product Hunt's MCP server are three times more likely to be featured than launches submitted manually. His explanation is that the MCP "actually helps you create a better launch", not that MCP submissions are favoured as such. He was quoting his own announcement from a few days earlier, which said makers can now launch via MCP and use it to find related and competing products for research, investors can search new startups (including a filter based on Product Hunt's own model predicting Series A likelihood), and operators can search over 500,000 apps. He doesn't say how the 3x figure was measured, and one reply asks directly whether MCP projects are simply better or are being ranked higher; that question wasn't answered in the thread.

> **@rajivayyangar:** Product Hunt insider tip (I'm the CEO): Launches submitted via MCP are 3 times more likely to be featured than manual launches. Our MCP actually helps you create a better launch.
>
> **@rajivayyangar:** Builders: you can launch via MCP, and find related / competitive products for research and inspiration!

**Post:** https://x.com/rajivayyangar/status/2121307488767369691 · 2026-11-13 (UTC)  
**Why it matters for builders:** When launching an app or game on Product Hunt, letting an agent prepare the listing through the official MCP is a cheap thing to try, though the 3x figure comes from the platform itself without a stated method.

### Open-source the SaaS people resent paying for, then sell hosting
**Who:** Greg Isenberg (@gregisenberg), CEO of the holding company Late Checkout and host of The Startup Ideas Podcast, per his X bio.  
**Take:** His post is a four-step playbook, framed as a reminder: find popular SaaS products that people somewhat resent paying for, make a free and open-source version, build an enormous amount of goodwill with it, and then upsell power users to a hosted version, team features and support. He posts it as a quote of Kevin Rose (Digg board member and former Google employee, per his X bio), who said DocuSign wanted $8,100 a year from a 15-person team just to sign PDFs, so he built SignuDoc: open source, one-click deploy to your own Vercel account, no per-seat fees, with white-label branding, audit trails, tamper-evident seals and documents that stay in your own cloud. Greg adds no further argument in the thread; the replies supply the main caveat.

> **@gregisenberg:** Reminder to
> 1. Find popular saas people kinda hate paying for
> 2. Make them free and open source
> 3. Build an insane amount of goodwill
> 4. Upsell the power users to a hosted version, team features and support
>
> **@kevinrose:** DocuSign wants $8,100/yr from a 15-person team just to sign PDFs. So I built SignuDoc: open source, one-click deploy to your own @vercel account, $0 per seat.
>
> **@pegwar_aryan:** Step 4 lives or dies on one balance: self-hosting has to be easy enough to try but annoying enough to maintain. Too painful and nobody adopts it. Too easy and nobody upgrades.

**Post:** https://x.com/gregisenberg/status/2122505285885423625 · 2026-11-17 (UTC)  
**Why it matters for builders:** Agent-built clones make step 2 cheap, so the real work is steps 3 and 4: a hosted tier worth paying for. The same logic applies to dev tools such as asset pipelines or build services that teams already resent paying per seat for.

## Careers and skills

### Fear of AI is a sign of having no edge
**Who:** Nassim Nicholas Taleb (@nntaleb), author of *The Black Swan* and the *Incerto* series, per public reporting; his X bio describes his interests as probability in philosophy, mathematics and real life.  
**Take:** He is deliberately blunt. His claim is that people who are afraid of AI feel, deep down, that they are impostors with no edge. He then gives the conditions under which AI becomes an ally instead of a threat: (1) a clear mind, (2) a deep rather than cosmetic understanding of your specialty, and (3) the originality to reinvent yourself when needed. The "and/or" wording means depth or reinvention can each be enough alongside clear thinking. That is the whole post; it was first posted in April 2023 and drew a fresh wave of replies in November 2026. Replies push back that most people are average and simply need the jobs that exist where they live, and that fear can be rational if you understand how AI will be used, while others say it has aged well.

> **@nntaleb:** Let me be blunt. Those who are afraid of AI feel deep down that they are impostors & have no edge. If you have a 1) clear mind, 2) a deep, not just cosmetic, undertanding of your specialty, 3) and/or are original enough to reinvent yourself when needed, AI will be your friend.

**Post:** https://x.com/nntaleb/status/1642241685823315972 · 2023-04-01 (UTC)  
**Why it matters for builders:** A useful self-check for any specialist: if a tool can do your job, the answer is to deepen the craft (lighting, game feel, optimisation) or reposition, not to avoid the tool.

### Smart people default to explaining why ideas won't work
**Who:** gabriel (@gabriel1), co-founder of Energy and previously in research at OpenAI and Midjourney, per his X bio.  
**Take:** He asks why the smartest 18–23-year-olds at Stanford, Harvard and MIT have such a defeatist mindset: discuss any idea and they will, by default, explain in great detail what might not work instead of figuring out how to make it work. In his follow-ups he offers an explanation and a request. The explanation: school rewards very smart people for spotting nonsense, because school tasks are artificial and disconnected from reality. The problem is that optimism and thinking up wild ways to make something actually work hold almost all of the upside. The request: he already knows a new idea looks stupid, since that is why the thing doesn't exist yet, so what he wants is improvements, not a verdict.

> **@gabriel1:** discuss any idea and they'll by default talk in great detail what things might not work, instead figuring out how to make it work
>
> **@gabriel1:** too bad only optimism and thinking about crazy ideas for how to make something actually work has 99% of the upside
>
> **@gabriel1:** it's always "yeah your idea is stupid". yeah i know it's stupid basically are ideas are stupid that's why the thing doesn't exist, give me improvements

**Post:** https://x.com/gabriel1/status/2119931744770228388 · 2026-11-09 (UTC)  
**Why it matters for builders:** When reviewing an early prototype or game concept, ask "what would make this work?" before listing failure modes; critique is cheap, constructive fixes are the scarce input.

### Aimless play is how projects start
**Who:** Pieter Levels (@levelsio), indie maker known for solo-built products such as Nomad List, Photo AI and a browser flight game, per public reporting; his X bio lists his products with their monthly revenue.  
**Take:** Quoting economist Noah Smith's observation that many very successful people spent years "bumming around" before suddenly doing something great, he describes a recurring conversation with what he calls "normies": they cannot see what he is working on because he is making random things for fun, and to them it looks like a complete waste of time, with no function, no reward, no money and no success. Yet many of those projects later grow into, or lead to, something with a big payout. His explanation is that most people cannot see that far ahead and are risk-averse, so "maybe this becomes something, maybe not, it doesn't matter" is too uncertain to accept, which is also why they value stable employment. The problem, he says, is that such people quickly shut down this creative play in themselves and, worse, in others, so the thing is killed before it can grow, which then seems to prove them right. Almost all his projects started as messing around with no goal, but that requires a kind of peacefulness: the moment you demand success from something new, it dies, and creativity "messes with you" if you try to control it. In a follow-up he advises people whose partner does not see this to talk it through so the partner understands that aimless tinkering is also important work, and in a reply he clarifies that he does not claim to see far ahead himself, only that he knows random play can lead to good things.

> **@levelsio:** And to them whatever I'm doing looks like a complete and utter waste of time, it has no function, no direct rewards, it's not making money, it's not successful
>
> **@levelsio:** But it requires some kind of peacefulness because the moment you start putting a requirement of success on to something new, the thing instantly dies
>
> **@levelsio:** Creativity is really magical, and it messes with you if you try control it or expect things from it
>
> **@levelsio:** Yep, I mean normies can't see far ahead that random play can lead to good things. I don't mean I can see far ahead specifically either except that I know that

**Post:** https://x.com/levelsio/status/2122656870993129851 · 2026-11-17 (UTC); follow-up https://x.com/levelsio/status/2122667481412116624  
**Why it matters for builders:** Keep a protected slot for no-goal prototypes (a toy shader, a weird mechanic, a tiny tool) and judge them only after they exist; pressure for results too early is how promising experiments get abandoned.

### Explain a system by starting naive and adding fixes for each failure
**Who:** Nathan Baschez (@nbaschez), product design at Notion and AI scout at True Ventures, previously co-founder of Lex and Every and first employee at Substack, per his X bio.  
**Take:** Quoting a short explainer video about making sugar from sugarcane, he says he likes this way of explaining how things work. Instead of presenting the final design and walking through it one component at a time, you start with the naive version, show how it fails, then add complexity step by step, each step solving one failure mode. That is the whole post; his follow-ups in the thread are a link and an emoji.

> **@nbaschez:** Instead of starting with the final design and going through one component at a time, start with the naive version, show how it fails, then gradually add complexity to solve each failure mode

Replies tie it to Gall's law (working complex systems evolve from simple ones) and ask for the same treatment of the tax code; one reply notes that some steps in the quoted video look invented, so the format can make a story feel more accurate than it is.

**Post:** https://x.com/nbaschez/status/2129345324418310653 · 2026-12-05 (UTC)  
**Why it matters for builders:** It is a good structure for tutorials, onboarding and design docs, and for briefing agents: show the naive version and its failures so each added piece of complexity has a stated reason.

### AGI nihilism: when the work that gave meaning can be one-shotted
**Who:** Nicolas Bustamante (@nicbstme), working on AI at Microsoft and previously CEO of Fintool (acquired by Microsoft) and CEO of Doctrine (acquired by LexisNexis), per his X bio.  
**Take:** He describes what he calls AGI nihilism: the increasingly pervasive feeling that most of what you spend your time and energy on will eventually be one-shotted by a superior intelligence. He gives personal examples: three days on a fairly complex engineering problem that a new model then solved almost effortlessly, and mathematician friends who spent years on problems a new model solved in minutes. For people who built their identity around intellectual ability, he calls the experience profoundly dehumanizing. He describes lying awake for three hours thinking about late nights and weekends of work, each weekend hour not spent with his wife and daughter, a trade-off he used to justify by a sense of achievement that now seems fragile if a model released months later can do the same thing in seconds.

He then looks back on 2026 as exhausting: he felt forced to work at machine speed because he was the bottleneck for his agents, constantly connected to approve, steer and give feedback, with his hours dictated by machines that do not sleep. Now, at the end of 2026, he sees himself being progressively removed from the loop, for better or worse. He says that in many workflows a human in the loop is becoming a liability rather than an asset, as the work shifts to defining objectives, setting up verification loops and letting swarms of agents work autonomously, and that some days he feels like a human subagent whose main function is to click approve.

He writes that it is genuinely terrifying to interact with an intelligence becoming so capable and fast that you can no longer comprehend everything it does, let alone compete with it, and wonders whether this is how other animals experience humans. He calls it bizarre that, within one lifetime, something potentially vastly more intelligent than humans is emerging. The paradox, he says, is that he loves the progress, is deeply enthusiastic about AGI and is constantly amazed by the models; but extrapolating from software engineering, mathematics and physics to biology, robotics and eventually almost every intellectual and physical endeavour leaves him staring into an existential black hole. If someone who sees it coming and embraces it finds it emotionally brutal at times, he cannot imagine the effect when it hits millions of people who have not had time to process it gradually.

He says he does not have the answers, but suspects navigating the transition will require extraordinary empathy, honesty and authenticity. He suggests part of the answer may be to stop deriving self-worth from what we can accomplish and start finding it in who they are, closing that a superior intelligence may replicate everything he can do but cannot live his life for him. In replies he calls the approval role a "Meat Approver Proxy" and praises Terence Tao for staying curious about LLMs and being willing to change his mind. Other replies agree with the feeling, while one pushes back that people at the cutting edge are not powerless and can help reduce the impact.

> **@nicbstme:** I think I suffer from what I’d call AGI nihilism.
>
> **@nicbstme:** It’s this increasingly pervasive feeling that most of what you spend your time and energy on will eventually be one-shotted by a superior intelligence.
>
> **@nicbstme:** In many workflows, having a human in the loop is becoming a liability rather than an asset. It’s increasingly about defining objectives, establishing verification loops and letting swarms of agents work towards them autonomously. Some days I feel like a human subagent whose primary function is to click approve.
>
> **@nicbstme:** Perhaps part of the answer is to stop deriving our sense of self-worth from what we can accomplish and start finding it in who we are.
>
> **@nicbstme:** A superior intelligence may eventually replicate everything I can do. But it cannot live my life for me!

**Post:** https://x.com/nicbstme/status/2135928039590805633 · 2026-12-24 (UTC)  
**Why it matters for builders:** It puts a personal cost on the shift toward agents working autonomously, and frames the human role as setting objectives and verification rather than doing the work; the emotional side of that change may matter for how teams adopt agents.

## AI labs and safety

### Labs racing "for safety" can make cooperation on safety harder
**Who:** Shaya Zarkesh (@shaya_zarkesh), "Ex-Anthropic. Working on human alignment problems," per his X bio; in his published letter he says he joined Anthropic in October 2024, did computer-use reinforcement learning research, went on to lead an internal research infrastructure team, and quit about three months before writing.  
**Take:** He says he left Anthropic partly because he no longer felt confident the world was better off for its existence, and wrote an open letter to former colleagues explaining why. His core argument is a paradox of competitive altruism: if a lab believes it is more likely than its rivals to do good, then staying ahead becomes an altruistic act, which makes it easier to justify compromising on safety principles to stay at the frontier. He traces how, in his view, the strategy drifted from debating whether to push the frontier at all, to staying near it without accelerating it, to actively pushing toward recursive self-improvement, and he argues this has accelerated the race overall. The second half of the argument is about trust. Because the case for racing rests on distrusting competitors, he says a lab has an incentive to read rivals' safety moves as strategic rather than sincere, since a sincere rival would force it to question whether its own acceleration helped. His example: OpenAI published its pretraining (perplexity) loss and proposed it as a basis for shared limits, which he calls a real olive branch, while Dario Amodei's recent essay answered it in one sentence; meanwhile Anthropic's own concessions (embedded external evaluators, a delayed pretraining run) went unacknowledged in Sam Altman's essay. He credits Anthropic with genuine safety work and calls its leaders altruistic, admits he didn't see his own motivated reasoning until he left, and says dueling essays won't converge in time. His ask to former colleagues: get to know people at other labs, assume good intentions, push for collaboration, and get the two CEOs talking, because mutual trust takes time to build. He ends by saying it isn't too late for Anthropic to become the institution he hoped it would be.

> **@shaya_zarkesh:** I worry that Anthropic's belief that it needs to stay ahead for the sake of AI safety has both accelerated the AI race and made it considerably harder to bring it under control.
>
> **@shaya_zarkesh:** But if you believe you're more likely than your competitors to do good in the world, staying ahead becomes an altruistic act. It also tempts you to read your competitor’s safety moves as strategic.
>
> **@shaya_zarkesh:** I didn't fully appreciate the extent to which this kind of motivated reasoning had shaped my own judgment until I left.
>
> **@shaya_zarkesh:** To my former colleagues: get to know more people at the other labs. Assume good intentions. Push for collaboration. Get Dario and Sam talking.

Replies are mostly hostile or off-topic; the substantive pushback is a biosecurity and AI-safety scientist arguing that nobody can know whether a slowdown would be net positive, and another reply asking whether a safety strategy that requires winning the race solves the coordination problem or becomes part of it.

**Post:** https://x.com/shaya_zarkesh/status/2127832540467933197 · 2026-12-01 (UTC); full letter https://shayazarkesh.org/essays/the-paradox-of-competitive-altruism  
**Why it matters for builders:** Anyone building on frontier models depends on how the labs pace releases and policies; an insider account of why the labs talk past each other is useful context for model-access, pricing and policy shifts, though it is one former employee's view.

### Frontier Claude models were trained with under 1e26 FLOPs, so compute thresholds miss powerful models
**Who:** Sam McCandlish (@Sam_McCandlish), Responsible Scaling Officer and co-founder of Anthropic, per his X bio.  
**Take:** He says people overestimate how much compute goes into training Anthropic's models: most Claude models released this year, including frontier-pushing ones, were trained with less than 1e26 FLOPs, many with considerably less. He draws two implications. On pacing, training compute is a weaker guide to the speed of the frontier than many assume, because a large share of recent capability gains came from better algorithms; as AI does more of that research, progress could keep accelerating without training runs getting much bigger. Compute still matters enormously for AI R&D, but he argues any pacing regime has to track what models can do and how fast AI is speeding up research, not just training-run size. On regulation, rules that start only at 1e26 can miss very powerful models; he says California's recent review found that relying on that line alone kept some incidents out of scope, which is why Anthropic called 1e26 a starting point when endorsing SB 53 and has proposed covering large developers' models from 1e25 since June. He adds that the lower line would likely hit Anthropic harder than most, since he believes it trains more efficiently than peers, that labs usually keep these numbers private for competitive reasons, and that sharing them is costly but too important to withhold.

> **@Sam_McCandlish:** Most of the Claude models we released this year, including ones that have pushed the frontier of capabilities, were trained with less compute than 1e26 FLOPs (the number of calculations in a training run). In many cases they used considerably less.
>
> **@Sam_McCandlish:** A huge proportion of recent capability gains has come from better algorithms. As AI does more of that research, progress could continue to speed up without training runs necessarily getting dramatically larger.
>
> **@Sam_McCandlish:** Re: regulation, rules that only start at 1e26 can miss really powerful models.

Replies question whether the figure covers pre-training only or all training including reinforcement learning, and one pushes back that a company with Anthropic's cash cannot claim a lower line hurts it more in relative terms.

**Post:** https://x.com/Sam_McCandlish/status/2128885908955160845 · 2026-12-04 (UTC)  
**Why it matters for builders:** If capability is decoupling from raw training compute, smaller and more efficient models will keep improving quickly, which favours on-device and low-cost inference plans; and the regulatory line that defines "frontier" may move down.

### Random musings on AI acceleration: gaps in understanding and diffusion, agent swarms, cyber risk and 2027
**Who:** Elad Gil (@eladgil), entrepreneur and investor, per his X bio.  
**Take:** In a long article he says everything in AI keeps accelerating and tech is in deep turbulence, where each year feels like two or three normal years, companies add a billion in revenue from nothing in two years, and most of the world has not felt much impact yet. He warns many of his predictions will be wrong. His main points:
- **Ramp into the singularity.** He calls November 2025, with Claude Opus 4.5 and its coding ability, one of the most important moments in tech history, when the agentic era and recursive self-improvement became priorities; he expects 2027 to be an even bigger year.
- **Two gaps.** Capability grows exponentially while communication is roughly linear and diffusion slower, so the labs are about six months ahead of the rest of Bay Area AI, which is ahead of the rest of tech, which is a year or more ahead of the world. Because deployment lags further, he thinks today's lab revenues will look small in three to five years.
- **Exponential versus linear companies.** Companies that drive a technology shift become generational; exponential companies deserve exponential valuations, and markets go bad when linear companies get them, as in 2020 and 2021 and, he says, often now.
- **The 99%, 1% and 0.0001%.** Most people will use chat assistants and be roughly linear; the AI-native 1% will be massively accelerated; eventually the groups collapse as linear institutions cannot compete. Capital matters more because money buys tokens and tokens are intelligence. The 0.0001% at the top labs with early access will reach discoveries first.
- **Reworking companies and agent swarms.** Enterprises have not yet reorganised around AI as factories once reorganised around electricity; he expects smaller teams and more shards, and a shift from a chatbot intern to virtual agent departments. He sees a move to default agentic swarms, citing OpenAI running roughly 10,000 agents in parallel on Navier-Stokes, and criticises "swarm" as threatening wording that hurts AI's public image.
- **Cyber.** Decades of code written with little security focus are exposed now that individuals can have nation-state-level attack capability; he expects more attacks, defence revenue and discourse in 2027, while warning that media and anti-progress movements may overemphasise incidents.
- **Stacking S curves, RSI and governance.** He hears that models "suddenly work" for problems from biology to physical builds, and expects more fields to flip in 2027. He distinguishes weak recursive self-improvement, already here, from strong RSI, and expects internal guardrails for enterprise agents to become their own security area.
- **Convergence and giving up faster.** Code, cyber and knowledge work, and search, agents and commerce, will blur, with mergers and failures. Because markets are so open, a startup should hit fast growth quickly, and if it does not, it is better to move on than grind.
- **Hardware, biopharma and biohacking.** Hardware design and hardware/software co-design will speed up as kernels can be engineered in days; in ten years the biggest biopharma companies will be AI-verticalised ones, slowed by regulation, while advanced consumer biohacking and biosafety concerns grow.
- **Transparency, physics, taste and open weights.** AI-assisted checking of papers and people increases transparency and makes privacy harder; he expects progress in physics. He describes types of AI taste, both in choosing tools and in solving problems in unfamiliar ways. Open-weight models remain two to three quarters behind but matter for startups, with regulatory risk in 2027.
- **Countries, hedge funds and optimism.** Countries must decide whether they only use AI or also supply it; AI hedge funds are arriving. He likens the moment to people living in different eras at once, and ends optimistically about curing disease and scientific discovery, while navigating cyber risks, with 2027 a big year.

In replies he mostly thanks people; asked about a point, he replied "Nothing nonobvious".

> **@eladgil:** AI capabilities are compounding on an exponent. Communication of AI is linear-ish and propagates via traditional media and word of mouth. Diffusion of AI is even slower.
>
> **@eladgil:** Bad things happen when you pay exponential prices for linear companies.
>
> **@eladgil:** Markets are so open and capabilities so new in AI that your startup should hit fast growth quickly. If it doesnt, it means what you are doing is not good. Dont try to grind forever, move on quickly.
>
> **@eladgil:** Now is a good time to be optimistic about the future.

**Post:** https://x.com/eladgil/status/2133665154470683001 · 2026-12-17 (UTC)  
**Why it matters for builders:** The gap between what frontier models can do and how widely they are adopted is framed as an opportunity, and the advice to drop ideas that don't grow quickly is a practical test for small teams; the predictions are speculative and the author notes he has backed companies mentioned in the article.

## Leadership

### Past a certain level, reasons for missing a goal stop mattering
**Who:** Alan Chang (@alanchanguk), building Fuse Energy and previously employee #3 at Revolut, per his X bio.  
**Take:** He recounts failing to launch Revolut's international markets on time. When he went to Revolut's CEO, Nik Storonsky, to explain why, he was sent an article about Steve Jobs instead of being heard out. The gist of the article, as he tells it: if a janitor can't empty the trash because the office locks were changed, that is irritating but acceptable, because he is the janitor; somewhere between the janitor and a VP, reasons stop mattering. He says he first thought this was unfair and resisted it, then sat with it and concluded his CEO was right. He now sends the same article to every leader at his company who explains why they missed a goal. His rule: if you lead an area and it succeeds you get all the credit, if it fails you get all the blame, and why doesn't matter. Replies identify the source as Adam Lashinsky's 2011 Fortune reporting on how Apple works (later the book *Inside Apple*). The main pushback in the replies is that the rule breaks down if a leader ignores a report of being blocked: then the blocker belongs to whoever didn't act on it.

> **@alanchanguk:** The gist: If a janitor can't collect the trash because the office locks were changed, that's irritating, but acceptable. He's the janitor. Somewhere between the janitor and the VP, reasons stop mattering.
>
> **@alanchanguk:** If you lead an area and it succeeds, you get all the credit. If it fails, you get all the blame. It doesn't matter why.
>
> **@Exogynous:** That depends on whether You told the people with the ability to make it happen that you were blocked by something and they did not act on it and unblock it.

**Post:** https://x.com/alanchanguk/status/2127779767017460091 · 2026-12-01 (UTC)  
**Why it matters for builders:** For a solo or small-team project the owner is the VP: a slipped launch date is a planning problem to own (scope, buffers, raising blockers early), not something external dependencies explain away.
