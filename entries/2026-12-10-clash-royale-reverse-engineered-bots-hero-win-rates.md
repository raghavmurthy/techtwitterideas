# Reverse engineering Clash Royale: a bots flag on Trophy Road and win rates for hero card versions

**X post:** https://x.com/ayoships/status/2131084667126427740  
**Author:** Ayo O (@ayoships) · posted 2026-12-10 (UTC) · 8,299 likes, 168 replies  
**Source:** the post (a 104-second video, not summarised here), the author's replies, and other replies

## What it is
The post is a short video titled as a reverse-engineering of Supercell's Clash Royale. The written details come from the author's own replies. Per the author, the game client has a setting called BotsEnabled that is switched on for Trophy Road, the main ranked ladder. To check it, the author used Clash Royale's official public API to pull about 61,000 Trophy Road battles, plus each opponent's own battle history, and used the two together to identify bot opponents and analyse when they appear.

The author also compared card variants: evolution versions of cards win more, but players running the hero version of a card win less than players running the normal version at the same trophy and card levels. Even above 10,000 trophies, 11 of 15 heroes still do worse. The comparisons stayed within 1,000-trophy bands so players in different brackets were not weighed against each other. Replies are split between players who say ladder bots have been known for years, sceptics who doubt the conclusions without source code, and alternative explanations for the hero numbers.

## Thread highlights
> **@ayoships:** In the app they have a setting called BotsEnabled that's switched on for Trophy Road. So I used Clash Royale's official API to pull about 61,000 Trophy Road battles along with every opponent's own battle history.

> **@ayoships:** Evo versions win more but players using the hero version win less than players running the normal at the same trophy/card levels. Even above 10k trophies, 11 out of 15 heroes still do worse.

> **@pumduppyboi:** If I had to guess it's just evolutions being stronger. Running a hero means you lose out on a champion, and running a 2nd means you lose an evo in your flex slot.

> **@godly_000:** most players in ladder treat the abilities like they must be used every time which makes them worse than base versions

> **@JagexIsEpic:** AI is just hallucinating. There is no way to know this without source code

## Implications
- **Matchmaking bots are discoverable from public data:** if a game exposes per-player battle logs, bot opponents leave statistical fingerprints (missing histories, odd profiles); any bot-fill system should assume players will find it and decide up front how open to be about it.
- **Stratify before comparing balance:** comparing variants only within narrow skill or trophy bands is the minimum needed to avoid Simpson's-paradox conclusions in balance dashboards.
- **Agents make this kind of analysis cheap:** pulling tens of thousands of matches from an API and running banded comparisons is a well-scoped job for a coding agent, for competitor research or for a game's own telemetry.
- **Experiment:** for a small Unity prototype with two versions of one ability, log 1,000 simulated or playtest matches with player skill, then have an agent produce win rates per version within skill bands and flag where the overall rate disagrees with the banded rates.

## Tags
`game-dev` `mobile` `game-balance` `matchmaking` `reverse-engineering` `data-analysis` `telemetry`
