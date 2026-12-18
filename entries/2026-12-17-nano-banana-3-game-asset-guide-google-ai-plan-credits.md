# Nano Banana 3 for game asset design: a 10-scenario guide built on the gemini-api CLI, plus Google AI Pro and Ultra API credits

**X post:** https://x.com/LyalinDotCom/status/2133650826304585907  
**Author:** Dmitry Lyalin (@LyalinDotCom), Google DeepMind and Google AI Studio, per the X bio · posted 2026-12-17 (UTC) · 517 likes, 32 replies  
**Source:** the post, replies in the thread, the game asset guide (https://game-center-nb3.web.app/) and Google's credits page (https://aistudio.google.com/learn/use-google-ai-plan-credits-in-ai-studio)

## What it is
A reminder post saying that people who want to use Nano Banana 3 for game asset design and have Google AI Pro or Ultra subscriptions "have API credits", with one link on how to unlock the credits and one link to a game asset guide. The author posted the same guide a day earlier as "Nano Banana 3 + gemini-api CLI is your ultimate asset pipeline".

The guide, "Build every asset in your game", presents ten visual, step-by-step workflows for turning image generation through the gemini-api command-line tool into a 2D, 2.5D and 3D art pipeline. Each scenario can be run by hand or handed to a coding agent through a companion skill; the guide offers the ten skills as a download. The scenarios are:

1. **144-slice sprite stacking:** a 2×2 orthographic sheet carved into flat horizontal slices that spin in a 2D engine.
2. **Characters and consistent casts:** one transparent character anchor reused for turnarounds, callout sheets, dialogue busts and style swaps.
3. **2.5D normal maps and lighting:** sprite normal maps, lit sprite packs and relights.
4. **Multi-layer parallax worlds:** side-scrolling scenes split into aligned depth planes.
5. **Sprites, cutout rigs and paper dolls:** sprite grids, in-betweens, and Spine 2D or Live2D-ready assets.
6. **Pixel art and retro palettes:** palette-locked sprites, faction recolours and small asset kits.
7. **Seamless tilesets and level maps:** seamless tiles, autotiles and blockout-to-map conversion.
8. **3D PBR materials, UVs and skyboxes:** PBR map sets, trim sheets, heightmaps and skyboxes.
9. **Voxel dioramas and isometric kits.**
10. **VFX, game UI, SVG and localization:** particle flipbooks, UI frames, loot icons and localized menus.

The guide describes gemini-api as Google's official command-line tool for calling Gemini models, and says it is not a coding harness.

Google's credits page says Google AI Pro and Ultra plans include monthly Google Cloud credits through the Google Developer Program: $10 for Pro, $40 for Ultra 5x and $100 for Ultra 20x, none for Plus. Credits accumulate and each grant is valid for 12 months. To use them, the page says to set up prepaid billing in AI Studio with a deposit of at least $5, then apply the credits on the Google Developer Program benefits page. The promotional credits are used before the prepaid balance. Many replies complain that finding and activating the credits is confusing or asks for a deposit or card. Some users report being asked for $30 instead of $5; those reports are unverified.

## Thread highlights
> **@LyalinDotCom:** Just a reminder 🚨... if you're interested to use Nano Banana 3 for game asset design and have Google AI Pro or Ultra subscriptions, then you have API credits.

> **@Bea20300:** I hope one day really Dmitry that Google recognises a simple page that simply says: available credit & membership credit. that page you shared needs world scientists to decipher it.

> **@iammahmoud15:** Why do i have to pay $5 to get my credits i paid for?!!!

> **@Evandro_miguel_:** The API doesn't work for Pro accounts from Brazil. It asks for 30 USD as a deposit to be able to use it, which is a bit of a joke, as the program should give around 10 USD per month for Pro users. Maybe is a bug on my account? not sure but it asks for me.

> **@ctrlvibedev:** Used it to make all my UI icons, and main menu art. You guys are doing an amazing job!

## Implications
- **Asset pipeline:** the guide's pattern is to generate a structured sheet (grids, anchors, depth planes, map sets) and then slice or reuse it, which keeps characters and props consistent across frames.
- **Game dev:** scenarios such as sprite stacking, parallax layers and PBR map sets target engine-ready outputs rather than single illustrations, so they can feed 2D engines or Blender materials with less manual cleanup.
- **Cost:** subscribers may already have monthly API credits, but activating them requires billing setup and a deposit, and generated images still consume credits.
- **Agent workflows:** the companion skills let a coding agent run the asset commands, so review generated assets and spending as part of the loop.
- **Experiment:** pick one character, generate an anchor image and a turnaround with the character workflow, slice a 4×4 sprite grid, and record how many generations and how much credit it took to get a consistent set.

## Tags
`nano-banana` `gemini` `game-dev` `asset-pipeline` `2d` `pixel-art` `3d` `skills` `subscriptions`
