# TasteSkill v2.6: better layouts, a separate copywriting skill and local browser checks for agent-built sites

**X post:** https://x.com/LexnLin/status/2133691072274391499  
**Author:** Leon Lin (@LexnLin), creative AI, per his X bio · posted 2026-12-17 (UTC) · 3,463 likes, 66 replies  
**Source:** the post, the author's thread and replies, and the GitHub repo and changelog (https://github.com/Leonxlnx/taste-skill)

## What it is
Leon Lin released TasteSkill v2.6, a set of agent skills meant to stop coding agents from producing generic AI-looking websites, portfolios and dashboards. The announcement highlights better layouts, a copywriting skill and clean designs. The README describes the 2.6 flow: give the skill a brief and assets, and it picks a layout, writes the copy and checks the result in a browser.

The changelog for 2.6.0 (2026-12-17) lists many concrete additions:
- Copy guidance that looks for one useful fact in the brief before writing product copy, and checks that a verb fits both objects in a joined sentence.
- Tools for original visuals: two-ink illustrations, abstract gradient or layered-sheet openings, wordmarks drawn from several original alphabets, and lettering finishes such as chrome, glass or wool.
- Layout checks at 320px width with larger browser fonts, pointing to a local screenshot when numbers break, labels clip or the page grows too wide.
- Dashboard checks for counts and rates, button weight per bundled font, and alternate line breaks for split names.
- A contact sheet for comparing fitted opening designs, including phone crops.
- Public page headers with a brand typeface, short navigation kept visible on phones, and crowded rows folded into a native popover.

Distribution: a compact design package with the writing guide, style selector, short design guides, offline tools and local browser review, with no account or API key needed; a writing-only package; and two offline demos. The author says in the thread that it is open source, that older skills were moved to a classics repo, and that skills need updates as models change. On a security scan circulating in replies, he says it came from a November 2 scan of the old 2.1 version, that the two flagged third-party links were removed in 2.5.0, and that 2.6 does not contain them; the skill still opens a local browser to check the page.

## Thread highlights
> **@LexnLin:** Give it a try it on an existing site! [install command for the skills CLI] prompt "use taste skill to redesign the website. keep the brand"

> **@LexnLin:** the old skill were good maybe 8months ago. moved to tasteskill-classics repo now models change and skills need updates all the time. there have been MANY updates since I moved the other old skills away, should be like crazy better if you tested the version before lol

> **@LexnLin:** that's from a 2 Nov scan of the old 2.1 version. it flagged two third-party links in a list of studied sites and ive removed them in 2.5.0 the next day, and v2.6 doesn't contain them. ill request a new scan. it still opens a local browser to check your page,so thats sth the scan

> **@aymanchafai:** As a front-end dev, AI layouts got good fast. What it still misses is hierarchy under real data: long names, empty states, error states. Design taste is mostly deciding what to do when the content is ugly.

> **@uzixxxnft:** Design skill is the right layer to fix. The missing piece is letting the agent check its own output: a short rubric on hierarchy, spacing and contrast turns taste from a vibe into a pass or fail the model can run before it ships.

## Implications
- **Agent workflows:** design skills age as models change, so pin a version and re-test after upgrades rather than assuming an old skill still helps.
- **Design review:** the useful pattern is a skill that checks its own output in a local browser at narrow widths, which turns taste into concrete failures.
- **Game dev:** the same ideas apply to game landing pages, store pages and web-based game menus: real data, long names and small screens expose weak layouts.
- **Security:** read third-party skills before installing them, and note that this one opens a local browser during review.
- **Experiment:** take one existing landing page, run a redesign with the brand kept, and compare before and after at 320px and desktop widths, scoring hierarchy, overflow and copy specificity.

## Tags
`skills` `design` `ui` `copywriting` `frontend` `agent-workflow` `open-source`
