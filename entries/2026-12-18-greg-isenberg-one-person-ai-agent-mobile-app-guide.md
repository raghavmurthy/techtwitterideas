# Greg Isenberg's guide to building and running a mobile app alone with a fleet of six AI agents

**X post (article):** https://x.com/gregisenberg/status/2134031580272238781  
**Author:** Greg Isenberg (@gregisenberg), host of The Startup Ideas Podcast and CEO of Late Checkout, per his X bio · posted 2026-12-18 (UTC) · 3,764 likes, 179 replies  
**Source:** the X article and replies

## What it is
A long guide for building a mobile app as one person with AI agents. It opens with the claim that tiny teams already make $1M to $80M a year from a single AI-powered mobile app, the $80M example being a three-person team behind the app heyyyy. The guide is organised around six agents that share one folder and hand work to each other through files, above all a complaints file built from user reviews. It says it works with Claude, Grok, ChatGPT or Gemini, and that the human approves anything that spends money, gets published or is submitted to Apple. Prompts and install commands in the article are described here, not reproduced.

- **Setup.** A Mac with Xcode and the Apple Developer Program. He describes connecting agents to Xcode through its MCP bridge, Apple's plugin for Claude Code, and the open-source XcodeBuildMCP for building, running the simulator and reading logs. He recommends SwiftUI-focused skills such as Paul Hudson's SwiftUI Pro, and the App Store Connect CLI for uploads and store listings.
- **Scout: find it.** Look for apps people already pay for but dislike: real revenue, a rating under 3.5 and no update in six months or more. Check keyword difficulty, follow "You Might Also Like" apps, or start from an unsolved problem felt away from a desk. Consider underserved audiences, check competitors' ads in the Meta Ad Library, and ask the agent which candidate looks tempting but is a trap. Revenue estimates are for comparison only.
- **Researcher: validate it.** Pull reviews with an open-source scraper, cluster the 1 and 2 star reviews into the top five complaints with counts and quotes, and save them to complaints.md. Read 3 star reviews separately for calm feedback, and 4 and 5 star reviews for what must not be lost. Sort complaints into price, bugs and product, preferring product complaints. Search Reddit for "alternative to" threads. Stop if reviews are mostly happy. Optionally test demand with short slideshow posts before building.
- **Builder: build it.** Give the agent complaints.md and require each screen to answer a complaint, building in SwiftUI, and building, running and screenshotting after each change. Suggested rules include standard Apple controls, accessibility identifiers, demo data, never editing the Xcode project file by hand, one screen at a time, simplifying, and asking before deleting files, changing prices or submitting. For looks, keep a folder of admired screenshots, use Apple's controls, and use a second model to critique the first. Additions older apps may lack: on-device AI through Apple's Foundation Models, with Apple's private cloud model for larger jobs for eligible small developers; App Intents so Siri and Shortcuts can use the app; and an import button from the app users are leaving. He warns Apple rejects copycats.
- **Tester: test it.** Use Maestro to write one test per complaint, run on small and large iPhones and iPad, and count taps against the competing app. Add crash reporting and privacy-friendly analytics before testers, recruit about 20 testers from the saved Reddit threads through TestFlight, and run a pre-submission audit for common rejection reasons.
- **Pricing agent: monetize it.** Set up payments before launch with RevenueCat and Superwall. Show the paywall after the first win, not at launch. He cites RevenueCat's 2026 report that hard-paywall apps converted about five times better than freemium by day 35, recommends annual as the default, suggests testing trial length, showing a trial timeline, watching the first month of annual subscribers, and enabling win-back offers.
- **Growth agent: grow it.** He introduces "content format fit": one repeatable way of showing the app that also works when someone else makes it. Find outlier videos that get far more views than the account has followers, grouped by format.
- **After launch.** The last section distils agent departments from the heyyyy team's setup, as described on his podcast.

## Thread highlights
> **@nwabishop:** I'd put one skill right beside it: knowing which jobs to keep. In a small business I'd keep the apology and the final price human. What would you never hand over?

> **@oIoXSe9ast97411:** 1 person, $80M — the moat is no longer headcount. It's taste + distribution, and AI agents just exposed who never had either

## Implications
- **Agent workflows:** the pattern of role briefs plus one shared research file that drives building, testing, store copy and marketing is reusable beyond apps.
- **Mobile and game dev:** mobile games face the same App Store review, paywall and discovery problems; review mining and tap counting apply to game onboarding and stores too.
- **Verification:** separate builder and tester models, screenshot checks after each change, and tests derived from complaints reduce agents approving their own work.
- **Evidence limits:** revenue figures for example apps and conversion statistics are as cited in the article.
- **Experiment:** pick one poorly rated paid app in a niche, cluster its negative reviews into five complaints, and turn each into a test before building a small prototype that answers them.

## Tags
`mobile` `ios` `agents` `agent-workflow` `skills` `mcp` `app-store` `growth` `monetization`
