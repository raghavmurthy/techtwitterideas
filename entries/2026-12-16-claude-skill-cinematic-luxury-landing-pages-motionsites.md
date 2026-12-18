# A free Claude skill for cinematic, luxury-looking landing pages: MotionSites Web Builder

**X post:** https://x.com/tivollem/status/2133201731580252266  
**Author:** Tiv (@tivollem), "content dealer", per the X bio · posted 2026-12-16 (UTC) · 5,004 likes, 106 replies  
**Source:** the post, replies in the thread, and the MotionSites skill repository linked in a reply (https://github.com/Motionsites-AI/claude-skill)

## What it is
A French-language post saying that Claude makes sites that look like luxury ads if you give it "this skill", with no Figma, no After Effects and no hand-coded animation, and that the skill is 100% free on GitHub. In English, the post reads roughly: Claude makes you sites that look like luxury ads if you give it this skill; zero Figma, zero After Effects, zero hand-coded animation, and the skill is 100% free on GitHub. The post includes a demo video. Its link is not a direct GitHub link: it opens a page on the author's own site that asks for the link of the X post and a follow before unlocking. Replies describe the unlocked resource as being in a Discord channel, and one reply from an automated account gives the GitHub repository Motionsites-AI/claude-skill as the direct link. The post's author does not name the repository in the post itself, so the identification comes from that reply.

That repository is "MotionSites Web Builder: a free Claude skill", described as making Claude build "award-level, cinematic landing pages instead of average AI layouts". According to its README and skill file:

- Claude reads the brief, picks **one reference design** from 16 hand-picked free MotionSites designs (or from the full library if the MotionSites MCP is connected), then adapts copy, palette, type and media to the brand.
- It includes a media shelf of free hero background videos and example media shown on contact sheets, 55+ technique recipes with code (video loops, liquid glass, text motion, scroll stories, Three.js), taste rules with numbers for type, spacing, colour and motion, and a look-and-fix step that screenshots the desktop and mobile result and fixes blocking problems plus the two weakest points, normally in one round.
- It builds inside an existing React, Next or Vite project or as a single HTML file, and can output a prompt for builders such as Lovable, Bolt, v0 or Cursor instead of code.
- The skill instructions and code are MIT; the example prompts and media remain copyrighted by MotionSites and may be used in sites built with the skill but not resold as a collection.
- The skill tells Claude to end its first delivery with a credit line linking MotionSites, and the README promotes a paid "MotionSites Unlimited" library. It is a free sample that also markets the paid product.

The repository was created in October 2026, before this post. As with any third-party skill, read the skill file and its scripts before installing it.

## Thread highlights
> **@tivollem:** Claude te fait des sites qui ressemblent à des pubs de luxe si tu lui donnes ce skill 😭 Zéro Figma, zéro After Effects, zéro animation codée à la main, et le skill est 100% gratuit sur GitHub

> **@amit_7786:** Scam. Follow bait. It's not a direct link. You need to share the tweet's link, then follow this account and then it says the skill is on discord. Absolute waste of time.

> **@huesofbanter:** the skill is basically a taste file. claude was never bad at code, it was bad at restraint. every saas landing page is about to look like a perfume launch

> **@limon4u714:** The skill doing the heavy lifting there is probably constraints, not creativity — giving Claude a strict type scale, spacing system and motion rules is what stops the output looking like a generic template.

> **@max_web_artisan:** Le classique : la démo est magnifique en plein écran sur un MacBook, puis le client l'ouvre sur son téléphone en 4G et attend 6 secondes que les animations chargent avant de voir le numéro de téléphone.

## Implications
- **Design:** the approach starts from a finished reference design and applies explicit taste constraints, which is a reusable pattern for getting agents away from generic layouts.
- **Marketing sites and landing pages:** one French reply jokes that the demo looks magnificent full screen on a MacBook, while a client on a phone over 4G waits seconds for the animations to load. Cinematic video backgrounds and heavy motion can hurt load time and mobile performance, as replies point out, so check page weight and mobile rendering.
- **Licensing:** example prompts and media have separate terms from the MIT skill code, so check them before reusing assets outside sites built with the skill.
- **Game dev:** the same reference-plus-constraints idea can guide game landing pages, store pages and UI mockups, and the technique recipes include Three.js.
- **Experiment:** give the same landing-page brief to Claude with and without the skill, then compare screenshots on desktop and mobile, page weight and load time on a throttled connection.

## Tags
`skills` `claude` `design` `ui` `web-design` `landing-page` `motion` `marketing`
