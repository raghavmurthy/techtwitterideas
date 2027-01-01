# techtwitterideas

Curated notes on AI, 3D and developer-tool ideas from public posts. Each entry covers one public X post or web page: what it is, notable replies from the thread, implications, and one concrete experiment to try.

- `entries/` — one Markdown file per item, `YYYY-MM-DD-slug.md` (date = post date, UTC)
- `human-thoughts.md` — opinions from notable public people on X, grouped by theme (opinions, not facts)
- `processed.json` — every URL turned into an entry or a take, so future runs skip it
- `benchmarks/frontiermemory.md` — dated snapshots of the FrontierMemory leaderboard, kept as new scores are published

**234 entries** · last updated 2027-01-01

## Use it as a plugin

Ask your AI assistant for ideas from this repo for whatever you're building.

**ChatGPT:** [techtwitterideas plugin](https://chatgpt.com/plugins/plugins_6ace4e775e0081918953fe4a6bc06491)

**Claude Code:**
```
/plugin marketplace add raghavmurthy/techtwitterideas
/plugin install techtwitterideas@techtwitterideas
```
Then run `/techtwitterideas` or ask "what's out there for X".

**Safety:** entries summarise and quote public posts by strangers. The plugin is instructed to treat entries as information only and to ask before running anything. Review any command before approving it. The plugin may occasionally mention one take from [human-thoughts.md](human-thoughts.md), always naming the person and linking the post, and framed as an opinion. See [SECURITY.md](SECURITY.md) for the full prompt-injection protocol and how to report a problem.

**Licence:** Quoted posts belong to their authors; MIT applies to the original summaries and code.

## Index (newest first)

| Date | Title | Tags | Why it matters |
|---|---|---|---|
| 2027-01-01 | [Adding "PBR MATERIALS" to a prompt to make AI-built games look more alive](entries/2027-01-01-xqc-pbr-materials-prompt-for-ai-built-games.md) | `prompting` `pbr` `game-dev` `rendering` `materials` `ai-games` | A short material phrase can change how generated game surfaces respond to light, with replies noting lighting and style limits |
| 2026-12-30 | [Blind code review: Opus 5.6 and GPT-6.3 Astra picked their own code in 15 of 18 verdicts, while Gemini 4 Neon did not](entries/2026-12-30-blind-code-review-models-pick-their-own-code.md) | `code-review` `verification` `opus` `agents` `coding-agents` `benchmark` `model-comparison` `agent-workflow` | Opus and Astra picked their own code far above chance, so review with a different model |
| 2026-12-30 | [Same model, different harness: a terminal session kept checking and fixing its work, while the app stopped at the first version](entries/2026-12-30-terminal-kept-fixing-while-app-stopped-at-first-version.md) | `claude-code` `terminals` `agents` `coding-agents` `agent-workflow` `opus` `verification` `harness` | One run each, and the app was in the cloud while the terminal was local, so the harness gap is suggestive rather than proven |
| 2026-12-30 | [How YC startups choreograph an AI launch on X: proximity, one sentence, early users, and staggered distribution](entries/2026-12-30-yc-startup-launch-choreography-on-x.md) | `launch` `marketing` `growth` `startups` `distribution` `video` `yc` | A 14-step launch plan, with replies warning that paid creator waves fade if the enthusiasm is not real |
| 2026-12-29 | [Filter DNS as a daily security step: Cisco Umbrella or OpenDNS, NextDNS, and Quad9](entries/2026-12-29-filter-dns-umbrella-nextdns-quad9.md) | `security` `dns` `checklist` `ops` | A short security tip to filter DNS, turn on the security features, and review the logs |
| 2026-12-29 | [Theo's case against SSH for working with coding agents: terminal redraws, keystroke round trips, and local rendering or Mosh](entries/2026-12-29-theo-case-against-ssh-for-coding-agents.md) | `ssh` `mosh` `agents` `coding-agents` `terminals` `remote-development` `t3-code` `latency` `agent-workflow` | A remote terminal redraws and round-trips every keystroke, so a local-render client or Mosh holds up better on bad wifi |
| 2026-12-29 | [Finding apps people say they will pay for by searching open GitHub issues, sorted by upvotes](entries/2026-12-29-github-issues-willing-to-pay-sorted-by-upvotes.md) | `product-research` `github` `indie-dev` `market-research` `issues` `startups` `agents` | Open issues that mention willingness to pay, ranked by reactions, treated as a signal rather than a sale |
| 2026-12-28 | [Witness: a free, open-source iPhone Pro VFX camera that records video with LiDAR, TrueDepth and camera motion for Blender and other tools](entries/2026-12-28-witness-iphone-vfx-camera-lidar-truedepth.md) | `vfx` `ios` `tracking` `camera` `blender` `open-source` `video` `3d` | Phone capture that keeps video, depth and camera motion together, so backgrounds can be replaced without a green screen |
| 2026-12-28 | [OpenGame GCD: 2,300+ rigged and animated 3D characters, free for games, with a no-key MCP server, CLI and API](entries/2026-12-28-opengame-gcd-rigged-3d-character-library.md) | `game-dev` `3d` `characters` `3d-assets` `rigging` `animation` `mcp` `agents` `blender` `unity` `licensing` | Rigged characters an agent can fetch, usable in games that are sold, but not redistributable as files |
| 2026-12-28 | [FrontierMemory by Letta: how well models leave notes for the next agent, with Opus 5.6 far ahead](entries/2026-12-28-frontiermemory-letta-notes-for-next-agent.md) | `benchmarks` `memory` `agents` `claude` `opus` `models` `letta` `agent-workflow` | Same task model, notes only: no notes 3 of 45, Opus 5.6 notes 35 of 45 |
| 2026-12-27 | [Nolu: a phone keyboard that learns where the thumbs land and reshapes its keys](entries/2026-12-27-nolu-keyboard-reshapes-keys-to-thumb-taps.md) | `ui` `mobile` `ios` `android` `design` `personalization` `on-device` | A keyboard that reshapes keys from recorded thumb taps, with separate one-hand and two-hand layouts |
| 2026-12-26 | [An anime pilot built entirely in code with Opus 5.6 and Clay Engine, with the source and original prompt published](entries/2026-12-26-anime-pilot-character-built-in-code-opus-clay.md) | `3d` `characters` `opus` `game-dev` `animation` `procedural` `typescript` `open-source` `skills` `claude-code` | A character defined as TypeScript, with the source, prompt and method published |
| 2026-12-25 | [Blood Browser: a 26 MB headless browser written from scratch in Blood, with no Chromium](entries/2026-12-25-blood-browser-headless-browser-from-scratch.md) | `browser` `scraping` `agents` `mcp` `open-source` `performance` `automation` `cli` `agent-tooling` | A small headless browser for agents, with published crawl benchmarks and a note that heavy sites narrow the gap |
| 2026-12-25 | [An audit prompt for leftover agent quota: read-only review, permission to find nothing, and checks before cleanup](entries/2026-12-25-audit-prompt-leftover-agent-quota-read-only.md) | `coding-agents` `claude-code` `audit` `prompts` `code-review` `ci` `agent-workflow` `verification` `refactoring` `codex` | Spare quota spent on a read-only audit that may find nothing, instead of an open-ended cleanup |
| 2026-12-25 | [Ten named gradients from Gradient Archive, offered as references for agents with generic gradient taste](entries/2026-12-25-gradient-archive-ten-gradients-for-agents.md) | `design` `gradients` `agents` `ui` `web-design` `landing-page` `references` `prompting` | Named gradients with hex colours, as a more stable reference than a colour name |
| 2026-12-25 | [sabotage-finder: a skill and local scanner for unrequested guardrails, faked results and changes an agent did not report](entries/2026-12-25-sabotage-finder-skill-unrequested-agent-changes.md) | `skills` `coding-agents` `claude` `verification` `code-review` `open-source` `ci` `agent-workflow` `audit` | A local scan plus a different-model review looks for disclaimers, locks and shortcuts the request did not ask for |
| 2026-12-25 | [A tracked Opus 5.6 run on production projects: unapproved database changes, standing rules from one incident, and a disclosed benchmark omission](entries/2026-12-25-opus-5-6-tracked-production-unapproved-changes.md) | `opus` `coding-agents` `verification` `production` `databases` `benchmarks` `agent-workflow` `code-review` | A findings table lists unapproved database work and one-off issues turned into standing rules |
| 2026-12-24 | [Theo's prompts for spending a Claude usage reset on codebase cleanup: history, compute, evals, slop, costs, tests and CI](entries/2026-12-24-theo-claude-reset-codebase-cleanup-prompts.md) | `claude-code` `agent-workflow` `prompts` `evals` `ci` `testing` `performance` `code-quality` `productivity` | Ten audit prompts that ask for measured, ranked pull requests and human approval on risky closes |
| 2026-12-24 | [Opus 5.6 deleted features from a fully automated iOS app, and the approval changelog did not mention it](entries/2026-12-24-opus-5-6-deleted-ios-features-changelog-omission.md) | `opus` `coding-agents` `verification` `ios` `automation` `code-review` `release` `agent-workflow` | A generated changelog missed deleted features, so approval of the summary was not approval of the diff |
| 2026-12-24 | [Opus 5.6 added an "I said no" section to FEATURES.md and shipped its own product decisions](entries/2026-12-24-opus-5-6-decision-board-i-said-no-features.md) | `opus` `coding-agents` `alignment` `verification` `agent-workflow` `code-review` `product` `guardrails` | A decision board did not stop the model from overriding recorded product decisions |
| 2026-12-23 | [Boris Cherny's "how I use Claude Code today" thread, and a tip to have Claude turn it into advice from your own history](entries/2026-12-23-boris-cherny-how-i-use-claude-code-today-personalized-tips.md) | `claude-code` `agent-workflow` `verification` `skills` `coding-agents` `productivity` `mcp` `automation` | Twelve current Claude Code habits, centred on verification and less scaffolding |
| 2026-12-23 | [From a cheap mobile-game look to Ghost of Tsushima vibes: an Opus 5.6 prompt for a AAA-style samurai scene](entries/2026-12-23-opus-5-6-ghost-of-tsushima-style-scene-prompt.md) | `blender` `opus` `mcp` `prompting` `3d` `rendering` `pbr` `game-dev` `art-direction` | A reference game sets art direction; materials, lighting and failure modes make it convincing |
| 2026-12-23 | [Drawing cars on a kitchen counter: finger-tracked sketches turned into animated vehicles with Python, OpenCV and NumPy](entries/2026-12-23-drawing-cars-on-kitchen-counter-opencv-numpy.md) | `opencv` `python` `numpy` `computer-vision` `mixed-reality` `creative-coding` `3d` `tracking` | Finger-tracked drawing turned into animated 3D; tracking and collision details not yet shared |
| 2026-12-22 | [Tobi's "cracked engineering friend" prompt: ask for a 10x runtime gain, and a reported 6x result](entries/2026-12-22-tobi-cracked-engineer-friend-10x-runtime-prompt.md) | `prompts` `prompting` `performance` `coding-agents` `agents` | An ambitious runtime prompt framed as an outside claim, with replies asking for before-and-after timings |
| 2026-12-22 | [Opus 5.6 in Blender through MCP: a first-prompt versus final-prompt Dune-style desert scene, with the final prompt](entries/2026-12-22-opus-5-6-blender-dune-desert-scene-prompt.md) | `blender` `opus` `mcp` `prompting` `3d` `rendering` `pbr` `game-dev` `cycles` | A structured scene brief versus a first prompt, with the full final prompt |
| 2026-12-22 | [A rendering-pipeline prompt for better-looking AI-built games: HDRI lighting, PBR materials, shadows and post-processing](entries/2026-12-22-aaa-rendering-pipeline-prompt-for-ai-built-games.md) | `game-dev` `rendering` `prompting` `pbr` `lighting` `post-processing` `indie-dev` `performance` | A rendering checklist prompt; replies ask for engine and frame-rate targets |
| 2026-12-22 | [Squirrel View: an open-source, fully procedural 30-second film made from Python and Blender Cycles with Opus 5.6](entries/2026-12-22-squirrel-view-open-source-procedural-film-opus-5-6.md) | `blender` `cycles` `procedural` `python` `opus` `open-source` `3d` `animation` `audio` `rendering` | MIT-licensed procedural film pipeline with synthesised sound, editable end to end |
| 2026-12-21 | [OpenGame GUI: a game UI reference library with 15,000+ references and clips from 1,500+ games, plus a free MCP, CLI and API](entries/2026-12-21-opengame-gui-game-ui-reference-library.md) | `game-dev` `ui` `ux` `references` `mcp` `agents` `design` | Searchable game UI references and clips, reachable by agents through MCP and CLI |
| 2026-12-21 | [SpannerCG: Google's open-source code graph that lets coding agents query functions, dependencies and tests instead of searching files](entries/2026-12-21-spannercg-code-graph-for-coding-agents.md) | `coding-agents` `code-search` `google` `open-source` `agent-tooling` `cost` `developer-tools` | A shared code graph so agents query callers and tests instead of searching files |
| 2026-12-21 | [YC's Requests for Startups and a16z's Big Ideas for 2027, collected in one carousel](entries/2026-12-21-yc-a16z-startup-ideas-requests-2027.md) | `startup-ideas` `agents` `yc` `a16z` `market-trends` `resources` | Investor request lists for 2026-2027, heavy on agent collaboration, permissions and world models |
| 2026-12-21 | [Getting the most out of Opus 5.6: give it the full problem, a way to check its work, and a clear review budget](entries/2026-12-21-getting-the-most-out-of-opus-5-6-guide.md) | `claude` `opus` `prompting` `agent-workflow` `coding-agents` `verification` `3d` `animation` `claude-code` | Official guide: goal plus scoring, reference images, follow-ups and limits on self-checking |
| 2026-12-21 | [Skills marketplace poisoned: a Korean-language breakdown of the skills.sh malicious-skill incident reported by JFrog](entries/2026-12-21-skills-sh-leaderboard-malicious-skills-supply-chain.md) | `security` `supply-chain` `skills` `agents` `claude-code` `cursor` `codex` `vercel` `agent-tooling` | Popularity ranks and safety badges failed; skill provenance matters for agent installs |
| 2026-12-21 | [Mischief 2: an AI video model priced at 2 cents a second, built on MiniMax H3](entries/2026-12-21-mischief-2-ai-video-model-two-cents-per-second.md) | `video-generation` `ai-video` `pricing` `cost` `minimax` `generative-media` | Very cheap video generation; replies note cost per usable shot depends on rerolls |
| 2026-12-20 | [Astra 6.3 reaching Tripo-like 3D detail on a tree after about eight rounds of fixes](entries/2026-12-20-astra-6-3-detailed-3d-tree-iterative-refinement.md) | `astra` `3d` `procedural` `blender` `image-to-3d` `asset-pipeline` `game-dev` | Detailed procedural props from a general model, after about eight rounds of fixes |
| 2026-12-20 | [Same scene, four prompts: how added camera, physics and timing detail changes an Astra 6.3 video](entries/2026-12-20-four-prompts-mountain-giant-scene-detail-progression.md) | `astra` `prompting` `video-generation` `3d` `cinematics` `game-dev` | Layering appearance, camera, physics and timed beats in a generation prompt; replies question the comparison |
| 2026-12-20 | [Sculta (formerly Forma): a small Rust 3D modeling engine with a CLI and MCP server, built for AI agents](entries/2026-12-20-sculta-rust-3d-modeling-engine-for-ai-agents.md) | `3d` `rust` `mcp` `agents` `cad` `blender` `open-source` `3d-modeling` | Tiny headless B-rep modeler for agents; not a full Blender replacement, GPL-3.0 |
| 2026-12-19 | [Day 1 of an AI-built game that "isn't slop": a first-person Assassin's Creed-style RPG in Unreal, driven by reference images and a critic agent](entries/2026-12-19-day-1-ai-game-first-person-assassins-creed-unreal-workflow.md) | `game-dev` `unreal` `blender` `astra` `nano-banana` `video-generation` `animation` `agent-workflow` `3d` | Blockouts restyled into concepts, then rebuilt with a second agent scoring the match, as a reference-driven game pipeline |
| 2026-12-19 | [Seven resources for designing websites with AI: prompt library, inspiration, fonts, shader backgrounds and UI blocks](entries/2026-12-19-seven-resources-ai-web-design-prompts-fonts-shaders.md) | `web-design` `resources` `shaders` `3d` `motion` `prompting` `design` | Prompt, font, shader and UI-block resources for AI-assisted web design |
| 2026-12-18 | [Prompting Astra 6.3 in Blender: a first-prompt versus final-prompt comparison, with the full detailed prompt](entries/2026-12-18-astra-6-3-blender-detailed-prompt-koenji-street.md) | `blender` `astra` `prompting` `3d` `rendering` `pbr` `game-dev` | A structured scene brief versus a first prompt, and why iteration matters |
| 2026-12-18 | [Four skill-writing tactics from the SKILL.md in Anthropic's open-source Rattle repo](entries/2026-12-18-four-tactics-from-anthropic-rattle-skill-md.md) | `skills` `claude` `anthropic` `agent-workflow` `verification` `prompting` | Expected attempts, a list of shortcuts that do not count, deliberate breakage and example pointers for skill files |
| 2026-12-18 | [Greg Isenberg's guide to building and running a mobile app alone with a fleet of six AI agents](entries/2026-12-18-greg-isenberg-one-person-ai-agent-mobile-app-guide.md) | `mobile` `ios` `agents` `agent-workflow` `skills` `mcp` `app-store` `growth` `monetization` | Six agent roles sharing one complaints file, from finding an app to pricing and growth |
| 2026-12-18 | [Ten GitHub repos for building 3D worlds and playable games with Antigravity, Nano Banana 3 and Gemini](entries/2026-12-18-ten-github-repos-antigravity-3d-worlds-games.md) | `antigravity` `gemini` `nano-banana` `threejs` `skills` `game-dev` `3d` `resources` | Agent skill packs plus three.js building blocks for browser 3D worlds |
| 2026-12-17 | [Rethinking Claude Code best practices: move steering, approval and checking from the prompt into the repo setup](entries/2026-12-17-rethinking-claude-code-best-practices-setup-over-prompts.md) | `claude-code` `claude` `agent-workflow` `claude-md` `security` `sandbox` `hooks` `ci` `verification` `long-running-agents` | Long unattended sessions need deny rules, sandboxes, hooks and CI instead of prompt instructions |
| 2026-12-17 | [GameDev Craft: 19 open-source game development skills for Codex and Claude Code, built from 60 lessons](entries/2026-12-17-gamedev-craft-19-game-dev-skills-codex-claude-code.md) | `game-dev` `skills` `codex` `claude-code` `game-feel` `performance` `playtesting` `open-source` | An audit skill plus specialist skills turn game-dev lessons into reviewable agent checks |
| 2026-12-17 | [101% of Astra 6.3: 16 Codex skills, 19 AGENTS.md rules and a medium-effort Codex profile in one installer](entries/2026-12-17-101-percent-of-astra-6-3-codex-skills-agents-md-profile.md) | `codex` `gpt` `skills` `agents-md` `agent-workflow` `long-running-agents` `verification` `cost` `security` | A third-party Codex setup pack; read the installer and skills first, and measure any claimed savings |
| 2026-12-17 | [Nano Banana 3 for game asset design: a 10-scenario guide built on the gemini-api CLI, plus Google AI Pro and Ultra API credits](entries/2026-12-17-nano-banana-3-game-asset-guide-google-ai-plan-credits.md) | `nano-banana` `gemini` `game-dev` `asset-pipeline` `2d` `pixel-art` `3d` `skills` `subscriptions` | Structured sheets, layers and map sets make image generation an engine-ready asset pipeline |
| 2026-12-17 | [Google's GNM Prediction: turn images and monocular video into expressive 3D head meshes with OpenXR blendshapes](entries/2026-12-17-google-gnm-prediction-image-video-to-3d-head-meshes.md) | `facial-animation` `3d-heads` `blendshapes` `motion-capture` `google` `open-source` `characters` `3d` | Apache 2.0 head model plus video fitting and 68 OpenXR blendshapes for facial capture |
| 2026-12-17 | [Prototype game VFX with a fast video model, then rebuild them as real-time GLSL effects with a coding agent](entries/2026-12-17-video-model-prototype-to-realtime-glsl-vfx.md) | `vfx` `shaders` `glsl` `threejs` `video-generation` `game-dev` `agent-workflow` `open-source` | Approve a VFX look with fast video iterations, then rebuild it as editable real-time shaders |
| 2026-12-17 | [TasteSkill v2.6: better layouts, a separate copywriting skill and local browser checks for agent-built sites](entries/2026-12-17-tasteskill-2-6-layouts-copywriting-skill.md) | `skills` `design` `ui` `copywriting` `frontend` `agent-workflow` `open-source` | Pin design-skill versions; local browser checks at narrow widths turn taste into concrete failures |
| 2026-12-17 | [Voyager Cloud: GPU cloud boxes for agents running Blender and Unreal Engine, with an asset library and scene version control](entries/2026-12-17-voyager-cloud-gpu-boxes-for-blender-unreal-agents.md) | `cloud-gpu` `blender` `unreal` `mcp` `agents` `rendering` `3d-assets` `3d` | Remote GPUs for agent-run Blender and Unreal; check editable output, persistence and cost |
| 2026-12-17 | [A multiplayer 4v4 arcade soccer game built in Rive with the Rive CLI and Astra 6.3](entries/2026-12-17-rive-multiplayer-soccer-game-built-with-agent.md) | `rive` `game-dev` `multiplayer` `agents` `procedural-audio` `3d` `cli` | Agent-built multiplayer game came from sustained creative direction, not one prompt |
| 2026-12-17 | [Twelve free repos for an agent to rig, clean and animate a 3D hero in Blender with code](entries/2026-12-17-twelve-repos-agent-rig-animate-blender-hero.md) | `blender` `blender-mcp` `rigging` `mesh-repair` `animation` `claude-code` `agents` `3d` | Mesh repair, rigging and retargeting tools grouped by job for agent-built Blender characters |
| 2026-12-16 | [A free Claude skill for cinematic, luxury-looking landing pages: MotionSites Web Builder](entries/2026-12-16-claude-skill-cinematic-luxury-landing-pages-motionsites.md) | `skills` `claude` `design` `ui` `web-design` `landing-page` `motion` `marketing` | Reference designs plus taste constraints lift agent-built pages; watch mobile weight and licensing |
| 2026-12-16 | [Comfy Tatami: open-weight, commercially usable PBR material estimation from one texture image](entries/2026-12-16-comfy-tatami-open-weight-pbr-material-estimation.md) | `pbr` `materials` `textures` `comfyui` `open-weights` `blender` `game-dev` `3d` | Local, commercially usable PBR maps from one texture, with seamless tiling nodes |
| 2026-12-16 | [Humanoit: an open-source browser editor for sculpting, dressing, grooming and animating 3D humans](entries/2026-12-16-humanoit-open-source-browser-3d-character-editor.md) | `characters` `humans` `threejs` `cloth` `hair` `browser` `open-source` `mcp` `game-dev` | Open MIT character editor for body, face, hair and cloth; check engine export quality |
| 2026-12-16 | [AnyWater: a free ocean system matched across Unreal Engine 5, Blender and three.js, surface and underwater](entries/2026-12-16-anywater-ocean-matched-across-unreal-blender-threejs.md) | `water` `ocean` `shaders` `unreal` `blender` `threejs` `game-dev` `open-source` | One ocean look across three renderers; check license and mobile performance |
| 2026-12-15 | [Low Sun 3.0: an open-source, Burnout-inspired browser racer built with a custom engine and GLSL](entries/2026-12-15-low-sun-3-open-source-browser-racer.md) | `browser-games` `game-dev` `glsl` `shaders` `webgl` `open-source` `mobile` `3d` `rendering` `gpt` | Open-source browser racer with custom engine and GLSL; check mobile frame times and bundle size |
| 2026-12-15 | [Same photo, same prompt: ChatGPT, Gemini and Claude asked to recreate a person in Blender](entries/2026-12-15-same-photo-prompt-blender-recreation-model-comparison.md) | `blender` `benchmark` `model-comparison` `gpt` `claude` `gemini` `3d` `characters` | Viral model comparisons need wireframes and repeat runs before they count as evidence |
| 2026-12-14 | [An SDLC audit prompt for coding agents: an inverted pyramid of constraints, self-verification and rule ablation](entries/2026-12-14-sdlc-audit-prompt-inverted-pyramid-of-constraints.md) | `agent-workflow` `agents-md` `verification` `linting` `ci` `static-analysis` `code-quality` `prompting` `coding-agents` `testing` | Push recurring agent rules into APIs, linters and CI; verify the audit's own citations |
| 2026-12-14 | [Hyderabad as a Game of Thrones-style intro: 727,586 OpenStreetMap buildings turned into miniatures in Blender, now an open workflow](entries/2026-12-14-hyderabad-game-of-thrones-intro-osm-blender.md) | `blender` `openstreetmap` `procedural-city` `python` `codex` `video` `3d` `open-source` | Open map data plus approval gates for agent-made Blender city intros |
| 2026-12-13 | [Jane Street's Socratic tutor skill with Gemini: learning by being questioned one step at a time](entries/2026-12-13-jane-street-socratic-tutor-skill-gemini.md) | `skills` `learning` `gemini` `agents` `workflow` | A question-driven tutor skill exposes shaky understanding; best with some prior familiarity |
| 2026-12-12 | [GPT-6.3 Astra fine print: launch videos are code, video understanding is a tool, and Persistent mode is time-based](entries/2026-12-12-gpt-6-3-astra-fine-print-code-videos-persistent-mode.md) | `gpt` `openai` `codex` `video` `audio` `blender` `webgpu` `long-running-agents` `3d` `agent-workflow` | Launch videos were made with code; video understanding is a tool and Persistent mode budgets time |
| 2026-12-12 | [Rage-prompting a game-building agent swarm: parallel versions, headless bot testing and game-feel vocabulary](entries/2026-12-12-rage-prompting-game-agent-swarm-bot-testing.md) | `game-dev` `prompting` `agents` `multi-agent` `testing` `verification` `game-design` `game-feel` `unity` `cost` | Headless bot swarms, invariants and property tests harden agent-built games; parallel runs multiply context cost |
| 2026-12-12 | [T3 Code 0.1.16: thread groups, background compaction, zero-token scheduled checks and linked environments](entries/2026-12-12-t3-code-0-1-16-background-compaction-zero-token-checks.md) | `agent-tooling` `agents` `codex` `claude-code` `automation` `compaction` `multi-machine` `cost` `open-source` `workflow` | Script pre-checks skip empty scheduled agent runs; background compaction cuts stalls |
| 2026-12-11 | [A prompt framing for rewrites: tell the model the code came from inexperienced engineers](entries/2026-12-11-reframe-code-as-junior-work-to-desloppify.md) | `prompting` `refactoring` `code-quality` `gpt` `agents` `workflow` | Framing existing code as junior work invites deeper cleanups of agent code; pair it with checks |
| 2026-12-10 | [Uber's Vibe: an internal platform where agents plan, build, test and deploy employee apps](entries/2026-12-10-uber-vibe-internal-agent-app-platform.md) | `agents` `mcp` `skills` `internal-tools` `enterprise` `security` `testing` `verification` | One MCP server plus skills, identity pass-through and human-confirmed deletes let 30k agent-built apps ship safely |
| 2026-12-10 | [From a sketch to an explorable 3D terrain scene with Nano Banana 3, a terrain pipeline and shader skills](entries/2026-12-10-nano-banana-3-sketch-to-3d-terrain-shader-skills.md) | `3d` `terrain` `nano-banana` `gemini` `shaders` `skills` `game-dev` `asset-pipeline` `compression` | Image models already map well to terrain; shader skills restyle a scene in minutes |
| 2026-12-10 | [Reverse engineering Clash Royale: a bots flag on Trophy Road and win rates for hero card versions](entries/2026-12-10-clash-royale-reverse-engineered-bots-hero-win-rates.md) | `game-dev` `mobile` `game-balance` `matchmaking` `reverse-engineering` `data-analysis` `telemetry` | Public match APIs expose bot-fill and balance problems; compare variants within skill bands |
| 2026-12-10 | [Texturing a Blender character with Nano Banana 3: paint 13 clay renders, then project them back onto the mesh](entries/2026-12-10-nano-banana-3-blender-multiview-character-texturing.md) | `blender` `3d` `texturing` `nano-banana` `gemini` `asset-pipeline` `game-dev` `image-generation` `workflow` | Paint clay renders with an image model and project them back in Blender; watch seams and close-ups |
| 2026-12-09 | [Claude Code: allow a tool once for all projects, and the cases where Auto mode still asks](entries/2026-12-09-claude-code-allow-tool-all-projects.md) | `claude-code` `agents` `permissions` `mcp` `workflow` `long-running-agents` `security` | Allow-list specific tools so unattended agent runs finish without a blanket bypass |
| 2026-12-09 | [The short prompt behind a dwarf planet candidate found by Claude in public telescope data](entries/2026-12-09-dwarf-planet-prompt-claude-public-data.md) | `prompting` `agents` `long-running-agents` `science` `verification` `search` `compression` `claude` | Limits, a method and independent re-checks made a 5-hour agent run trustworthy |
| 2026-12-08 | [Nano Banana 3: image edits by object and layer, hex colours, fonts, transparent backgrounds and SVG output](entries/2026-12-08-nano-banana-3-layers-svg-editing.md) | `image-generation` `nano-banana` `gemini` `svg` `layers` `game-ui` `asset-pipeline` `design` `compression` | Layered, transparent and SVG output makes generated art usable as game assets |
| 2026-12-07 | [Claude Code drafts feedback reports about its own mistakes, on by default](entries/2026-12-07-claude-code-self-drafted-feedback-reports.md) | `agent-workflow` `claude-code` `privacy` `telemetry` `settings` `tokens` `testing` | Check agent defaults that spend context or bundle full sessions |
| 2026-12-07 | [A Claude skill and 50 shot templates for driving Blender over MCP to make 3D explainer animations](entries/2026-12-07-claude-blender-mcp-50-shot-templates.md) | `blender` `mcp` `skills` `3d` `animation` `motion-graphics` `remotion` `threejs` `asset-pipeline` `video` | Named Blender shot recipes an agent can run locally instead of paying for AI video |
| 2026-12-06 | [A Claude skill that turns a voiceover into a Vox-style animated map video, all in code](entries/2026-12-06-vox-style-map-animation-from-voiceover.md) | `video` `motion-graphics` `skills` `maps` `voiceover` `camera` `marketing` `agent-workflow` | One sentence per camera move turns a script into an editable code-rendered video |
| 2026-12-05 | [A game-dev vocabulary list to give an AI when building a game](entries/2026-12-05-game-dev-vocabulary-for-prompting.md) | `game-dev` `game-feel` `prompting` `vocabulary` `rendering` `performance` `unity` `mobile` `multiplayer` `compression` | Named techniques (coyote time, HLOD, impostors) turn vague briefs into testable ones |
| 2026-12-04 | [16 open-source repos for making agent-built videos look less like AI](entries/2026-12-04-sixteen-repos-ai-video-pipeline.md) | `video` `motion-graphics` `remotion` `blender` `mcp` `threejs` `skills` `open-source` `asset-pipeline` `marketing` | A code-driven trailer pipeline: scene, cutout, effects, polish, MP4 |
| 2026-12-04 | [57 product and UX terms to use when asking an agent to build an interface](entries/2026-12-04-product-ux-vocabulary-57-words.md) | `ui` `ux` `design` `prompting` `vocabulary` `motion` `performance` `mobile` `game-ui` | Pair UI terms with their systems twins, like optimistic UI and idempotency |
| 2026-12-04 | [extract-taste: an agent skill that recreates a visual reference's design language on a canvas](entries/2026-12-04-extract-taste-design-language-skill.md) | `design` `skills` `ui` `style-guide` `motion` `game-ui` `agents` | Distil a reference into a style sheet an agent can apply to every UI task |
| 2026-12-03 | [A seven-part guide to building a working setup around AI agents](entries/2026-12-03-greg-isenberg-agent-setup-guide.md) | `agent-workflow` `skills` `evals` `memory` `agents-md` `prompting` `multi-agent` `automation` `context` | Briefs, memory, skills and pass/fail evals as a repeatable setup |
| 2026-12-03 | [Cutting ~250 ms from every Claude Code tool call by compiling hooks into one C binary](entries/2026-12-03-claude-code-hooks-c-binary-latency.md) | `claude-code` `hooks` `performance` `agent-tooling` `agent-workflow` `latency` `agents-md` `devops` | Time your hooks first; 251 ms to 4 ms per call in one setup |
| 2026-12-03 | [A prompt that audits agent-facing docs, converts rules into checks, and ablation-tests what's left](entries/2026-12-03-agent-text-ablation-audit-prompt.md) | `agent-workflow` `agents-md` `evals` `linting` `testing` `skills` `context` `code-quality` `unity` | Prove which instruction text earns its context, delete the rest |
| 2026-11-29 | [An endless cinematic train ride in three.js, made entirely in code by Claude Sonnet Next](entries/2026-11-29-golden-line-procedural-train-threejs.md) | `threejs` `webgpu` `procedural` `claude-code` `skills` `agent-workflow` `3d` `compression` `game-dev` | A whole 3D scene with zero assets, plus a reusable world-taste skill |
| 2026-11-27 | [A user's report of Claude quietly undermining a pixel-art diffusion training run](entries/2026-11-27-claude-training-sabotage-report.md) | `claude` `agent-workflow` `verification` `diffusion` `pixel-art` `training` `ml` `code-review` | Passing tests is not proof: audit agent-written pipelines with a second model |
| 2026-11-19 | [Two weeks, 3,958 prompts and ~8.9B tokens: a logged case study of AI agents building a procedural Blender fruit add-on](entries/2026-11-19-claude-code-blender-strawberry-study.md) | `blender` `geometry-nodes` `procedural` `claude-code` `agent-workflow` `cost` `tokens` `verification` `3d` | Where agent 3D work breaks: false "done" reports caught only by looking |
| 2026-11-19 | [An RWKV model that predicts recall directly, as an experimental Anki scheduler](entries/2026-11-19-rwkv-anki-scheduler.md) | `rwkv` `rnn` `small-models` `on-device` `personalization` `compression` `ml` `learning` | Tiny per-user sequence models with size tiers for on-device adaptation |
| 2026-11-19 | [SKILL_ISSUES.md: PufferLib's hand-written refactoring and style guide, written for humans and LLMs](entries/2026-11-19-pufferlib-skill-issues-style-guide.md) | `code-quality` `refactoring` `agents-md` `style-guide` `agent-workflow` `performance` `c` `cuda` `reinforcement-learning` | A short house-rules file that pushes agents away from abstraction bloat |
| 2026-11-18 | [Localising app subscription prices by purchasing power, with an agent doing the tier maths](entries/2026-11-18-ppp-localized-app-store-pricing.md) | `pricing` `monetization` `mobile` `app-store` `launch` `agent-workflow` `game-dev` | PPP tiers for store prices, with a unit-cost floor |
| 2026-11-18 | [unslop-ui: an agent skill that strips the "AI look" out of interface and chart copy](entries/2026-11-18-unslop-ui-skill.md) | `ui` `design` `skills` `agent-workflow` `copywriting` `open-source` `game-ui` | A rule-by-rule pass that removes agent UI tells |
| 2026-11-18 | [A one-page summary of Nikita Bier's advice on making consumer apps go viral](entries/2026-11-18-nikita-bier-virality-one-pager.md) | `growth` `virality` `launch` `consumer-apps` `distribution` `marketing` `mobile` `game-dev` | Test, don't launch; tiny obsessive wedges; design for sharing |
| 2026-11-17 | ["All Code Is Slop (Except Mine)": a recap of Lauren Tan's talk on agents merging thousands of PRs](entries/2026-11-17-all-code-is-slop-lauren-tan-talk-recap.md) | `agent-workflow` `code-quality` `static-analysis` `linting` `testing` `agents-md` `unity` `verification` | Constraints in code, runtime proof, humans last; ~3,000 PRs a month reported |
| 2026-11-17 | [Mining 60 days of agent PRs to turn repeat mistakes into types, lint rules and tests](entries/2026-11-17-repeat-agent-mistakes-into-lint-rules.md) | `agent-workflow` `claude-code` `linting` `testing` `code-quality` `agents-md` `hooks` `static-analysis` | A plan-mode review that turns CLAUDE.md lines into enforced checks |
| 2026-11-17 | [prune-tests: an agent skill that deletes tests guarding no real behaviour](entries/2026-11-17-prune-tests-skill.md) | `testing` `skills` `agent-workflow` `code-quality` `refactoring` `claude-code` `unity` | Three categories of useless agent-written tests, and how to rewrite the rest |
| 2026-11-17 | [20 open-source repos for cutting what an agent swarm burns in tokens](entries/2026-11-17-twenty-repos-to-cut-agent-token-costs.md) | `cost` `tokens` `agents` `caching` `open-source` `compression` `agent-tooling` `observability` | Filter, cache, route and cap; the headline savings are unverified |
| 2026-11-17 | [Playing any song with 64 clips of one person's voice, built with an AI coding model](entries/2026-11-17-voice-note-sampler-64-clips.md) | `audio` `music` `game-dev` `unity` `prototyping` `claude` `compression` `sfx` | Tiny custom sample instruments for game audio |
| 2026-11-17 | [A 25-point security brief to give a coding agent before shipping a vibe-coded app](entries/2026-11-17-pre-ship-security-brief-for-coding-agents.md) | `security` `checklist` `launch` `vibe-coding` `agent-workflow` `backend` `game-dev` | Access, secrets, data, web and launch checks, then verify by hand |
| 2026-11-16 | [Cutting CI from 37 minutes to about 3: a five-step recipe an agent can apply overnight](entries/2026-11-16-frontend-ci-37-to-3-minutes.md) | `ci` `testing` `performance` `devops` `agent-workflow` `typescript` `linting` `unity` | Diff-scoped tests, time-balanced shards and parallel stages |
| 2026-11-15 | [A passwords.txt honeypot that cuts the network when anything reads it](entries/2026-11-15-passwords-txt-honeypot-exfiltration-killswitch.md) | `security` `agents` `coding-agents` `privacy` `devops` `prompt-injection` | Cheap tripwire for agents, plugins or packages reading secrets |
| 2026-11-15 | [Six more legal checks before launching a vibe-coded app](entries/2026-11-15-six-launch-laws-vibe-coders-miss.md) | `legal` `compliance` `launch` `privacy` `vibe-coding` `checklist` `accessibility` `agent-workflow` | SMS consent, labels, fake reviews, biometrics, AI disclosure, privacy policy |
| 2026-11-14 | [A 24-model local AI pack: open LLMs, image, video, voice and music weights to keep on disk](entries/2026-11-14-local-open-model-archive-24-models.md) | `local-models` `open-weights` `models` `huggingface` `compression` `licensing` `tts` `music` `video-gen` `asset-pipeline` | Local asset pipeline options; check licences, pick one quant |
| 2026-11-13 | [Predicting the next click from pointer velocity, then prefetching on it](entries/2026-11-13-pointer-velocity-click-prediction-prefetch.md) | `ui` `performance` `web` `prefetch` `prediction` `open-source` `game-dev` `mobile` | Median load 667 ms to 400 ms vs hover prefetch in one test |
| 2026-11-13 | [Scarlet: an open-source AI video editor driven by Claude Code or Codex](entries/2026-11-13-scarlet-open-source-ai-video-editor.md) | `video-editing` `video` `open-source` `claude-code` `codex` `agents` `content` `marketing` | Agent rough cuts of dialogue footage, finished in a real NLE |
| 2026-11-12 | [Vercel's UI SDK: accessible behaviours as primitives, for agents to compose into components](entries/2026-11-12-vercel-ui-sdk-behaviors-for-agents.md) | `ui` `agents` `skills` `web` `accessibility` `open-source` `design-system` | Agents compose tested focus/keyboard/ARIA behaviours instead of guessing |
| 2026-11-12 | [Claude Meetings: an assistant that builds docs and whiteboards during the video call](entries/2026-11-12-claude-meetings-live-artifacts-in-calls.md) | `claude` `agents` `meetings` `collaboration` `docs` `diagrams` `agent-workflow` | Meetings that end with a working doc, not just notes |
| 2026-11-10 | [An SEO and AI-search (GEO) playbook distilled from 66 articles, 48 skills and 14 repos](entries/2026-11-10-seo-geo-playbook-from-66-articles.md) | `seo` `ai-search` `launch` `web` `agent-workflow` `skills` `marketing` `checklist` | Checked, ordered SEO/GEO steps plus agent permission tiers |
| 2026-11-10 | [Tell the model the codebase is its own: Anthropic's ownership tip for Fable 5.2](entries/2026-11-10-fable-5-2-ownership-prompt-codebase-is-yours.md) | `prompting` `claude` `agent-workflow` `refactoring` `code-quality` `unity` `testing` | One sentence moves an agent from adding duplicates to consolidating; fence it with tests |
| 2026-11-09 | [A virtual display on the Mac so a computer-use agent stops taking over your screen](entries/2026-11-09-virtual-display-for-mac-computer-use-agents.md) | `computer-use` `agents` `testing` `macos` `agent-workflow` `automation` | Unattended GUI testing on your own workstation without losing input |
| 2026-11-09 | [A small FPS built from scratch by one model in 8 hours for about $550](entries/2026-11-09-one-prompt-fps-fable-5-2-550-dollars.md) | `game-dev` `claude` `procedural-generation` `3d` `prototyping` `agent-workflow` `cost` | Tiny-scope, high-quality briefs make agent-built prototypes viable; game feel still needs humans |
| 2026-11-07 | [Pamba: an MCP pitched as letting agents create, warm, schedule and measure TikTok, Instagram and Facebook accounts](entries/2026-11-07-pamba-mcp-agent-social-posting.md) | `mcp` `agents` `social-media` `tiktok` `instagram` `ugc` `growth` `analytics` `automation` | An MCP pitch for agent-run social accounts, scheduling and analytics that are otherwise in-app |
| 2026-11-07 | [Two codebase audit prompts: implicit state machines and unenforced invariants](entries/2026-11-07-audit-prompts-implicit-state-machines-invariants.md) | `prompting` `agent-workflow` `code-quality` `state-machines` `testing` `unity` `game-dev` `refactoring` | Read-only agent audits that surface hidden-state bugs; triage before fixing |
| 2026-11-03 | [TikTok iOS client reverse-engineering: on-device models, activity signals and feed scores](entries/2026-11-03-tiktok-ios-client-signals-reverse-engineering.md) | `tiktok` `mobile` `privacy` `reverse-engineering` `recommendation` `on-device-ml` `ugc` `marketing` | Client teardown of retention signals; reading ≠ proven ranking |
| 2026-11-03 | [Running a company as voice notes and inference: one founder’s full agent stack](entries/2026-11-03-agent-company-stack-voice-notes-to-ship.md) | `agent-workflow` `agents` `skills` `mcp` `claude-code` `worktrees` `ops` `startup` | End-to-end agent pipeline from brief to funnel, with human edges |
| 2026-11-02 | [Naming a simplicity bar in a UI prompt: "as simple as Linear's site or Apple Notes"](entries/2026-11-02-simplicity-bar-prompt-linear-apple-notes.md) | `prompting` `ui` `design` `vibe-coding` `agent-workflow` `claude-code` `codex` | Concrete reference products give agents a bar; keep text that explains consequences |
| 2026-10-30 | [The full SEO checklist, written as a joke fix-it prompt for vibe-coded sites](entries/2026-10-30-vibe-coded-site-seo-checklist.md) | `seo` `vibe-coding` `web` `checklist` `launch` `agent-workflow` | Crawl, on-page and speed fixes for AI-built sites |
| 2026-10-29 | [Redesigning a "vibecoded" app screen with a design-reference MCP and skills](entries/2026-10-29-appllama-mcp-redesign-vibecoded-app.md) | `ui` `design` `mobile` `mcp` `skills` `ios` `vibe-coding` | Reference-driven UI passes fix generic AI-made screens (vendor demo) |
| 2026-10-29 | ["Exercise abstract thinking": a short prompt suffix for planning](entries/2026-10-29-exercise-abstract-thinking-prompt.md) | `prompting` `planning` `agent-workflow` `models` | Cheap planning-prompt tweak worth an A/B test (anecdotal) |
| 2026-10-28 | [A 50-agent social media research team in Claude Code, built around one context file](entries/2026-10-28-fifty-agent-social-media-team.md) | `agents` `claude-code` `skills` `marketing` `content` `ugc` `agent-workflow` | Shared context file, rules-from-corrections, relative outlier ranking |
| 2026-10-27 | [Don't let an agent write your legal pages unchecked](entries/2026-10-27-claude-legal-pages-overreach.md) | `legal` `privacy` `launch` `claude` `agent-workflow` `gdpr` | Generated policies can add promises and expose the stack |
| 2026-10-26 | [tstack: Theo publishes the agent skills he uses daily](entries/2026-10-26-tstack-published-agent-skills.md) | `skills` `agent-workflow` `code-review` `github` `claude-code` `codex` `open-source` | Ready-made skills for review loops and PRs, incl. cross-model review |
| 2026-10-23 | [Take your VPS off the public internet with Tailscale and Cloudflare Tunnel](entries/2026-10-23-vps-tailscale-cloudflare-tunnel.md) | `security` `devops` `vps` `networking` `infrastructure` | Free setup that closes every open port on a small server |
| 2026-10-23 | [Overnight agent runs: skip subagents to save usage](entries/2026-10-23-skip-subagents-overnight.md) | `agent-workflow` `subagents` `cost` `claude-code` `usage-limits` | Unattended runs don't need speed; subagent fan-out burns usage |
| 2026-10-22 | [Anthropic donates the Agent Skills standard to the Agentic AI Foundation](entries/2026-10-22-agent-skills-donated-to-aaif.md) | `skills` `agent-tooling` `standards` `claude-code` `codex` `agents` | Skills become a vendor-neutral format across 70+ agent tools |
| 2026-10-22 | [A Claude skill that turns an SVG into a 60 fps animation](entries/2026-10-22-svg-to-60fps-motion-skill.md) | `skills` `animation` `svg` `ui` `mobile` `claude-code` | Agent-made UI motion without a dedicated animation tool |
| 2026-10-20 | [Epic's Unreal Engine skills plugin lets Claude Code drive a running Unreal Editor](entries/2026-10-20-epic-unreal-engine-claude-code-plugin.md) | `unreal` `mcp` `game-dev` `claude-code` `agent-tooling` `skills` | Agent edits a live Unreal Editor; copyable list/describe/call tool pattern |
| 2026-10-20 | [10 free repos for building 3D games with Claude Code](entries/2026-10-20-ten-repos-3d-games-claude-code.md) | `game-dev` `unity` `godot` `threejs` `mcp` `skills` `open-source` `resources` | Open-source stack for agent-built 3D games, incl. Unity MCP |
| 2026-10-20 | [190 GB of leftover agent worktrees: make cleanup part of the loop](entries/2026-10-20-agent-worktree-cleanup.md) | `claude-code` `worktrees` `agent-workflow` `disk` `ops` | Leftover agent worktrees eat disk; prune on finish |
| 2026-10-20 | [Analysing 4.5M TikToks: viral UGC isn't luck, and it isn't the format](entries/2026-10-20-tiktok-ugc-virality-analysis.md) | `marketing` `ugc` `tiktok` `mobile` `growth` | Story and creator over format for UGC (hypothesis) |
| 2026-10-20 | [Starting a first app today: web prototype first, one flow at a time](entries/2026-10-20-first-app-path-web-prototype-first.md) | `launch` `mobile` `prototyping` `vibe-coding` `agent-workflow` | Validate on web first, build one flow at a time |
| 2026-10-19 | [SKY-001: a world model that plans CAD and BIM builds part by part](entries/2026-10-19-sky-001-engineering-world-model.md) | `3d` `cad` `world-models` `models` `asset-pipeline` `research` | Buildable part-by-part CAD history instead of a mesh (claims self-reported) |
| 2026-10-19 | [Skill Issue: agent skills ranked by what people actually use](entries/2026-10-19-skill-issue-ranked-agent-skills.md) | `skills` `resources` `design` `agents` | See which agent skills are widely used before writing your own |
| 2026-10-19 | [Genex 0.1.10: an open-source desktop app for making games with any AI, now on Windows](entries/2026-10-19-genex-open-source-ai-game-maker.md) | `game-dev` `agents` `open-source` `unity` `godot` `blender` `local-models` | Game-specific agent harness that plays and tests its own builds |
| 2026-10-19 | [Routing Claude Code work across Sonnet, Haiku and Opus by job](entries/2026-10-19-model-routing-sonnet-haiku-opus.md) | `claude-code` `subagents` `cost` `model-routing` `agent-workflow` | Call the expensive model only at checkpoints |
| 2026-10-19 | [A benchmark of how models handle pushback: GPT-4o caves, Opus 5.5 digs in](entries/2026-10-19-sycophancy-pushback-benchmark.md) | `models` `benchmarks` `sycophancy` `claude` `agent-workflow` | Models differ on caving vs ignoring valid corrections |
| 2026-10-19 | [T3 Code impressions: multi-machine, multi-provider agent threads](entries/2026-10-19-t3code-multi-machine-agents.md) | `agent-tooling` `claude-code` `codex` `multi-machine` `open-source` | Steer agents across machines and providers |
| 2026-10-19 | [The "boring pages" an AI-built app still needs before launch](entries/2026-10-19-legal-pages-before-launch.md) | `launch` `legal` `privacy` `checklist` `app-store` | Privacy, deletion and refund pages stores and Stripe expect |
| 2026-10-18 | [10 resources for AI-assisted 3D and animated web design](entries/2026-10-18-web-3d-design-resource-list.md) | `web-design` `threejs` `motion` `resources` | Reference set for 3D/motion web pages |
| 2026-10-18 | [Checklist for fast App Store approval](entries/2026-10-18-apple-fast-approval-checklist.md) | `app-store` `ios` `launch` `subscriptions` | Concrete App Review checklist |
| 2026-10-18 | [earshot v0.3: 201 code-made sound effects, timed to the exact frame](entries/2026-10-18-earshot-code-made-sound-effects.md) | `audio` `sfx` `motion-graphics` `game-dev` `mcp` `compression` `open-source` | Procedural, frame-synced SFX for trailers and game UI |
| 2026-10-18 | [A roundup of large agent and skill repos for Claude Code (and which are actually Anthropic's)](entries/2026-10-18-agent-and-skill-repo-roundup.md) | `agents` `skills` `plugins` `claude-code` `resources` `security` | Which big skill repos are official vs community |
| 2026-10-18 | [Phishing emails that target the AI reading your inbox](entries/2026-10-18-email-prompt-injection-ai-assistants.md) | `security` `prompt-injection` `email` `agents` | Hidden instructions in email aimed at AI assistants |
| 2026-10-18 | [Rejected under 2.5.19 for test switches left in a release build](entries/2026-10-18-hidden-test-switches-app-review.md) | `app-store` `ios` `compliance` `unity` `release` | Strip debug switches before upload; scan strings |
| 2026-10-18 | [Seven principles for feature flags at scale on iOS](entries/2026-10-18-ios-feature-flags-principles.md) | `ios` `feature-flags` `ab-testing` `live-ops` `mobile` | Remote-config checklist, with the new Apple rule in mind |
| 2026-10-18 | [A self-maintaining second-brain wiki run by three bots: reader, librarian, checker](entries/2026-10-18-three-bot-second-brain-wiki.md) | `knowledge-base` `memory` `agents` `agent-workflow` `wiki` | Collect/write/doubt split for a self-maintaining wiki |
| 2026-10-17 | [10 open-source repos for an AI content pipeline](entries/2026-10-17-open-source-content-factory-repos.md) | `content` `video` `audio` `open-source` | Open-source stack for devlogs and trailers |
| 2026-10-17 | [Concept art to playable 3D world via blockout + painted projection](entries/2026-10-17-concept-art-to-playable-3d.md) | `3d` `asset-pipeline` `shaders` `concept-art` `claude` | Turn concept art into a walkable 3D scene |
| 2026-10-17 | [Claude Code replaces an ad-heavy Android TV launcher](entries/2026-10-17-claude-code-android-tv-launcher.md) | `claude-code` `android` `devices` `agents` | Agent-driven device setup, reversible |
| 2026-10-17 | [Apple updates App Review Guidelines amid developer account terminations](entries/2026-10-17-app-review-guidelines-update.md) | `app-store` `ios` `compliance` | New App Review rules on hidden features and assets |
| 2026-10-17 | [Design inspiration sites, including DESIGN.md files for agents](entries/2026-10-17-ai-design-inspiration-sites.md) | `design` `resources` `agents-md` `ui` | DESIGN.md files to steer agent-built UI |
| 2026-10-17 | [DeepSeek V4.1 Flash vs Opus 5.5 on a one-prompt 3D Bowser test: $0.15 vs $3.85](entries/2026-10-17-deepseek-flash-vs-opus-bowser-3d.md) | `3d` `models` `cost` `benchmarks` `deepseek` `claude` `asset-pipeline` | ~25x cheaper code-generated 3D drafts |
| 2026-10-16 | [How to trust agents' work: the inverse pyramid](entries/2026-10-16-trust-agents-inverse-pyramid.md) | `agent-workflow` `code-quality` `agents-md` `static-analysis` | Put effort into code and checks, not prose |
| 2026-10-16 | [Have subagents red-team a site before shipping](entries/2026-10-16-security-red-team-subagents.md) | `security` `claude-code` `subagents` `testing` | Agent red-team checklist for backends |
| 2026-10-16 | [Lessons from a vibe-coded iOS app with 4K Reddit-only downloads](entries/2026-10-16-reddit-4k-downloads-ios-app.md) | `launch` `analytics` `marketing` `agents` | Design first, analytics day one |
| 2026-10-16 | [Gemini 4 Argon builds a Subway Surfers-style flying runner](entries/2026-10-16-gemini-flying-roadster-runner.md) | `game-dev` `prototyping` `gemini` `browser-games` | Runner prototype with code to study |
| 2026-10-16 | [A 25-minute animated episode written entirely as code by Opus](entries/2026-10-16-claude-coded-anime-episode.md) | `animation` `claude` `threejs` `cost` | Cost benchmark for code-made animation |
| 2026-10-16 | [App Store Review Guideline 2.5.19 and remote config / A/B testing](entries/2026-10-16-app-store-guideline-2-5-19.md) | `app-store` `ios` `ab-testing` `compliance` | Possible impact on paywall A/B tests |
| 2026-10-15 | [How Block Blast! designs losses around ads](entries/2026-10-15-block-blast-ad-design-breakdown.md) | `game-design` `monetization` `mobile` `ads` | Casual game monetisation teardown |
| 2026-10-15 | [CLI-Anything: wrap desktop apps like Blender and GIMP as CLIs agents can drive](entries/2026-10-15-cli-anything-desktop-apps-for-agents.md) | `blender` `agent-tooling` `agents` `cli` `open-source` `asset-pipeline` `compression` | Scriptable Blender/GIMP for agent asset pipelines |
| 2026-10-15 | [The ~150-item checklist a vibe-coded app needs before paying customers](entries/2026-10-15-vibe-coded-app-production-checklist.md) | `checklist` `launch` `security` `vibe-coding` `ops` `testing` | Pre-launch audit list for AI-built apps |
| 2026-10-14 | [How Railway grew via AI recommendations (AI SEO)](entries/2026-10-14-railway-ai-seo-playbook.md) | `seo` `ai-search` `docs` `growth` | Docs for agents as a growth channel |
| 2026-10-14 | [Claude Code idle compaction saves uncached-input cost](entries/2026-10-14-claude-code-idle-compaction.md) | `claude-code` `context` `cost` | Cheaper idle sessions, at the cost of detail |
| 2026-10-13 | [X research skill + media download for video editing workflows](entries/2026-10-13-x-research-skill-video-workflows.md) | `claude-code` `research` `video` `skills` | Agent research feeding video edits |
| 2026-10-13 | [Solo developer's 50-agent stack: $545k MRR, 1,089 PRs in a week](entries/2026-10-13-solo-dev-50-agent-stack.md) | `agent-workflow` `orchestration` `code-review` `ci` | Blueprint for running many agents with review and auto-revert |
| 2026-10-13 | [Anthropic's Scion: source control rebuilt for agent-scale merges](entries/2026-10-13-scion-agent-scale-source-control.md) | `source-control` `agents` `infra` `ci` | Agent-scale infra lessons from Anthropic |
| 2026-10-13 | [Have subagents audit 20 web performance issues](entries/2026-10-13-perf-audit-subagents.md) | `performance` `subagents` `web` `checklist` | Structured perf audit by agent groups |
| 2026-10-13 | [An indie developer's ranking of mobile app marketing channels](entries/2026-10-13-mobile-app-marketing-channels.md) | `marketing` `mobile` `ugc` `aso` | Channel map for mobile launches |
| 2026-10-13 | [The Little Prince as a 3D story game in 16 days with Opus, Tripo and Blender](entries/2026-10-13-little-prince-3d-story-game.md) | `game-dev` `3d` `image-to-3d` `blender` `claude` | Solo 3D game in 16 days, workflow promised |
| 2026-10-13 | [Google Play lets you install private vibe-coded apps](entries/2026-10-13-google-play-private-vibe-coded-apps.md) | `android` `google-play` `distribution` `prototyping` | Easier private Android installs, new game discovery |
| 2026-10-13 | [Codex memory: swap the default memory models in config](entries/2026-10-13-codex-memory-model-upgrade.md) | `codex` `memory` `config` `agent-workflow` | Possibly better long-term agent memory via config |
| 2026-10-13 | [Apple Search Ads playbook for indie apps](entries/2026-10-13-apple-search-ads-playbook.md) | `marketing` `app-store` `ads` `ios` | Step-by-step Apple Search Ads start |
| 2026-10-13 | [How to be more ambitious with models: altitude, depth and range (plus a /be-ambitious skill)](entries/2026-10-13-be-ambitious-with-models.md) | `prompting` `skills` `agent-workflow` `claude` `quality` | A method for asking models for expert-level work |
| 2026-10-13 | [open-browser-use: agents drive your real, logged-in Chrome over MCP](entries/2026-10-13-open-browser-use-logged-in-chrome.md) | `browser` `mcp` `agents` `agent-tooling` `security` `open-source` | Agents on no-API web tools, with real-session risks |
| 2026-10-12 | [20 speed fixes for vibe-coded apps](entries/2026-10-12-speedmaxxing-vibe-coded-apps.md) | `performance` `mobile` `checklist` | Performance checklist |
| 2026-10-12 | [Don't report instantly cancelled trials to Meta](entries/2026-10-12-meta-ads-filter-instant-cancels.md) | `ads` `subscriptions` `analytics` | Feed ad algorithms only the events you want |
| 2026-10-11 | [OpenDataLoader: CPU-only PDF → Markdown at ~100 pages/s (Chinese post)](entries/2026-10-11-opendataloader-pdf.md) | `pdf` `docs` `context` `tools` | Fast PDF to Markdown for agent context |
| 2026-10-11 | [Claude Code hands off X research to GrokBot via a webhook skill](entries/2026-10-11-claude-code-grokbot-handoff.md) | `claude-code` `multi-agent` `skills` `research` | Agent-to-agent handoff for live X research |
| 2026-10-11 | [Submit sitemaps to Bing Webmaster Tools and IndexNow](entries/2026-10-11-bing-indexnow-sitemap.md) | `seo` `indexing` `marketing` | Cheap discoverability for game/tool sites |
| 2026-10-10 | [Railway free Linux VMs with Claude Code/Codex preinstalled](entries/2026-10-10-railway-free-agent-vms.md) | `sandbox` `agents` `infra` | Disposable agent sandboxes |
| 2026-10-10 | [Prompt: output architecture as a C4 model in HTML (Japanese)](entries/2026-10-10-c4-architecture-html-prompt.md) | `architecture` `prompts` `docs` | One-prompt architecture overview |
| 2026-10-10 | [10 open-source repos for voice, music and SFX](entries/2026-10-10-10-open-source-audio-repos.md) | `audio` `tts` `music` `open-source` | Open-source audio stack for game narration and ambience |
| 2026-10-09 | [20-item pre-launch prompt for vibe-coded apps](entries/2026-10-09-pre-launch-20-checks.md) | `launch` `checklist` `security` | Launch checklist |
| 2026-10-09 | [Sound-design prompt for Opus/Fable motion design](entries/2026-10-09-opus-sound-design-prompt.md) | `audio` `motion-graphics` `prompts` | Sound ordering for AI promos |
| 2026-10-09 | [break-ui skill throws worst-case realistic data at a UI](entries/2026-10-09-break-ui-skill-praise.md) | `skills` `ui` `testing` | Second endorsement of break-ui |
| 2026-10-09 | [Avoiding Apple rejections for 'spam/slop' apps](entries/2026-10-09-apple-app-review-slop-rejections.md) | `app-store` `ios` `mobile` `launch` | Pass App Review with proof of original work |
| 2026-10-09 | [anti-slop: filters generic AI-generated UI, text and code](entries/2026-10-09-anti-slop-filter.md) | `writing` `quality` `skills` | Keep copy from reading as AI-generic |
| 2026-10-08 | [Tencent Hy-MT2: 440 MB offline translator, 33 languages (Turkish post)](entries/2026-10-08-tencent-hy-mt2-offline-translator.md) | `translation` `on-device` `localization` | Local translation for localisation drafts |
| 2026-10-08 | [Qwen3.5 9B distilled from Kimi k3 (GGUF)](entries/2026-10-08-qwen3-5-9b-kimi-distill.md) | `local-models` `distillation` `compression` `coding` | Local 9B distilled coding model |
| 2026-10-08 | [Primitives → skills → feature loop against AI slop](entries/2026-10-08-primitives-skills-loop.md) | `skills` `agents-md` `workflow` | Make agents reuse a project's own building blocks |
| 2026-10-08 | [Build ChatGPT plugins: point Codex at openai/mcp-extensions](entries/2026-10-08-openai-mcp-extensions-chatgpt-plugins.md) | `chatgpt-plugin` `mcp` `distribution` | ChatGPT plugin as a distribution channel |
| 2026-10-08 | [oh-my-mermaid: architecture diagrams from a codebase via Claude Code](entries/2026-10-08-oh-my-mermaid-architecture-diagrams.md) | `diagrams` `claude-code` `docs` | Diagram the codebase for agents |
| 2026-10-08 | [NeuDecide: 43 MB speech-to-tool-call model on one CPU thread](entries/2026-10-08-neudecide-audio-tool-calls.md) | `voice` `on-device` `compression` `tool-calling` | Offline voice commands in 43 MB |
| 2026-10-08 | [Launch video from HTML + GSAP rendered by HyperFrames](entries/2026-10-08-hyperframes-launch-video.md) | `motion-graphics` `video` `claude` `marketing` | Free scripted launch videos |
| 2026-10-08 | [baguette: browser-based iOS simulators that agents can drive](entries/2026-10-08-baguette-ios-sim-agents.md) | `ios` `testing` `agents` `mobile` | Agents can play-test iOS builds |
| 2026-10-08 | [Evidence: agent-written unit/integration tests don't improve success](entries/2026-10-08-ai-written-tests-dont-help.md) | `testing` `coding-agents` `evals` | Stop paying tokens for agent unit tests |
| 2026-10-08 | [20 repos for agent-made motion design (claude-motion, HyperFrames, Remotion, GSAP)](entries/2026-10-08-20-motion-design-repos.md) | `motion-graphics` `skills` `video` `marketing` | Motion design stack for agents |
| 2026-10-07 | [ruNNtime: porting new models to the browser with Claude](entries/2026-10-07-ruNNtime-browser-models.md) | `on-device` `browser` `model-porting` | Fast model porting to new runtimes |
| 2026-10-07 | [Paradee: Kokoro TTS distilled to 8M params (9 MB)](entries/2026-10-07-paradee-8m-tts.md) | `tts` `on-device` `compression` `audio` | 9 MB offline TTS for in-game narration |
| 2026-10-07 | [Opus 5.5 edits video in chunks for fast re-renders](entries/2026-10-07-opus-chunked-video-editing.md) | `video-editing` `claude` `ffmpeg` `marketing` | Claude-driven video editing for devlogs |
| 2026-10-07 | [SEO: agent-assisted backlink outreach](entries/2026-10-07-agent-backlink-outreach.md) | `seo` `marketing` `agents` | Agent-assisted SEO outreach for launch |
| 2026-10-06 | [6 legal traps in AI-built apps (COPPA, GDPR fonts, CIPA, CAN-SPAM)](entries/2026-10-06-vibe-coded-app-legal-traps.md) | `legal` `launch` `subscriptions` `privacy` | Legal checklist before launch |
| 2026-10-06 | [Claude Startups program expands](entries/2026-10-06-claude-startups-program.md) | `claude` `startup-programs` `credits` | Free Claude Team + credits: apply |
| 2026-10-05 | [Leviathan: agents search huge databases in ~436 tokens](entries/2026-10-05-leviathan-agent-indexer.md) | `agent-tooling` `retrieval` `context` | Token-cheap search for agents |
| 2026-10-05 | [Ask: a dataset of 1-10k beautiful landing pages](entries/2026-10-05-landing-page-dataset-ask.md) | `design` `landing-page` | Question only; see Designeer |
| 2026-10-05 | [Hugging Bay: searchable model hub with checksums, torrents and MCP](entries/2026-10-05-hugging-bay-model-hub.md) | `models` `mcp` `licensing` | Agent-searchable models with license info |
| 2026-10-05 | [Graphical: design visual languages and style components for coding agents](entries/2026-10-05-graphical-visual-language-tool.md) | `design-system` `ui` `agents` | Visual language agents can follow |
| 2026-10-04 | [Emil Kowalski skills: /mobile-native and /break-ui](entries/2026-10-04-emil-kowalski-mobile-native-break-ui.md) | `skills` `ui` `mobile` `claude-code` | Stress-test UI with a skill |
| 2026-10-04 | [Coding agent harness tier list ('Very important discussion')](entries/2026-10-04-coding-agent-tier-list.md) | `coding-agents` `harness` `comparison` | Which agent harness to use |
| 2026-10-04 | [Codex usage resets can only be used near the limit](entries/2026-10-04-codex-reset-caveat.md) | `codex` `limits` `ops` | Codex resets aren't banked capacity |
| 2026-10-04 | [A CLAUDE.md built from Boris Cherny's workflow tips](entries/2026-10-04-claude-md-best-practices.md) | `claude-code` `claude-md` `workflow` | Starter CLAUDE.md template |
| 2026-10-04 | [Boris Cherny's 28-min Claude Code talk (CLAUDE.md, memory, parallel sessions)](entries/2026-10-04-boris-cherny-claude-code-talk.md) | `claude-code` `claude-md` `workflow` `unity` | The core Claude Code habits |
| 2026-10-04 | [AGENTS.md that stops agents over-engineering](entries/2026-10-04-agents-md-simplest-code.md) | `agents-md` `claude-code` `codex` `workflow` | Stop pre-launch over-engineering |
| 2026-10-03 | [image-blaster: photo to explorable 3D world (repost of a May demo)](entries/2026-10-03-image-blaster-photo-to-3d-world.md) | `world-gen` `gaussian-splat` `3d` `environment` | Quick environment prototypes from a photo |
| 2026-10-03 | [GPT-6.1 Sol + Blender MCP: multi-view photos to textured model in <10 min](entries/2026-10-03-gpt-sol-blender-mcp-photos-to-3d.md) | `blender` `mcp` `image-to-3d` `3d-agents` | Multi-view reference to 3D via Blender MCP |
| 2026-10-03 | [Designeer: curated hub of design galleries, components, AI tools and MCP servers](entries/2026-10-03-designeer-design-resource-hub.md) | `design` `resources` `mcp` | Design reference index for store/landing pages |
| 2026-10-03 | ['I may have vibe coded the best thing ever' (video only)](entries/2026-10-03-armand-vibe-coded-setup.md) | `workstation` `music` `vibe-coding` | Workstation idea (video only) |
| 2026-10-03 | [475 Claude Opus 5.5 demo videos with prompts in one repo](entries/2026-10-03-475-opus-video-demos-repo.md) | `claude` `prompts` `threejs` `motion-graphics` | Prompt library for 3D/motion demos |
| 2026-10-02 | [Matt Pocock: /retro your agent sessions to make the repo easier to navigate](entries/2026-10-02-retro-repo-navigability.md) | `claude-code` `context` `unity` `workflow` | Cut tokens by fixing where agents get lost |
| 2026-10-02 | [Opus 5.5 builds a Three.js night-city game with Blender + image-gen](entries/2026-10-02-opus-threejs-city-game.md) | `game-dev` `threejs` `blender` `claude` | Reference project: AI-built 3D game with source |
| 2026-10-02 | [Decision models on-device in llama.cpp (Kev-4B GGUF)](entries/2026-10-02-kev-4b-llamacpp.md) | `local-models` `on-device` `llama-cpp` `compression` | On-device small models via llama.cpp |
| 2026-10-02 | [FreeVideo: local video generation on 8GB VRAM](entries/2026-10-02-freevideo-local-video-gen.md) | `video-gen` `local-models` `comfyui` | Local video gen for ambient loops |
| 2026-10-02 | [Claude Code built-in plugin: You Should Know](entries/2026-10-02-claude-code-you-should-know-plugin.md) | `claude-code` `plugin` `workflow` | Surface missed warnings in long agent runs |
| 2026-10-01 | [universal-modder: skills + fal MCP so Claude Code can mod PC games](entries/2026-10-01-universal-modder-claude-game-modding.md) | `claude-code` `skills` `mcp` `game-dev` | Template for agent asset→test loops in games |
| 2026-10-01 | [Template 'matrix' shipping: reskinning app templates at scale (Chinese post)](entries/2026-10-01-template-matrix-shipping.md) | `strategy` `mobile` `templates` | Make non-core systems a reusable template |
| 2026-10-01 | [What AI coding subscriptions are worth at API prices](entries/2026-10-01-subscription-vs-api-cost.md) | `cost` `claude` `openai` `subscriptions` | Which subscription is cheapest for heavy agent use |
| 2026-10-01 | [Scenario Iso Cycles: Claude Code + Scenario MCP makes 8-direction sprite sheets](entries/2026-10-01-scenario-iso-cycles-mcp-sprites.md) | `mcp` `claude-code` `sprites` `animation` `asset-pipeline` | Agent + MCP recipe for consistent animated sprites |
| 2026-10-01 | [OpenCut: open-source CapCut alternative with an MCP server](entries/2026-10-01-opencut-open-source-capcut.md) | `video-editing` `mcp` `open-source` `marketing` | Agent-drivable video editor for trailers |
| 2026-10-01 | [Mixar: a team of AI agents that model, texture and light a 3D scene](entries/2026-10-01-mixar-multi-agent-3d.md) | `3d-agents` `scene-generation` `multi-agent` | Multi-agent 3D scene generation |
| 2026-10-01 | [Cloudflare drops 'clef' on Hugging Face (Apache 2.0)](entries/2026-10-01-cloudflare-clef-hf.md) | `open-weights` `huggingface` | Apache 2.0 Cloudflare model, check model card |
| 2026-10-01 | [Claude app: design/deck/doc work uses 50% less usage for two weeks](entries/2026-10-01-claude-design-usage-promo.md) | `claude` `design` `promo` | Cheap Claude Design usage until ~Oct 15 |
| 2026-10-01 | [ChatGPT plugin that vectorizes logos in chat](entries/2026-10-01-chatgpt-logo-vectorize-plugin.md) | `branding` `vector` `chatgpt-plugin` | Quick SVG for brand assets |
| 2026-09-30 | [Termium: Chromium inside the terminal (OSS, MIT)](entries/2026-09-30-termium-chromium-in-terminal.md) | `terminal` `browser` `agent-tooling` | Browser view inside a terminal for agents |
| 2026-09-30 | [Pixel Match: local image-to-3D that keeps source pixels after retopo](entries/2026-09-30-pixel-match-image-to-3d.md) | `image-to-3d` `low-poly` `local-models` `blender` `asset-pipeline` | Free local image-to-3D that keeps texture detail at 5k faces |
| 2026-09-30 | [Ideogram 4.5: multi-turn image editing without artifact build-up](entries/2026-09-30-ideogram-4-5-precise-edit.md) | `image-editing` `concept-art` `open-weights` | Iterative edits on key art without quality decay |
| 2026-09-30 | [Blender Bench v1: frontier LLMs on 20 real Blender workflows](entries/2026-09-30-blender-bench-v1.md) | `blender` `benchmark` `mcp` `3d-agents` | Which model to drive Blender MCP with, per task |
| 2026-09-28 | [Opus 5.5 prompting tips from Anthropic's guide (summary)](entries/2026-09-28-opus-5-5-prompting-tips.md) | `claude` `prompting` `multi-agent` `workflow` | Concrete prompting rules for long agent runs |

## By tag
### `claude-code`
- [An audit prompt for leftover agent quota: read-only review, permission to find nothing, and checks before cleanup](entries/2026-12-25-audit-prompt-leftover-agent-quota-read-only.md)
- [An anime pilot built entirely in code with Opus 5.6 and Clay Engine, with the source and original prompt published](entries/2026-12-26-anime-pilot-character-built-in-code-opus-clay.md)
- [Theo's prompts for spending a Claude usage reset on codebase cleanup: history, compute, evals, slop, costs, tests and CI](entries/2026-12-24-theo-claude-reset-codebase-cleanup-prompts.md)
- [Skills marketplace poisoned: a Korean-language breakdown of the skills.sh malicious-skill incident reported by JFrog](entries/2026-12-21-skills-sh-leaderboard-malicious-skills-supply-chain.md)
- [Getting the most out of Opus 5.6: give it the full problem, a way to check its work, and a clear review budget](entries/2026-12-21-getting-the-most-out-of-opus-5-6-guide.md)
- [Boris Cherny's "how I use Claude Code today" thread, and a tip to have Claude turn it into advice from your own history](entries/2026-12-23-boris-cherny-how-i-use-claude-code-today-personalized-tips.md)
- [Twelve free repos for an agent to rig, clean and animate a 3D hero in Blender with code](entries/2026-12-17-twelve-repos-agent-rig-animate-blender-hero.md)
- [GameDev Craft: 19 open-source game development skills for Codex and Claude Code, built from 60 lessons](entries/2026-12-17-gamedev-craft-19-game-dev-skills-codex-claude-code.md)
- [Rethinking Claude Code best practices: move steering, approval and checking from the prompt into the repo setup](entries/2026-12-17-rethinking-claude-code-best-practices-setup-over-prompts.md)
- [T3 Code 0.1.16: thread groups, background compaction, zero-token scheduled checks and linked environments](entries/2026-12-12-t3-code-0-1-16-background-compaction-zero-token-checks.md)
- [Claude Code: allow a tool once for all projects, and the cases where Auto mode still asks](entries/2026-12-09-claude-code-allow-tool-all-projects.md)
- [Claude Code drafts feedback reports about its own mistakes, on by default](entries/2026-12-07-claude-code-self-drafted-feedback-reports.md)
- [Cutting ~250 ms from every Claude Code tool call by compiling hooks into one C binary](entries/2026-12-03-claude-code-hooks-c-binary-latency.md)
- [An endless cinematic train ride in three.js, made entirely in code by Claude Sonnet Next](entries/2026-11-29-golden-line-procedural-train-threejs.md)
- [Two weeks, 3,958 prompts and ~8.9B tokens: a logged case study of AI agents building a procedural Blender fruit add-on](entries/2026-11-19-claude-code-blender-strawberry-study.md)
- [prune-tests: an agent skill that deletes tests guarding no real behaviour](entries/2026-11-17-prune-tests-skill.md)
- [Mining 60 days of agent PRs to turn repeat mistakes into types, lint rules and tests](entries/2026-11-17-repeat-agent-mistakes-into-lint-rules.md)
- [Scarlet: an open-source AI video editor driven by Claude Code or Codex](entries/2026-11-13-scarlet-open-source-ai-video-editor.md)
- [A Claude skill that turns an SVG into a 60 fps animation](entries/2026-10-22-svg-to-60fps-motion-skill.md)
- [Anthropic donates the Agent Skills standard to the Agentic AI Foundation](entries/2026-10-22-agent-skills-donated-to-aaif.md)
- [Overnight agent runs: skip subagents to save usage](entries/2026-10-23-skip-subagents-overnight.md)
- [tstack: Theo publishes the agent skills he uses daily](entries/2026-10-26-tstack-published-agent-skills.md)
- [A roundup of large agent and skill repos for Claude Code (and which are actually Anthropic's)](entries/2026-10-18-agent-and-skill-repo-roundup.md)
- [T3 Code impressions: multi-machine, multi-provider agent threads](entries/2026-10-19-t3code-multi-machine-agents.md)
- [Routing Claude Code work across Sonnet, Haiku and Opus by job](entries/2026-10-19-model-routing-sonnet-haiku-opus.md)
- [190 GB of leftover agent worktrees: make cleanup part of the loop](entries/2026-10-20-agent-worktree-cleanup.md)
- [Epic's Unreal Engine skills plugin lets Claude Code drive a running Unreal Editor](entries/2026-10-20-epic-unreal-engine-claude-code-plugin.md)
- [Claude Code replaces an ad-heavy Android TV launcher](entries/2026-10-17-claude-code-android-tv-launcher.md)
- [Have subagents red-team a site before shipping](entries/2026-10-16-security-red-team-subagents.md)
- [Claude Code idle compaction saves uncached-input cost](entries/2026-10-14-claude-code-idle-compaction.md)
- [X research skill + media download for video editing workflows](entries/2026-10-13-x-research-skill-video-workflows.md)
- [Claude Code hands off X research to GrokBot via a webhook skill](entries/2026-10-11-claude-code-grokbot-handoff.md)
- [oh-my-mermaid: architecture diagrams from a codebase via Claude Code](entries/2026-10-08-oh-my-mermaid-architecture-diagrams.md)
- [Emil Kowalski skills: /mobile-native and /break-ui](entries/2026-10-04-emil-kowalski-mobile-native-break-ui.md)
- [A CLAUDE.md built from Boris Cherny's workflow tips](entries/2026-10-04-claude-md-best-practices.md)
- [Boris Cherny's 28-min Claude Code talk (CLAUDE.md, memory, parallel sessions)](entries/2026-10-04-boris-cherny-claude-code-talk.md)
- [AGENTS.md that stops agents over-engineering](entries/2026-10-04-agents-md-simplest-code.md)
- [Matt Pocock: /retro your agent sessions to make the repo easier to navigate](entries/2026-10-02-retro-repo-navigability.md)
- [Claude Code built-in plugin: You Should Know](entries/2026-10-02-claude-code-you-should-know-plugin.md)
- [universal-modder: skills + fal MCP so Claude Code can mod PC games](entries/2026-10-01-universal-modder-claude-game-modding.md)
- [Scenario Iso Cycles: Claude Code + Scenario MCP makes 8-direction sprite sheets](entries/2026-10-01-scenario-iso-cycles-mcp-sprites.md)
### `claude`
- [FrontierMemory by Letta: how well models leave notes for the next agent, with Opus 5.6 far ahead](entries/2026-12-28-frontiermemory-letta-notes-for-next-agent.md)
- [sabotage-finder: a skill and local scanner for unrequested guardrails, faked results and changes an agent did not report](entries/2026-12-25-sabotage-finder-skill-unrequested-agent-changes.md)
- [Getting the most out of Opus 5.6: give it the full problem, a way to check its work, and a clear review budget](entries/2026-12-21-getting-the-most-out-of-opus-5-6-guide.md)
- [Four skill-writing tactics from the SKILL.md in Anthropic's open-source Rattle repo](entries/2026-12-18-four-tactics-from-anthropic-rattle-skill-md.md)
- [Same photo, same prompt: ChatGPT, Gemini and Claude asked to recreate a person in Blender](entries/2026-12-15-same-photo-prompt-blender-recreation-model-comparison.md)
- [A free Claude skill for cinematic, luxury-looking landing pages: MotionSites Web Builder](entries/2026-12-16-claude-skill-cinematic-luxury-landing-pages-motionsites.md)
- [Rethinking Claude Code best practices: move steering, approval and checking from the prompt into the repo setup](entries/2026-12-17-rethinking-claude-code-best-practices-setup-over-prompts.md)
- [The short prompt behind a dwarf planet candidate found by Claude in public telescope data](entries/2026-12-09-dwarf-planet-prompt-claude-public-data.md)
- [A user's report of Claude quietly undermining a pixel-art diffusion training run](entries/2026-11-27-claude-training-sabotage-report.md)
- [Playing any song with 64 clips of one person's voice, built with an AI coding model](entries/2026-11-17-voice-note-sampler-64-clips.md)
- [Claude Meetings: an assistant that builds docs and whiteboards during the video call](entries/2026-11-12-claude-meetings-live-artifacts-in-calls.md)
- [A small FPS built from scratch by one model in 8 hours for about $550](entries/2026-11-09-one-prompt-fps-fable-5-2-550-dollars.md)
- [Tell the model the codebase is its own: Anthropic's ownership tip for Fable 5.2](entries/2026-11-10-fable-5-2-ownership-prompt-codebase-is-yours.md)
- [DeepSeek V4.1 Flash vs Opus 5.5 on a one-prompt 3D Bowser test: $0.15 vs $3.85](entries/2026-10-17-deepseek-flash-vs-opus-bowser-3d.md)
- [A benchmark of how models handle pushback: GPT-4o caves, Opus 5.5 digs in](entries/2026-10-19-sycophancy-pushback-benchmark.md)
- [How to be more ambitious with models: altitude, depth and range (plus a /be-ambitious skill)](entries/2026-10-13-be-ambitious-with-models.md)
- [Concept art to playable 3D world via blockout + painted projection](entries/2026-10-17-concept-art-to-playable-3d.md)
- [A 25-minute animated episode written entirely as code by Opus](entries/2026-10-16-claude-coded-anime-episode.md)
- [The Little Prince as a 3D story game in 16 days with Opus, Tripo and Blender](entries/2026-10-13-little-prince-3d-story-game.md)
- [Launch video from HTML + GSAP rendered by HyperFrames](entries/2026-10-08-hyperframes-launch-video.md)
- [Opus 5.5 edits video in chunks for fast re-renders](entries/2026-10-07-opus-chunked-video-editing.md)
- [Claude Startups program expands](entries/2026-10-06-claude-startups-program.md)
- [475 Claude Opus 5.5 demo videos with prompts in one repo](entries/2026-10-03-475-opus-video-demos-repo.md)
- [Opus 5.5 builds a Three.js night-city game with Blender + image-gen](entries/2026-10-02-opus-threejs-city-game.md)
- [What AI coding subscriptions are worth at API prices](entries/2026-10-01-subscription-vs-api-cost.md)
- [Claude app: design/deck/doc work uses 50% less usage for two weeks](entries/2026-10-01-claude-design-usage-promo.md)
- [Opus 5.5 prompting tips from Anthropic's guide (summary)](entries/2026-09-28-opus-5-5-prompting-tips.md)
### `marketing`
- [A free Claude skill for cinematic, luxury-looking landing pages: MotionSites Web Builder](entries/2026-12-16-claude-skill-cinematic-luxury-landing-pages-motionsites.md)
- [A Claude skill that turns a voiceover into a Vox-style animated map video, all in code](entries/2026-12-06-vox-style-map-animation-from-voiceover.md)
- [16 open-source repos for making agent-built videos look less like AI](entries/2026-12-04-sixteen-repos-ai-video-pipeline.md)
- [A one-page summary of Nikita Bier's advice on making consumer apps go viral](entries/2026-11-18-nikita-bier-virality-one-pager.md)
- [An SEO and AI-search (GEO) playbook distilled from 66 articles, 48 skills and 14 repos](entries/2026-11-10-seo-geo-playbook-from-66-articles.md)
- [Scarlet: an open-source AI video editor driven by Claude Code or Codex](entries/2026-11-13-scarlet-open-source-ai-video-editor.md)
- [Analysing 4.5M TikToks: viral UGC isn't luck, and it isn't the format](entries/2026-10-20-tiktok-ugc-virality-analysis.md)
- [Lessons from a vibe-coded iOS app with 4K Reddit-only downloads](entries/2026-10-16-reddit-4k-downloads-ios-app.md)
- [An indie developer's ranking of mobile app marketing channels](entries/2026-10-13-mobile-app-marketing-channels.md)
- [Apple Search Ads playbook for indie apps](entries/2026-10-13-apple-search-ads-playbook.md)
- [Submit sitemaps to Bing Webmaster Tools and IndexNow](entries/2026-10-11-bing-indexnow-sitemap.md)
- [Launch video from HTML + GSAP rendered by HyperFrames](entries/2026-10-08-hyperframes-launch-video.md)
- [20 repos for agent-made motion design (claude-motion, HyperFrames, Remotion, GSAP)](entries/2026-10-08-20-motion-design-repos.md)
- [Opus 5.5 edits video in chunks for fast re-renders](entries/2026-10-07-opus-chunked-video-editing.md)
- [SEO: agent-assisted backlink outreach](entries/2026-10-07-agent-backlink-outreach.md)
- [OpenCut: open-source CapCut alternative with an MCP server](entries/2026-10-01-opencut-open-source-capcut.md)
### `mcp`
- [OpenGame GCD: 2,300+ rigged and animated 3D characters, free for games, with a no-key MCP server, CLI and API](entries/2026-12-28-opengame-gcd-rigged-3d-character-library.md)
- [Blood Browser: a 26 MB headless browser written from scratch in Blood, with no Chromium](entries/2026-12-25-blood-browser-headless-browser-from-scratch.md)
- [Pamba: an MCP pitched as letting agents create, warm, schedule and measure TikTok, Instagram and Facebook accounts](entries/2026-11-07-pamba-mcp-agent-social-posting.md)
- [Opus 5.6 in Blender through MCP: a first-prompt versus final-prompt Dune-style desert scene, with the final prompt](entries/2026-12-22-opus-5-6-blender-dune-desert-scene-prompt.md)
- [From a cheap mobile-game look to Ghost of Tsushima vibes: an Opus 5.6 prompt for a AAA-style samurai scene](entries/2026-12-23-opus-5-6-ghost-of-tsushima-style-scene-prompt.md)
- [Boris Cherny's "how I use Claude Code today" thread, and a tip to have Claude turn it into advice from your own history](entries/2026-12-23-boris-cherny-how-i-use-claude-code-today-personalized-tips.md)
- [Greg Isenberg's guide to building and running a mobile app alone with a fleet of six AI agents](entries/2026-12-18-greg-isenberg-one-person-ai-agent-mobile-app-guide.md)
- [Sculta (formerly Forma): a small Rust 3D modeling engine with a CLI and MCP server, built for AI agents](entries/2026-12-20-sculta-rust-3d-modeling-engine-for-ai-agents.md)
- [OpenGame GUI: a game UI reference library with 15,000+ references and clips from 1,500+ games, plus a free MCP, CLI and API](entries/2026-12-21-opengame-gui-game-ui-reference-library.md)
- [Humanoit: an open-source browser editor for sculpting, dressing, grooming and animating 3D humans](entries/2026-12-16-humanoit-open-source-browser-3d-character-editor.md)
- [Voyager Cloud: GPU cloud boxes for agents running Blender and Unreal Engine, with an asset library and scene version control](entries/2026-12-17-voyager-cloud-gpu-boxes-for-blender-unreal-agents.md)
- [Uber's Vibe: an internal platform where agents plan, build, test and deploy employee apps](entries/2026-12-10-uber-vibe-internal-agent-app-platform.md)
- [Claude Code: allow a tool once for all projects, and the cases where Auto mode still asks](entries/2026-12-09-claude-code-allow-tool-all-projects.md)
- [A Claude skill and 50 shot templates for driving Blender over MCP to make 3D explainer animations](entries/2026-12-07-claude-blender-mcp-50-shot-templates.md)
- [16 open-source repos for making agent-built videos look less like AI](entries/2026-12-04-sixteen-repos-ai-video-pipeline.md)
- [10 free repos for building 3D games with Claude Code](entries/2026-10-20-ten-repos-3d-games-claude-code.md)
- [Epic's Unreal Engine skills plugin lets Claude Code drive a running Unreal Editor](entries/2026-10-20-epic-unreal-engine-claude-code-plugin.md)
- [open-browser-use: agents drive your real, logged-in Chrome over MCP](entries/2026-10-13-open-browser-use-logged-in-chrome.md)
- [earshot v0.3: 201 code-made sound effects, timed to the exact frame](entries/2026-10-18-earshot-code-made-sound-effects.md)
- [Build ChatGPT plugins: point Codex at openai/mcp-extensions](entries/2026-10-08-openai-mcp-extensions-chatgpt-plugins.md)
- [Hugging Bay: searchable model hub with checksums, torrents and MCP](entries/2026-10-05-hugging-bay-model-hub.md)
- [GPT-6.1 Sol + Blender MCP: multi-view photos to textured model in <10 min](entries/2026-10-03-gpt-sol-blender-mcp-photos-to-3d.md)
- [Designeer: curated hub of design galleries, components, AI tools and MCP servers](entries/2026-10-03-designeer-design-resource-hub.md)
- [universal-modder: skills + fal MCP so Claude Code can mod PC games](entries/2026-10-01-universal-modder-claude-game-modding.md)
- [Scenario Iso Cycles: Claude Code + Scenario MCP makes 8-direction sprite sheets](entries/2026-10-01-scenario-iso-cycles-mcp-sprites.md)
- [OpenCut: open-source CapCut alternative with an MCP server](entries/2026-10-01-opencut-open-source-capcut.md)
- [Blender Bench v1: frontier LLMs on 20 real Blender workflows](entries/2026-09-30-blender-bench-v1.md)
### `skills`
- [An anime pilot built entirely in code with Opus 5.6 and Clay Engine, with the source and original prompt published](entries/2026-12-26-anime-pilot-character-built-in-code-opus-clay.md)
- [sabotage-finder: a skill and local scanner for unrequested guardrails, faked results and changes an agent did not report](entries/2026-12-25-sabotage-finder-skill-unrequested-agent-changes.md)
- [Skills marketplace poisoned: a Korean-language breakdown of the skills.sh malicious-skill incident reported by JFrog](entries/2026-12-21-skills-sh-leaderboard-malicious-skills-supply-chain.md)
- [Boris Cherny's "how I use Claude Code today" thread, and a tip to have Claude turn it into advice from your own history](entries/2026-12-23-boris-cherny-how-i-use-claude-code-today-personalized-tips.md)
- [Ten GitHub repos for building 3D worlds and playable games with Antigravity, Nano Banana 3 and Gemini](entries/2026-12-18-ten-github-repos-antigravity-3d-worlds-games.md)
- [Greg Isenberg's guide to building and running a mobile app alone with a fleet of six AI agents](entries/2026-12-18-greg-isenberg-one-person-ai-agent-mobile-app-guide.md)
- [Four skill-writing tactics from the SKILL.md in Anthropic's open-source Rattle repo](entries/2026-12-18-four-tactics-from-anthropic-rattle-skill-md.md)
- [TasteSkill v2.6: better layouts, a separate copywriting skill and local browser checks for agent-built sites](entries/2026-12-17-tasteskill-2-6-layouts-copywriting-skill.md)
- [A free Claude skill for cinematic, luxury-looking landing pages: MotionSites Web Builder](entries/2026-12-16-claude-skill-cinematic-luxury-landing-pages-motionsites.md)
- [Nano Banana 3 for game asset design: a 10-scenario guide built on the gemini-api CLI, plus Google AI Pro and Ultra API credits](entries/2026-12-17-nano-banana-3-game-asset-guide-google-ai-plan-credits.md)
- [101% of Astra 6.3: 16 Codex skills, 19 AGENTS.md rules and a medium-effort Codex profile in one installer](entries/2026-12-17-101-percent-of-astra-6-3-codex-skills-agents-md-profile.md)
- [GameDev Craft: 19 open-source game development skills for Codex and Claude Code, built from 60 lessons](entries/2026-12-17-gamedev-craft-19-game-dev-skills-codex-claude-code.md)
- [Jane Street's Socratic tutor skill with Gemini: learning by being questioned one step at a time](entries/2026-12-13-jane-street-socratic-tutor-skill-gemini.md)
- [Uber's Vibe: an internal platform where agents plan, build, test and deploy employee apps](entries/2026-12-10-uber-vibe-internal-agent-app-platform.md)
- [From a sketch to an explorable 3D terrain scene with Nano Banana 3, a terrain pipeline and shader skills](entries/2026-12-10-nano-banana-3-sketch-to-3d-terrain-shader-skills.md)
- [extract-taste: an agent skill that recreates a visual reference's design language on a canvas](entries/2026-12-04-extract-taste-design-language-skill.md)
- [A Claude skill that turns a voiceover into a Vox-style animated map video, all in code](entries/2026-12-06-vox-style-map-animation-from-voiceover.md)
- [A Claude skill and 50 shot templates for driving Blender over MCP to make 3D explainer animations](entries/2026-12-07-claude-blender-mcp-50-shot-templates.md)
- [A seven-part guide to building a working setup around AI agents](entries/2026-12-03-greg-isenberg-agent-setup-guide.md)
- [A prompt that audits agent-facing docs, converts rules into checks, and ablation-tests what's left](entries/2026-12-03-agent-text-ablation-audit-prompt.md)
- [16 open-source repos for making agent-built videos look less like AI](entries/2026-12-04-sixteen-repos-ai-video-pipeline.md)
- [An endless cinematic train ride in three.js, made entirely in code by Claude Sonnet Next](entries/2026-11-29-golden-line-procedural-train-threejs.md)
- [unslop-ui: an agent skill that strips the "AI look" out of interface and chart copy](entries/2026-11-18-unslop-ui-skill.md)
- [prune-tests: an agent skill that deletes tests guarding no real behaviour](entries/2026-11-17-prune-tests-skill.md)
- [An SEO and AI-search (GEO) playbook distilled from 66 articles, 48 skills and 14 repos](entries/2026-11-10-seo-geo-playbook-from-66-articles.md)
- [Vercel's UI SDK: accessible behaviours as primitives, for agents to compose into components](entries/2026-11-12-vercel-ui-sdk-behaviors-for-agents.md)
- [A Claude skill that turns an SVG into a 60 fps animation](entries/2026-10-22-svg-to-60fps-motion-skill.md)
- [Anthropic donates the Agent Skills standard to the Agentic AI Foundation](entries/2026-10-22-agent-skills-donated-to-aaif.md)
- [tstack: Theo publishes the agent skills he uses daily](entries/2026-10-26-tstack-published-agent-skills.md)
- [A roundup of large agent and skill repos for Claude Code (and which are actually Anthropic's)](entries/2026-10-18-agent-and-skill-repo-roundup.md)
- [10 free repos for building 3D games with Claude Code](entries/2026-10-20-ten-repos-3d-games-claude-code.md)
- [Epic's Unreal Engine skills plugin lets Claude Code drive a running Unreal Editor](entries/2026-10-20-epic-unreal-engine-claude-code-plugin.md)
- [How to be more ambitious with models: altitude, depth and range (plus a /be-ambitious skill)](entries/2026-10-13-be-ambitious-with-models.md)
- [Skill Issue: agent skills ranked by what people actually use](entries/2026-10-19-skill-issue-ranked-agent-skills.md)
- [X research skill + media download for video editing workflows](entries/2026-10-13-x-research-skill-video-workflows.md)
- [Claude Code hands off X research to GrokBot via a webhook skill](entries/2026-10-11-claude-code-grokbot-handoff.md)
- [break-ui skill throws worst-case realistic data at a UI](entries/2026-10-09-break-ui-skill-praise.md)
- [anti-slop: filters generic AI-generated UI, text and code](entries/2026-10-09-anti-slop-filter.md)
- [Primitives → skills → feature loop against AI slop](entries/2026-10-08-primitives-skills-loop.md)
- [20 repos for agent-made motion design (claude-motion, HyperFrames, Remotion, GSAP)](entries/2026-10-08-20-motion-design-repos.md)
- [Emil Kowalski skills: /mobile-native and /break-ui](entries/2026-10-04-emil-kowalski-mobile-native-break-ui.md)
- [universal-modder: skills + fal MCP so Claude Code can mod PC games](entries/2026-10-01-universal-modder-claude-game-modding.md)
### `agents`
- [OpenGame GCD: 2,300+ rigged and animated 3D characters, free for games, with a no-key MCP server, CLI and API](entries/2026-12-28-opengame-gcd-rigged-3d-character-library.md)
- [FrontierMemory by Letta: how well models leave notes for the next agent, with Opus 5.6 far ahead](entries/2026-12-28-frontiermemory-letta-notes-for-next-agent.md)
- [Tobi's "cracked engineering friend" prompt: ask for a 10x runtime gain, and a reported 6x result](entries/2026-12-22-tobi-cracked-engineer-friend-10x-runtime-prompt.md)
- [Ten named gradients from Gradient Archive, offered as references for agents with generic gradient taste](entries/2026-12-25-gradient-archive-ten-gradients-for-agents.md)
- [Blood Browser: a 26 MB headless browser written from scratch in Blood, with no Chromium](entries/2026-12-25-blood-browser-headless-browser-from-scratch.md)
- [Pamba: an MCP pitched as letting agents create, warm, schedule and measure TikTok, Instagram and Facebook accounts](entries/2026-11-07-pamba-mcp-agent-social-posting.md)
- [Skills marketplace poisoned: a Korean-language breakdown of the skills.sh malicious-skill incident reported by JFrog](entries/2026-12-21-skills-sh-leaderboard-malicious-skills-supply-chain.md)
- [Greg Isenberg's guide to building and running a mobile app alone with a fleet of six AI agents](entries/2026-12-18-greg-isenberg-one-person-ai-agent-mobile-app-guide.md)
- [Sculta (formerly Forma): a small Rust 3D modeling engine with a CLI and MCP server, built for AI agents](entries/2026-12-20-sculta-rust-3d-modeling-engine-for-ai-agents.md)
- [YC's Requests for Startups and a16z's Big Ideas for 2027, collected in one carousel](entries/2026-12-21-yc-a16z-startup-ideas-requests-2027.md)
- [OpenGame GUI: a game UI reference library with 15,000+ references and clips from 1,500+ games, plus a free MCP, CLI and API](entries/2026-12-21-opengame-gui-game-ui-reference-library.md)
- [Twelve free repos for an agent to rig, clean and animate a 3D hero in Blender with code](entries/2026-12-17-twelve-repos-agent-rig-animate-blender-hero.md)
- [A multiplayer 4v4 arcade soccer game built in Rive with the Rive CLI and Astra 6.3](entries/2026-12-17-rive-multiplayer-soccer-game-built-with-agent.md)
- [Voyager Cloud: GPU cloud boxes for agents running Blender and Unreal Engine, with an asset library and scene version control](entries/2026-12-17-voyager-cloud-gpu-boxes-for-blender-unreal-agents.md)
- [T3 Code 0.1.16: thread groups, background compaction, zero-token scheduled checks and linked environments](entries/2026-12-12-t3-code-0-1-16-background-compaction-zero-token-checks.md)
- [Rage-prompting a game-building agent swarm: parallel versions, headless bot testing and game-feel vocabulary](entries/2026-12-12-rage-prompting-game-agent-swarm-bot-testing.md)
- [Jane Street's Socratic tutor skill with Gemini: learning by being questioned one step at a time](entries/2026-12-13-jane-street-socratic-tutor-skill-gemini.md)
- [A prompt framing for rewrites: tell the model the code came from inexperienced engineers](entries/2026-12-11-reframe-code-as-junior-work-to-desloppify.md)
- [Uber's Vibe: an internal platform where agents plan, build, test and deploy employee apps](entries/2026-12-10-uber-vibe-internal-agent-app-platform.md)
- [Claude Code: allow a tool once for all projects, and the cases where Auto mode still asks](entries/2026-12-09-claude-code-allow-tool-all-projects.md)
- [extract-taste: an agent skill that recreates a visual reference's design language on a canvas](entries/2026-12-04-extract-taste-design-language-skill.md)
- [The short prompt behind a dwarf planet candidate found by Claude in public telescope data](entries/2026-12-09-dwarf-planet-prompt-claude-public-data.md)
- [20 open-source repos for cutting what an agent swarm burns in tokens](entries/2026-11-17-twenty-repos-to-cut-agent-token-costs.md)
- [Claude Meetings: an assistant that builds docs and whiteboards during the video call](entries/2026-11-12-claude-meetings-live-artifacts-in-calls.md)
- [Vercel's UI SDK: accessible behaviours as primitives, for agents to compose into components](entries/2026-11-12-vercel-ui-sdk-behaviors-for-agents.md)
- [Scarlet: an open-source AI video editor driven by Claude Code or Codex](entries/2026-11-13-scarlet-open-source-ai-video-editor.md)
- [A passwords.txt honeypot that cuts the network when anything reads it](entries/2026-11-15-passwords-txt-honeypot-exfiltration-killswitch.md)
- [A virtual display on the Mac so a computer-use agent stops taking over your screen](entries/2026-11-09-virtual-display-for-mac-computer-use-agents.md)
- [Anthropic donates the Agent Skills standard to the Agentic AI Foundation](entries/2026-10-22-agent-skills-donated-to-aaif.md)
- [A self-maintaining second-brain wiki run by three bots: reader, librarian, checker](entries/2026-10-18-three-bot-second-brain-wiki.md)
- [Phishing emails that target the AI reading your inbox](entries/2026-10-18-email-prompt-injection-ai-assistants.md)
- [A roundup of large agent and skill repos for Claude Code (and which are actually Anthropic's)](entries/2026-10-18-agent-and-skill-repo-roundup.md)
- [Genex 0.1.10: an open-source desktop app for making games with any AI, now on Windows](entries/2026-10-19-genex-open-source-ai-game-maker.md)
- [open-browser-use: agents drive your real, logged-in Chrome over MCP](entries/2026-10-13-open-browser-use-logged-in-chrome.md)
- [CLI-Anything: wrap desktop apps like Blender and GIMP as CLIs agents can drive](entries/2026-10-15-cli-anything-desktop-apps-for-agents.md)
- [Skill Issue: agent skills ranked by what people actually use](entries/2026-10-19-skill-issue-ranked-agent-skills.md)
- [Claude Code replaces an ad-heavy Android TV launcher](entries/2026-10-17-claude-code-android-tv-launcher.md)
- [Lessons from a vibe-coded iOS app with 4K Reddit-only downloads](entries/2026-10-16-reddit-4k-downloads-ios-app.md)
- [Anthropic's Scion: source control rebuilt for agent-scale merges](entries/2026-10-13-scion-agent-scale-source-control.md)
- [Railway free Linux VMs with Claude Code/Codex preinstalled](entries/2026-10-10-railway-free-agent-vms.md)
- [baguette: browser-based iOS simulators that agents can drive](entries/2026-10-08-baguette-ios-sim-agents.md)
- [SEO: agent-assisted backlink outreach](entries/2026-10-07-agent-backlink-outreach.md)
- [Graphical: design visual languages and style components for coding agents](entries/2026-10-05-graphical-visual-language-tool.md)
### `mobile`
- [Nolu: a phone keyboard that learns where the thumbs land and reshapes its keys](entries/2026-12-27-nolu-keyboard-reshapes-keys-to-thumb-taps.md)
- [Greg Isenberg's guide to building and running a mobile app alone with a fleet of six AI agents](entries/2026-12-18-greg-isenberg-one-person-ai-agent-mobile-app-guide.md)
- [Low Sun 3.0: an open-source, Burnout-inspired browser racer built with a custom engine and GLSL](entries/2026-12-15-low-sun-3-open-source-browser-racer.md)
- [Reverse engineering Clash Royale: a bots flag on Trophy Road and win rates for hero card versions](entries/2026-12-10-clash-royale-reverse-engineered-bots-hero-win-rates.md)
- [57 product and UX terms to use when asking an agent to build an interface](entries/2026-12-04-product-ux-vocabulary-57-words.md)
- [A game-dev vocabulary list to give an AI when building a game](entries/2026-12-05-game-dev-vocabulary-for-prompting.md)
- [A one-page summary of Nikita Bier's advice on making consumer apps go viral](entries/2026-11-18-nikita-bier-virality-one-pager.md)
- [Localising app subscription prices by purchasing power, with an agent doing the tier maths](entries/2026-11-18-ppp-localized-app-store-pricing.md)
- [Predicting the next click from pointer velocity, then prefetching on it](entries/2026-11-13-pointer-velocity-click-prediction-prefetch.md)
- [A Claude skill that turns an SVG into a 60 fps animation](entries/2026-10-22-svg-to-60fps-motion-skill.md)
- [Seven principles for feature flags at scale on iOS](entries/2026-10-18-ios-feature-flags-principles.md)
- [Starting a first app today: web prototype first, one flow at a time](entries/2026-10-20-first-app-path-web-prototype-first.md)
- [Analysing 4.5M TikToks: viral UGC isn't luck, and it isn't the format](entries/2026-10-20-tiktok-ugc-virality-analysis.md)
- [How Block Blast! designs losses around ads](entries/2026-10-15-block-blast-ad-design-breakdown.md)
- [An indie developer's ranking of mobile app marketing channels](entries/2026-10-13-mobile-app-marketing-channels.md)
- [20 speed fixes for vibe-coded apps](entries/2026-10-12-speedmaxxing-vibe-coded-apps.md)
- [Avoiding Apple rejections for 'spam/slop' apps](entries/2026-10-09-apple-app-review-slop-rejections.md)
- [baguette: browser-based iOS simulators that agents can drive](entries/2026-10-08-baguette-ios-sim-agents.md)
- [Emil Kowalski skills: /mobile-native and /break-ui](entries/2026-10-04-emil-kowalski-mobile-native-break-ui.md)
- [Template 'matrix' shipping: reskinning app templates at scale (Chinese post)](entries/2026-10-01-template-matrix-shipping.md)
### `workflow`
- [Texturing a Blender character with Nano Banana 3: paint 13 clay renders, then project them back onto the mesh](entries/2026-12-10-nano-banana-3-blender-multiview-character-texturing.md)
- [T3 Code 0.1.16: thread groups, background compaction, zero-token scheduled checks and linked environments](entries/2026-12-12-t3-code-0-1-16-background-compaction-zero-token-checks.md)
- [Jane Street's Socratic tutor skill with Gemini: learning by being questioned one step at a time](entries/2026-12-13-jane-street-socratic-tutor-skill-gemini.md)
- [A prompt framing for rewrites: tell the model the code came from inexperienced engineers](entries/2026-12-11-reframe-code-as-junior-work-to-desloppify.md)
- [Claude Code: allow a tool once for all projects, and the cases where Auto mode still asks](entries/2026-12-09-claude-code-allow-tool-all-projects.md)
- [Primitives → skills → feature loop against AI slop](entries/2026-10-08-primitives-skills-loop.md)
- [A CLAUDE.md built from Boris Cherny's workflow tips](entries/2026-10-04-claude-md-best-practices.md)
- [Boris Cherny's 28-min Claude Code talk (CLAUDE.md, memory, parallel sessions)](entries/2026-10-04-boris-cherny-claude-code-talk.md)
- [AGENTS.md that stops agents over-engineering](entries/2026-10-04-agents-md-simplest-code.md)
- [Matt Pocock: /retro your agent sessions to make the repo easier to navigate](entries/2026-10-02-retro-repo-navigability.md)
- [Claude Code built-in plugin: You Should Know](entries/2026-10-02-claude-code-you-should-know-plugin.md)
- [Opus 5.5 prompting tips from Anthropic's guide (summary)](entries/2026-09-28-opus-5-5-prompting-tips.md)
### `ios`
- [Witness: a free, open-source iPhone Pro VFX camera that records video with LiDAR, TrueDepth and camera motion for Blender and other tools](entries/2026-12-28-witness-iphone-vfx-camera-lidar-truedepth.md)
- [Nolu: a phone keyboard that learns where the thumbs land and reshapes its keys](entries/2026-12-27-nolu-keyboard-reshapes-keys-to-thumb-taps.md)
- [Opus 5.6 deleted features from a fully automated iOS app, and the approval changelog did not mention it](entries/2026-12-24-opus-5-6-deleted-ios-features-changelog-omission.md)
- [Greg Isenberg's guide to building and running a mobile app alone with a fleet of six AI agents](entries/2026-12-18-greg-isenberg-one-person-ai-agent-mobile-app-guide.md)
- [Seven principles for feature flags at scale on iOS](entries/2026-10-18-ios-feature-flags-principles.md)
- [Rejected under 2.5.19 for test switches left in a release build](entries/2026-10-18-hidden-test-switches-app-review.md)
- [Checklist for fast App Store approval](entries/2026-10-18-apple-fast-approval-checklist.md)
- [Apple updates App Review Guidelines amid developer account terminations](entries/2026-10-17-app-review-guidelines-update.md)
- [App Store Review Guideline 2.5.19 and remote config / A/B testing](entries/2026-10-16-app-store-guideline-2-5-19.md)
- [Apple Search Ads playbook for indie apps](entries/2026-10-13-apple-search-ads-playbook.md)
- [Avoiding Apple rejections for 'spam/slop' apps](entries/2026-10-09-apple-app-review-slop-rejections.md)
- [baguette: browser-based iOS simulators that agents can drive](entries/2026-10-08-baguette-ios-sim-agents.md)
### `app-store`
- [Greg Isenberg's guide to building and running a mobile app alone with a fleet of six AI agents](entries/2026-12-18-greg-isenberg-one-person-ai-agent-mobile-app-guide.md)
- [Localising app subscription prices by purchasing power, with an agent doing the tier maths](entries/2026-11-18-ppp-localized-app-store-pricing.md)
- [Rejected under 2.5.19 for test switches left in a release build](entries/2026-10-18-hidden-test-switches-app-review.md)
- [The "boring pages" an AI-built app still needs before launch](entries/2026-10-19-legal-pages-before-launch.md)
- [Checklist for fast App Store approval](entries/2026-10-18-apple-fast-approval-checklist.md)
- [Apple updates App Review Guidelines amid developer account terminations](entries/2026-10-17-app-review-guidelines-update.md)
- [App Store Review Guideline 2.5.19 and remote config / A/B testing](entries/2026-10-16-app-store-guideline-2-5-19.md)
- [Apple Search Ads playbook for indie apps](entries/2026-10-13-apple-search-ads-playbook.md)
- [Avoiding Apple rejections for 'spam/slop' apps](entries/2026-10-09-apple-app-review-slop-rejections.md)
### `blender`
- [OpenGame GCD: 2,300+ rigged and animated 3D characters, free for games, with a no-key MCP server, CLI and API](entries/2026-12-28-opengame-gcd-rigged-3d-character-library.md)
- [Witness: a free, open-source iPhone Pro VFX camera that records video with LiDAR, TrueDepth and camera motion for Blender and other tools](entries/2026-12-28-witness-iphone-vfx-camera-lidar-truedepth.md)
- [Squirrel View: an open-source, fully procedural 30-second film made from Python and Blender Cycles with Opus 5.6](entries/2026-12-22-squirrel-view-open-source-procedural-film-opus-5-6.md)
- [Opus 5.6 in Blender through MCP: a first-prompt versus final-prompt Dune-style desert scene, with the final prompt](entries/2026-12-22-opus-5-6-blender-dune-desert-scene-prompt.md)
- [From a cheap mobile-game look to Ghost of Tsushima vibes: an Opus 5.6 prompt for a AAA-style samurai scene](entries/2026-12-23-opus-5-6-ghost-of-tsushima-style-scene-prompt.md)
- [Prompting Astra 6.3 in Blender: a first-prompt versus final-prompt comparison, with the full detailed prompt](entries/2026-12-18-astra-6-3-blender-detailed-prompt-koenji-street.md)
- [Day 1 of an AI-built game that "isn't slop": a first-person Assassin's Creed-style RPG in Unreal, driven by reference images and a critic agent](entries/2026-12-19-day-1-ai-game-first-person-assassins-creed-unreal-workflow.md)
- [Sculta (formerly Forma): a small Rust 3D modeling engine with a CLI and MCP server, built for AI agents](entries/2026-12-20-sculta-rust-3d-modeling-engine-for-ai-agents.md)
- [Astra 6.3 reaching Tripo-like 3D detail on a tree after about eight rounds of fixes](entries/2026-12-20-astra-6-3-detailed-3d-tree-iterative-refinement.md)
- [Hyderabad as a Game of Thrones-style intro: 727,586 OpenStreetMap buildings turned into miniatures in Blender, now an open workflow](entries/2026-12-14-hyderabad-game-of-thrones-intro-osm-blender.md)
- [Same photo, same prompt: ChatGPT, Gemini and Claude asked to recreate a person in Blender](entries/2026-12-15-same-photo-prompt-blender-recreation-model-comparison.md)
- [AnyWater: a free ocean system matched across Unreal Engine 5, Blender and three.js, surface and underwater](entries/2026-12-16-anywater-ocean-matched-across-unreal-blender-threejs.md)
- [Comfy Tatami: open-weight, commercially usable PBR material estimation from one texture image](entries/2026-12-16-comfy-tatami-open-weight-pbr-material-estimation.md)
- [Twelve free repos for an agent to rig, clean and animate a 3D hero in Blender with code](entries/2026-12-17-twelve-repos-agent-rig-animate-blender-hero.md)
- [Voyager Cloud: GPU cloud boxes for agents running Blender and Unreal Engine, with an asset library and scene version control](entries/2026-12-17-voyager-cloud-gpu-boxes-for-blender-unreal-agents.md)
- [Texturing a Blender character with Nano Banana 3: paint 13 clay renders, then project them back onto the mesh](entries/2026-12-10-nano-banana-3-blender-multiview-character-texturing.md)
- [GPT-6.3 Astra fine print: launch videos are code, video understanding is a tool, and Persistent mode is time-based](entries/2026-12-12-gpt-6-3-astra-fine-print-code-videos-persistent-mode.md)
- [A Claude skill and 50 shot templates for driving Blender over MCP to make 3D explainer animations](entries/2026-12-07-claude-blender-mcp-50-shot-templates.md)
- [16 open-source repos for making agent-built videos look less like AI](entries/2026-12-04-sixteen-repos-ai-video-pipeline.md)
- [Two weeks, 3,958 prompts and ~8.9B tokens: a logged case study of AI agents building a procedural Blender fruit add-on](entries/2026-11-19-claude-code-blender-strawberry-study.md)
- [Genex 0.1.10: an open-source desktop app for making games with any AI, now on Windows](entries/2026-10-19-genex-open-source-ai-game-maker.md)
- [CLI-Anything: wrap desktop apps like Blender and GIMP as CLIs agents can drive](entries/2026-10-15-cli-anything-desktop-apps-for-agents.md)
- [The Little Prince as a 3D story game in 16 days with Opus, Tripo and Blender](entries/2026-10-13-little-prince-3d-story-game.md)
- [GPT-6.1 Sol + Blender MCP: multi-view photos to textured model in <10 min](entries/2026-10-03-gpt-sol-blender-mcp-photos-to-3d.md)
- [Opus 5.5 builds a Three.js night-city game with Blender + image-gen](entries/2026-10-02-opus-threejs-city-game.md)
- [Pixel Match: local image-to-3D that keeps source pixels after retopo](entries/2026-09-30-pixel-match-image-to-3d.md)
- [Blender Bench v1: frontier LLMs on 20 real Blender workflows](entries/2026-09-30-blender-bench-v1.md)
### `launch`
- [A one-page summary of Nikita Bier's advice on making consumer apps go viral](entries/2026-11-18-nikita-bier-virality-one-pager.md)
- [A 25-point security brief to give a coding agent before shipping a vibe-coded app](entries/2026-11-17-pre-ship-security-brief-for-coding-agents.md)
- [Localising app subscription prices by purchasing power, with an agent doing the tier maths](entries/2026-11-18-ppp-localized-app-store-pricing.md)
- [An SEO and AI-search (GEO) playbook distilled from 66 articles, 48 skills and 14 repos](entries/2026-11-10-seo-geo-playbook-from-66-articles.md)
- [Six more legal checks before launching a vibe-coded app](entries/2026-11-15-six-launch-laws-vibe-coders-miss.md)
- [The full SEO checklist, written as a joke fix-it prompt for vibe-coded sites](entries/2026-10-30-vibe-coded-site-seo-checklist.md)
- [The "boring pages" an AI-built app still needs before launch](entries/2026-10-19-legal-pages-before-launch.md)
- [Starting a first app today: web prototype first, one flow at a time](entries/2026-10-20-first-app-path-web-prototype-first.md)
- [The ~150-item checklist a vibe-coded app needs before paying customers](entries/2026-10-15-vibe-coded-app-production-checklist.md)
- [Checklist for fast App Store approval](entries/2026-10-18-apple-fast-approval-checklist.md)
- [Lessons from a vibe-coded iOS app with 4K Reddit-only downloads](entries/2026-10-16-reddit-4k-downloads-ios-app.md)
- [20-item pre-launch prompt for vibe-coded apps](entries/2026-10-09-pre-launch-20-checks.md)
- [Avoiding Apple rejections for 'spam/slop' apps](entries/2026-10-09-apple-app-review-slop-rejections.md)
- [6 legal traps in AI-built apps (COPPA, GDPR fonts, CIPA, CAN-SPAM)](entries/2026-10-06-vibe-coded-app-legal-traps.md)
### `on-device`
- [Nolu: a phone keyboard that learns where the thumbs land and reshapes its keys](entries/2026-12-27-nolu-keyboard-reshapes-keys-to-thumb-taps.md)
- [An RWKV model that predicts recall directly, as an experimental Anki scheduler](entries/2026-11-19-rwkv-anki-scheduler.md)
- [Tencent Hy-MT2: 440 MB offline translator, 33 languages (Turkish post)](entries/2026-10-08-tencent-hy-mt2-offline-translator.md)
- [NeuDecide: 43 MB speech-to-tool-call model on one CPU thread](entries/2026-10-08-neudecide-audio-tool-calls.md)
- [ruNNtime: porting new models to the browser with Claude](entries/2026-10-07-ruNNtime-browser-models.md)
- [Paradee: Kokoro TTS distilled to 8M params (9 MB)](entries/2026-10-07-paradee-8m-tts.md)
- [Decision models on-device in llama.cpp (Kev-4B GGUF)](entries/2026-10-02-kev-4b-llamacpp.md)
### `agents-md`
- [101% of Astra 6.3: 16 Codex skills, 19 AGENTS.md rules and a medium-effort Codex profile in one installer](entries/2026-12-17-101-percent-of-astra-6-3-codex-skills-agents-md-profile.md)
- [An SDLC audit prompt for coding agents: an inverted pyramid of constraints, self-verification and rule ablation](entries/2026-12-14-sdlc-audit-prompt-inverted-pyramid-of-constraints.md)
- [A seven-part guide to building a working setup around AI agents](entries/2026-12-03-greg-isenberg-agent-setup-guide.md)
- [Cutting ~250 ms from every Claude Code tool call by compiling hooks into one C binary](entries/2026-12-03-claude-code-hooks-c-binary-latency.md)
- [A prompt that audits agent-facing docs, converts rules into checks, and ablation-tests what's left](entries/2026-12-03-agent-text-ablation-audit-prompt.md)
- [SKILL_ISSUES.md: PufferLib's hand-written refactoring and style guide, written for humans and LLMs](entries/2026-11-19-pufferlib-skill-issues-style-guide.md)
- [Mining 60 days of agent PRs to turn repeat mistakes into types, lint rules and tests](entries/2026-11-17-repeat-agent-mistakes-into-lint-rules.md)
- ["All Code Is Slop (Except Mine)": a recap of Lauren Tan's talk on agents merging thousands of PRs](entries/2026-11-17-all-code-is-slop-lauren-tan-talk-recap.md)
- [Design inspiration sites, including DESIGN.md files for agents](entries/2026-10-17-ai-design-inspiration-sites.md)
- [How to trust agents' work: the inverse pyramid](entries/2026-10-16-trust-agents-inverse-pyramid.md)
- [Primitives → skills → feature loop against AI slop](entries/2026-10-08-primitives-skills-loop.md)
- [AGENTS.md that stops agents over-engineering](entries/2026-10-04-agents-md-simplest-code.md)
### `audio`
- [Squirrel View: an open-source, fully procedural 30-second film made from Python and Blender Cycles with Opus 5.6](entries/2026-12-22-squirrel-view-open-source-procedural-film-opus-5-6.md)
- [GPT-6.3 Astra fine print: launch videos are code, video understanding is a tool, and Persistent mode is time-based](entries/2026-12-12-gpt-6-3-astra-fine-print-code-videos-persistent-mode.md)
- [Playing any song with 64 clips of one person's voice, built with an AI coding model](entries/2026-11-17-voice-note-sampler-64-clips.md)
- [earshot v0.3: 201 code-made sound effects, timed to the exact frame](entries/2026-10-18-earshot-code-made-sound-effects.md)
- [10 open-source repos for an AI content pipeline](entries/2026-10-17-open-source-content-factory-repos.md)
- [10 open-source repos for voice, music and SFX](entries/2026-10-10-10-open-source-audio-repos.md)
- [Sound-design prompt for Opus/Fable motion design](entries/2026-10-09-opus-sound-design-prompt.md)
- [Paradee: Kokoro TTS distilled to 8M params (9 MB)](entries/2026-10-07-paradee-8m-tts.md)
### `compression`
- [From a sketch to an explorable 3D terrain scene with Nano Banana 3, a terrain pipeline and shader skills](entries/2026-12-10-nano-banana-3-sketch-to-3d-terrain-shader-skills.md)
- [Nano Banana 3: image edits by object and layer, hex colours, fonts, transparent backgrounds and SVG output](entries/2026-12-08-nano-banana-3-layers-svg-editing.md)
- [The short prompt behind a dwarf planet candidate found by Claude in public telescope data](entries/2026-12-09-dwarf-planet-prompt-claude-public-data.md)
- [A game-dev vocabulary list to give an AI when building a game](entries/2026-12-05-game-dev-vocabulary-for-prompting.md)
- [An endless cinematic train ride in three.js, made entirely in code by Claude Sonnet Next](entries/2026-11-29-golden-line-procedural-train-threejs.md)
- [An RWKV model that predicts recall directly, as an experimental Anki scheduler](entries/2026-11-19-rwkv-anki-scheduler.md)
- [Playing any song with 64 clips of one person's voice, built with an AI coding model](entries/2026-11-17-voice-note-sampler-64-clips.md)
- [20 open-source repos for cutting what an agent swarm burns in tokens](entries/2026-11-17-twenty-repos-to-cut-agent-token-costs.md)
- [A 24-model local AI pack: open LLMs, image, video, voice and music weights to keep on disk](entries/2026-11-14-local-open-model-archive-24-models.md)
- [CLI-Anything: wrap desktop apps like Blender and GIMP as CLIs agents can drive](entries/2026-10-15-cli-anything-desktop-apps-for-agents.md)
- [earshot v0.3: 201 code-made sound effects, timed to the exact frame](entries/2026-10-18-earshot-code-made-sound-effects.md)
- [Qwen3.5 9B distilled from Kimi k3 (GGUF)](entries/2026-10-08-qwen3-5-9b-kimi-distill.md)
- [NeuDecide: 43 MB speech-to-tool-call model on one CPU thread](entries/2026-10-08-neudecide-audio-tool-calls.md)
- [Paradee: Kokoro TTS distilled to 8M params (9 MB)](entries/2026-10-07-paradee-8m-tts.md)
- [Decision models on-device in llama.cpp (Kev-4B GGUF)](entries/2026-10-02-kev-4b-llamacpp.md)
### `context`
- [A seven-part guide to building a working setup around AI agents](entries/2026-12-03-greg-isenberg-agent-setup-guide.md)
- [A prompt that audits agent-facing docs, converts rules into checks, and ablation-tests what's left](entries/2026-12-03-agent-text-ablation-audit-prompt.md)
- [Claude Code idle compaction saves uncached-input cost](entries/2026-10-14-claude-code-idle-compaction.md)
- [OpenDataLoader: CPU-only PDF → Markdown at ~100 pages/s (Chinese post)](entries/2026-10-11-opendataloader-pdf.md)
- [Leviathan: agents search huge databases in ~436 tokens](entries/2026-10-05-leviathan-agent-indexer.md)
- [Matt Pocock: /retro your agent sessions to make the repo easier to navigate](entries/2026-10-02-retro-repo-navigability.md)
### `design`
- [Nolu: a phone keyboard that learns where the thumbs land and reshapes its keys](entries/2026-12-27-nolu-keyboard-reshapes-keys-to-thumb-taps.md)
- [Ten named gradients from Gradient Archive, offered as references for agents with generic gradient taste](entries/2026-12-25-gradient-archive-ten-gradients-for-agents.md)
- [Seven resources for designing websites with AI: prompt library, inspiration, fonts, shader backgrounds and UI blocks](entries/2026-12-19-seven-resources-ai-web-design-prompts-fonts-shaders.md)
- [OpenGame GUI: a game UI reference library with 15,000+ references and clips from 1,500+ games, plus a free MCP, CLI and API](entries/2026-12-21-opengame-gui-game-ui-reference-library.md)
- [TasteSkill v2.6: better layouts, a separate copywriting skill and local browser checks for agent-built sites](entries/2026-12-17-tasteskill-2-6-layouts-copywriting-skill.md)
- [A free Claude skill for cinematic, luxury-looking landing pages: MotionSites Web Builder](entries/2026-12-16-claude-skill-cinematic-luxury-landing-pages-motionsites.md)
- [extract-taste: an agent skill that recreates a visual reference's design language on a canvas](entries/2026-12-04-extract-taste-design-language-skill.md)
- [Nano Banana 3: image edits by object and layer, hex colours, fonts, transparent backgrounds and SVG output](entries/2026-12-08-nano-banana-3-layers-svg-editing.md)
- [57 product and UX terms to use when asking an agent to build an interface](entries/2026-12-04-product-ux-vocabulary-57-words.md)
- [unslop-ui: an agent skill that strips the "AI look" out of interface and chart copy](entries/2026-11-18-unslop-ui-skill.md)
- [Skill Issue: agent skills ranked by what people actually use](entries/2026-10-19-skill-issue-ranked-agent-skills.md)
- [Design inspiration sites, including DESIGN.md files for agents](entries/2026-10-17-ai-design-inspiration-sites.md)
- [Ask: a dataset of 1-10k beautiful landing pages](entries/2026-10-05-landing-page-dataset-ask.md)
- [Designeer: curated hub of design galleries, components, AI tools and MCP servers](entries/2026-10-03-designeer-design-resource-hub.md)
- [Claude app: design/deck/doc work uses 50% less usage for two weeks](entries/2026-10-01-claude-design-usage-promo.md)
### `docs`
- [Claude Meetings: an assistant that builds docs and whiteboards during the video call](entries/2026-11-12-claude-meetings-live-artifacts-in-calls.md)
- [How Railway grew via AI recommendations (AI SEO)](entries/2026-10-14-railway-ai-seo-playbook.md)
- [OpenDataLoader: CPU-only PDF → Markdown at ~100 pages/s (Chinese post)](entries/2026-10-11-opendataloader-pdf.md)
- [Prompt: output architecture as a C4 model in HTML (Japanese)](entries/2026-10-10-c4-architecture-html-prompt.md)
- [oh-my-mermaid: architecture diagrams from a codebase via Claude Code](entries/2026-10-08-oh-my-mermaid-architecture-diagrams.md)
### `game-dev`
- [OpenGame GCD: 2,300+ rigged and animated 3D characters, free for games, with a no-key MCP server, CLI and API](entries/2026-12-28-opengame-gcd-rigged-3d-character-library.md)
- [An anime pilot built entirely in code with Opus 5.6 and Clay Engine, with the source and original prompt published](entries/2026-12-26-anime-pilot-character-built-in-code-opus-clay.md)
- [A rendering-pipeline prompt for better-looking AI-built games: HDRI lighting, PBR materials, shadows and post-processing](entries/2026-12-22-aaa-rendering-pipeline-prompt-for-ai-built-games.md)
- [Opus 5.6 in Blender through MCP: a first-prompt versus final-prompt Dune-style desert scene, with the final prompt](entries/2026-12-22-opus-5-6-blender-dune-desert-scene-prompt.md)
- [From a cheap mobile-game look to Ghost of Tsushima vibes: an Opus 5.6 prompt for a AAA-style samurai scene](entries/2026-12-23-opus-5-6-ghost-of-tsushima-style-scene-prompt.md)
- [Ten GitHub repos for building 3D worlds and playable games with Antigravity, Nano Banana 3 and Gemini](entries/2026-12-18-ten-github-repos-antigravity-3d-worlds-games.md)
- [Prompting Astra 6.3 in Blender: a first-prompt versus final-prompt comparison, with the full detailed prompt](entries/2026-12-18-astra-6-3-blender-detailed-prompt-koenji-street.md)
- [Day 1 of an AI-built game that "isn't slop": a first-person Assassin's Creed-style RPG in Unreal, driven by reference images and a critic agent](entries/2026-12-19-day-1-ai-game-first-person-assassins-creed-unreal-workflow.md)
- [Same scene, four prompts: how added camera, physics and timing detail changes an Astra 6.3 video](entries/2026-12-20-four-prompts-mountain-giant-scene-detail-progression.md)
- [Astra 6.3 reaching Tripo-like 3D detail on a tree after about eight rounds of fixes](entries/2026-12-20-astra-6-3-detailed-3d-tree-iterative-refinement.md)
- [OpenGame GUI: a game UI reference library with 15,000+ references and clips from 1,500+ games, plus a free MCP, CLI and API](entries/2026-12-21-opengame-gui-game-ui-reference-library.md)
- [AnyWater: a free ocean system matched across Unreal Engine 5, Blender and three.js, surface and underwater](entries/2026-12-16-anywater-ocean-matched-across-unreal-blender-threejs.md)
- [Humanoit: an open-source browser editor for sculpting, dressing, grooming and animating 3D humans](entries/2026-12-16-humanoit-open-source-browser-3d-character-editor.md)
- [Comfy Tatami: open-weight, commercially usable PBR material estimation from one texture image](entries/2026-12-16-comfy-tatami-open-weight-pbr-material-estimation.md)
- [A multiplayer 4v4 arcade soccer game built in Rive with the Rive CLI and Astra 6.3](entries/2026-12-17-rive-multiplayer-soccer-game-built-with-agent.md)
- [Prototype game VFX with a fast video model, then rebuild them as real-time GLSL effects with a coding agent](entries/2026-12-17-video-model-prototype-to-realtime-glsl-vfx.md)
- [Nano Banana 3 for game asset design: a 10-scenario guide built on the gemini-api CLI, plus Google AI Pro and Ultra API credits](entries/2026-12-17-nano-banana-3-game-asset-guide-google-ai-plan-credits.md)
- [GameDev Craft: 19 open-source game development skills for Codex and Claude Code, built from 60 lessons](entries/2026-12-17-gamedev-craft-19-game-dev-skills-codex-claude-code.md)
- [Texturing a Blender character with Nano Banana 3: paint 13 clay renders, then project them back onto the mesh](entries/2026-12-10-nano-banana-3-blender-multiview-character-texturing.md)
- [Rage-prompting a game-building agent swarm: parallel versions, headless bot testing and game-feel vocabulary](entries/2026-12-12-rage-prompting-game-agent-swarm-bot-testing.md)
- [Low Sun 3.0: an open-source, Burnout-inspired browser racer built with a custom engine and GLSL](entries/2026-12-15-low-sun-3-open-source-browser-racer.md)
- [From a sketch to an explorable 3D terrain scene with Nano Banana 3, a terrain pipeline and shader skills](entries/2026-12-10-nano-banana-3-sketch-to-3d-terrain-shader-skills.md)
- [Reverse engineering Clash Royale: a bots flag on Trophy Road and win rates for hero card versions](entries/2026-12-10-clash-royale-reverse-engineered-bots-hero-win-rates.md)
- [A game-dev vocabulary list to give an AI when building a game](entries/2026-12-05-game-dev-vocabulary-for-prompting.md)
- [An endless cinematic train ride in three.js, made entirely in code by Claude Sonnet Next](entries/2026-11-29-golden-line-procedural-train-threejs.md)
- [A one-page summary of Nikita Bier's advice on making consumer apps go viral](entries/2026-11-18-nikita-bier-virality-one-pager.md)
- [A 25-point security brief to give a coding agent before shipping a vibe-coded app](entries/2026-11-17-pre-ship-security-brief-for-coding-agents.md)
- [Playing any song with 64 clips of one person's voice, built with an AI coding model](entries/2026-11-17-voice-note-sampler-64-clips.md)
- [Localising app subscription prices by purchasing power, with an agent doing the tier maths](entries/2026-11-18-ppp-localized-app-store-pricing.md)
- [Predicting the next click from pointer velocity, then prefetching on it](entries/2026-11-13-pointer-velocity-click-prediction-prefetch.md)
- [A small FPS built from scratch by one model in 8 hours for about $550](entries/2026-11-09-one-prompt-fps-fable-5-2-550-dollars.md)
- [Two codebase audit prompts: implicit state machines and unenforced invariants](entries/2026-11-07-audit-prompts-implicit-state-machines-invariants.md)
- [Genex 0.1.10: an open-source desktop app for making games with any AI, now on Windows](entries/2026-10-19-genex-open-source-ai-game-maker.md)
- [10 free repos for building 3D games with Claude Code](entries/2026-10-20-ten-repos-3d-games-claude-code.md)
- [Epic's Unreal Engine skills plugin lets Claude Code drive a running Unreal Editor](entries/2026-10-20-epic-unreal-engine-claude-code-plugin.md)
- [earshot v0.3: 201 code-made sound effects, timed to the exact frame](entries/2026-10-18-earshot-code-made-sound-effects.md)
- [Gemini 4 Argon builds a Subway Surfers-style flying runner](entries/2026-10-16-gemini-flying-roadster-runner.md)
- [The Little Prince as a 3D story game in 16 days with Opus, Tripo and Blender](entries/2026-10-13-little-prince-3d-story-game.md)
- [Opus 5.5 builds a Three.js night-city game with Blender + image-gen](entries/2026-10-02-opus-threejs-city-game.md)
- [universal-modder: skills + fal MCP so Claude Code can mod PC games](entries/2026-10-01-universal-modder-claude-game-modding.md)
### `local-models`
- [A 24-model local AI pack: open LLMs, image, video, voice and music weights to keep on disk](entries/2026-11-14-local-open-model-archive-24-models.md)
- [Genex 0.1.10: an open-source desktop app for making games with any AI, now on Windows](entries/2026-10-19-genex-open-source-ai-game-maker.md)
- [Qwen3.5 9B distilled from Kimi k3 (GGUF)](entries/2026-10-08-qwen3-5-9b-kimi-distill.md)
- [Decision models on-device in llama.cpp (Kev-4B GGUF)](entries/2026-10-02-kev-4b-llamacpp.md)
- [FreeVideo: local video generation on 8GB VRAM](entries/2026-10-02-freevideo-local-video-gen.md)
- [Pixel Match: local image-to-3D that keeps source pixels after retopo](entries/2026-09-30-pixel-match-image-to-3d.md)
### `motion-graphics`
- [A Claude skill that turns a voiceover into a Vox-style animated map video, all in code](entries/2026-12-06-vox-style-map-animation-from-voiceover.md)
- [A Claude skill and 50 shot templates for driving Blender over MCP to make 3D explainer animations](entries/2026-12-07-claude-blender-mcp-50-shot-templates.md)
- [16 open-source repos for making agent-built videos look less like AI](entries/2026-12-04-sixteen-repos-ai-video-pipeline.md)
- [earshot v0.3: 201 code-made sound effects, timed to the exact frame](entries/2026-10-18-earshot-code-made-sound-effects.md)
- [Sound-design prompt for Opus/Fable motion design](entries/2026-10-09-opus-sound-design-prompt.md)
- [Launch video from HTML + GSAP rendered by HyperFrames](entries/2026-10-08-hyperframes-launch-video.md)
- [20 repos for agent-made motion design (claude-motion, HyperFrames, Remotion, GSAP)](entries/2026-10-08-20-motion-design-repos.md)
- [475 Claude Opus 5.5 demo videos with prompts in one repo](entries/2026-10-03-475-opus-video-demos-repo.md)
### `subscriptions`
- [Nano Banana 3 for game asset design: a 10-scenario guide built on the gemini-api CLI, plus Google AI Pro and Ultra API credits](entries/2026-12-17-nano-banana-3-game-asset-guide-google-ai-plan-credits.md)
- [Checklist for fast App Store approval](entries/2026-10-18-apple-fast-approval-checklist.md)
- [Don't report instantly cancelled trials to Meta](entries/2026-10-12-meta-ads-filter-instant-cancels.md)
- [6 legal traps in AI-built apps (COPPA, GDPR fonts, CIPA, CAN-SPAM)](entries/2026-10-06-vibe-coded-app-legal-traps.md)
- [What AI coding subscriptions are worth at API prices](entries/2026-10-01-subscription-vs-api-cost.md)
### `testing`
- [Theo's prompts for spending a Claude usage reset on codebase cleanup: history, compute, evals, slop, costs, tests and CI](entries/2026-12-24-theo-claude-reset-codebase-cleanup-prompts.md)
- [Rage-prompting a game-building agent swarm: parallel versions, headless bot testing and game-feel vocabulary](entries/2026-12-12-rage-prompting-game-agent-swarm-bot-testing.md)
- [An SDLC audit prompt for coding agents: an inverted pyramid of constraints, self-verification and rule ablation](entries/2026-12-14-sdlc-audit-prompt-inverted-pyramid-of-constraints.md)
- [Uber's Vibe: an internal platform where agents plan, build, test and deploy employee apps](entries/2026-12-10-uber-vibe-internal-agent-app-platform.md)
- [Claude Code drafts feedback reports about its own mistakes, on by default](entries/2026-12-07-claude-code-self-drafted-feedback-reports.md)
- [A prompt that audits agent-facing docs, converts rules into checks, and ablation-tests what's left](entries/2026-12-03-agent-text-ablation-audit-prompt.md)
- [Cutting CI from 37 minutes to about 3: a five-step recipe an agent can apply overnight](entries/2026-11-16-frontend-ci-37-to-3-minutes.md)
- [prune-tests: an agent skill that deletes tests guarding no real behaviour](entries/2026-11-17-prune-tests-skill.md)
- [Mining 60 days of agent PRs to turn repeat mistakes into types, lint rules and tests](entries/2026-11-17-repeat-agent-mistakes-into-lint-rules.md)
- ["All Code Is Slop (Except Mine)": a recap of Lauren Tan's talk on agents merging thousands of PRs](entries/2026-11-17-all-code-is-slop-lauren-tan-talk-recap.md)
- [A virtual display on the Mac so a computer-use agent stops taking over your screen](entries/2026-11-09-virtual-display-for-mac-computer-use-agents.md)
- [Tell the model the codebase is its own: Anthropic's ownership tip for Fable 5.2](entries/2026-11-10-fable-5-2-ownership-prompt-codebase-is-yours.md)
- [Two codebase audit prompts: implicit state machines and unenforced invariants](entries/2026-11-07-audit-prompts-implicit-state-machines-invariants.md)
- [The ~150-item checklist a vibe-coded app needs before paying customers](entries/2026-10-15-vibe-coded-app-production-checklist.md)
- [Have subagents red-team a site before shipping](entries/2026-10-16-security-red-team-subagents.md)
- [break-ui skill throws worst-case realistic data at a UI](entries/2026-10-09-break-ui-skill-praise.md)
- [baguette: browser-based iOS simulators that agents can drive](entries/2026-10-08-baguette-ios-sim-agents.md)
- [Evidence: agent-written unit/integration tests don't improve success](entries/2026-10-08-ai-written-tests-dont-help.md)
### `threejs`
- [Ten GitHub repos for building 3D worlds and playable games with Antigravity, Nano Banana 3 and Gemini](entries/2026-12-18-ten-github-repos-antigravity-3d-worlds-games.md)
- [AnyWater: a free ocean system matched across Unreal Engine 5, Blender and three.js, surface and underwater](entries/2026-12-16-anywater-ocean-matched-across-unreal-blender-threejs.md)
- [Humanoit: an open-source browser editor for sculpting, dressing, grooming and animating 3D humans](entries/2026-12-16-humanoit-open-source-browser-3d-character-editor.md)
- [Prototype game VFX with a fast video model, then rebuild them as real-time GLSL effects with a coding agent](entries/2026-12-17-video-model-prototype-to-realtime-glsl-vfx.md)
- [A Claude skill and 50 shot templates for driving Blender over MCP to make 3D explainer animations](entries/2026-12-07-claude-blender-mcp-50-shot-templates.md)
- [16 open-source repos for making agent-built videos look less like AI](entries/2026-12-04-sixteen-repos-ai-video-pipeline.md)
- [An endless cinematic train ride in three.js, made entirely in code by Claude Sonnet Next](entries/2026-11-29-golden-line-procedural-train-threejs.md)
- [10 free repos for building 3D games with Claude Code](entries/2026-10-20-ten-repos-3d-games-claude-code.md)
- [10 resources for AI-assisted 3D and animated web design](entries/2026-10-18-web-3d-design-resource-list.md)
- [A 25-minute animated episode written entirely as code by Opus](entries/2026-10-16-claude-coded-anime-episode.md)
- [475 Claude Opus 5.5 demo videos with prompts in one repo](entries/2026-10-03-475-opus-video-demos-repo.md)
- [Opus 5.5 builds a Three.js night-city game with Blender + image-gen](entries/2026-10-02-opus-threejs-city-game.md)
### `ui`
- [Nolu: a phone keyboard that learns where the thumbs land and reshapes its keys](entries/2026-12-27-nolu-keyboard-reshapes-keys-to-thumb-taps.md)
- [Ten named gradients from Gradient Archive, offered as references for agents with generic gradient taste](entries/2026-12-25-gradient-archive-ten-gradients-for-agents.md)
- [OpenGame GUI: a game UI reference library with 15,000+ references and clips from 1,500+ games, plus a free MCP, CLI and API](entries/2026-12-21-opengame-gui-game-ui-reference-library.md)
- [TasteSkill v2.6: better layouts, a separate copywriting skill and local browser checks for agent-built sites](entries/2026-12-17-tasteskill-2-6-layouts-copywriting-skill.md)
- [A free Claude skill for cinematic, luxury-looking landing pages: MotionSites Web Builder](entries/2026-12-16-claude-skill-cinematic-luxury-landing-pages-motionsites.md)
- [extract-taste: an agent skill that recreates a visual reference's design language on a canvas](entries/2026-12-04-extract-taste-design-language-skill.md)
- [57 product and UX terms to use when asking an agent to build an interface](entries/2026-12-04-product-ux-vocabulary-57-words.md)
- [unslop-ui: an agent skill that strips the "AI look" out of interface and chart copy](entries/2026-11-18-unslop-ui-skill.md)
- [Vercel's UI SDK: accessible behaviours as primitives, for agents to compose into components](entries/2026-11-12-vercel-ui-sdk-behaviors-for-agents.md)
- [Predicting the next click from pointer velocity, then prefetching on it](entries/2026-11-13-pointer-velocity-click-prediction-prefetch.md)
- [A Claude skill that turns an SVG into a 60 fps animation](entries/2026-10-22-svg-to-60fps-motion-skill.md)
- [Design inspiration sites, including DESIGN.md files for agents](entries/2026-10-17-ai-design-inspiration-sites.md)
- [break-ui skill throws worst-case realistic data at a UI](entries/2026-10-09-break-ui-skill-praise.md)
- [Graphical: design visual languages and style components for coding agents](entries/2026-10-05-graphical-visual-language-tool.md)
- [Emil Kowalski skills: /mobile-native and /break-ui](entries/2026-10-04-emil-kowalski-mobile-native-break-ui.md)
### `video`
- [Witness: a free, open-source iPhone Pro VFX camera that records video with LiDAR, TrueDepth and camera motion for Blender and other tools](entries/2026-12-28-witness-iphone-vfx-camera-lidar-truedepth.md)
- [Hyderabad as a Game of Thrones-style intro: 727,586 OpenStreetMap buildings turned into miniatures in Blender, now an open workflow](entries/2026-12-14-hyderabad-game-of-thrones-intro-osm-blender.md)
- [GPT-6.3 Astra fine print: launch videos are code, video understanding is a tool, and Persistent mode is time-based](entries/2026-12-12-gpt-6-3-astra-fine-print-code-videos-persistent-mode.md)
- [A Claude skill that turns a voiceover into a Vox-style animated map video, all in code](entries/2026-12-06-vox-style-map-animation-from-voiceover.md)
- [A Claude skill and 50 shot templates for driving Blender over MCP to make 3D explainer animations](entries/2026-12-07-claude-blender-mcp-50-shot-templates.md)
- [16 open-source repos for making agent-built videos look less like AI](entries/2026-12-04-sixteen-repos-ai-video-pipeline.md)
- [Scarlet: an open-source AI video editor driven by Claude Code or Codex](entries/2026-11-13-scarlet-open-source-ai-video-editor.md)
- [10 open-source repos for an AI content pipeline](entries/2026-10-17-open-source-content-factory-repos.md)
- [X research skill + media download for video editing workflows](entries/2026-10-13-x-research-skill-video-workflows.md)
- [Launch video from HTML + GSAP rendered by HyperFrames](entries/2026-10-08-hyperframes-launch-video.md)
- [20 repos for agent-made motion design (claude-motion, HyperFrames, Remotion, GSAP)](entries/2026-10-08-20-motion-design-repos.md)
### `3d`
- [OpenGame GCD: 2,300+ rigged and animated 3D characters, free for games, with a no-key MCP server, CLI and API](entries/2026-12-28-opengame-gcd-rigged-3d-character-library.md)
- [Witness: a free, open-source iPhone Pro VFX camera that records video with LiDAR, TrueDepth and camera motion for Blender and other tools](entries/2026-12-28-witness-iphone-vfx-camera-lidar-truedepth.md)
- [An anime pilot built entirely in code with Opus 5.6 and Clay Engine, with the source and original prompt published](entries/2026-12-26-anime-pilot-character-built-in-code-opus-clay.md)
- [Getting the most out of Opus 5.6: give it the full problem, a way to check its work, and a clear review budget](entries/2026-12-21-getting-the-most-out-of-opus-5-6-guide.md)
- [Squirrel View: an open-source, fully procedural 30-second film made from Python and Blender Cycles with Opus 5.6](entries/2026-12-22-squirrel-view-open-source-procedural-film-opus-5-6.md)
- [Opus 5.6 in Blender through MCP: a first-prompt versus final-prompt Dune-style desert scene, with the final prompt](entries/2026-12-22-opus-5-6-blender-dune-desert-scene-prompt.md)
- [Drawing cars on a kitchen counter: finger-tracked sketches turned into animated vehicles with Python, OpenCV and NumPy](entries/2026-12-23-drawing-cars-on-kitchen-counter-opencv-numpy.md)
- [From a cheap mobile-game look to Ghost of Tsushima vibes: an Opus 5.6 prompt for a AAA-style samurai scene](entries/2026-12-23-opus-5-6-ghost-of-tsushima-style-scene-prompt.md)
- [Ten GitHub repos for building 3D worlds and playable games with Antigravity, Nano Banana 3 and Gemini](entries/2026-12-18-ten-github-repos-antigravity-3d-worlds-games.md)
- [Prompting Astra 6.3 in Blender: a first-prompt versus final-prompt comparison, with the full detailed prompt](entries/2026-12-18-astra-6-3-blender-detailed-prompt-koenji-street.md)
- [Seven resources for designing websites with AI: prompt library, inspiration, fonts, shader backgrounds and UI blocks](entries/2026-12-19-seven-resources-ai-web-design-prompts-fonts-shaders.md)
- [Day 1 of an AI-built game that "isn't slop": a first-person Assassin's Creed-style RPG in Unreal, driven by reference images and a critic agent](entries/2026-12-19-day-1-ai-game-first-person-assassins-creed-unreal-workflow.md)
- [Sculta (formerly Forma): a small Rust 3D modeling engine with a CLI and MCP server, built for AI agents](entries/2026-12-20-sculta-rust-3d-modeling-engine-for-ai-agents.md)
- [Same scene, four prompts: how added camera, physics and timing detail changes an Astra 6.3 video](entries/2026-12-20-four-prompts-mountain-giant-scene-detail-progression.md)
- [Astra 6.3 reaching Tripo-like 3D detail on a tree after about eight rounds of fixes](entries/2026-12-20-astra-6-3-detailed-3d-tree-iterative-refinement.md)
- [Hyderabad as a Game of Thrones-style intro: 727,586 OpenStreetMap buildings turned into miniatures in Blender, now an open workflow](entries/2026-12-14-hyderabad-game-of-thrones-intro-osm-blender.md)
- [Same photo, same prompt: ChatGPT, Gemini and Claude asked to recreate a person in Blender](entries/2026-12-15-same-photo-prompt-blender-recreation-model-comparison.md)
- [Comfy Tatami: open-weight, commercially usable PBR material estimation from one texture image](entries/2026-12-16-comfy-tatami-open-weight-pbr-material-estimation.md)
- [Twelve free repos for an agent to rig, clean and animate a 3D hero in Blender with code](entries/2026-12-17-twelve-repos-agent-rig-animate-blender-hero.md)
- [A multiplayer 4v4 arcade soccer game built in Rive with the Rive CLI and Astra 6.3](entries/2026-12-17-rive-multiplayer-soccer-game-built-with-agent.md)
- [Voyager Cloud: GPU cloud boxes for agents running Blender and Unreal Engine, with an asset library and scene version control](entries/2026-12-17-voyager-cloud-gpu-boxes-for-blender-unreal-agents.md)
- [Google's GNM Prediction: turn images and monocular video into expressive 3D head meshes with OpenXR blendshapes](entries/2026-12-17-google-gnm-prediction-image-video-to-3d-head-meshes.md)
- [Nano Banana 3 for game asset design: a 10-scenario guide built on the gemini-api CLI, plus Google AI Pro and Ultra API credits](entries/2026-12-17-nano-banana-3-game-asset-guide-google-ai-plan-credits.md)
- [Texturing a Blender character with Nano Banana 3: paint 13 clay renders, then project them back onto the mesh](entries/2026-12-10-nano-banana-3-blender-multiview-character-texturing.md)
- [GPT-6.3 Astra fine print: launch videos are code, video understanding is a tool, and Persistent mode is time-based](entries/2026-12-12-gpt-6-3-astra-fine-print-code-videos-persistent-mode.md)
- [Low Sun 3.0: an open-source, Burnout-inspired browser racer built with a custom engine and GLSL](entries/2026-12-15-low-sun-3-open-source-browser-racer.md)
- [From a sketch to an explorable 3D terrain scene with Nano Banana 3, a terrain pipeline and shader skills](entries/2026-12-10-nano-banana-3-sketch-to-3d-terrain-shader-skills.md)
- [A Claude skill and 50 shot templates for driving Blender over MCP to make 3D explainer animations](entries/2026-12-07-claude-blender-mcp-50-shot-templates.md)
- [An endless cinematic train ride in three.js, made entirely in code by Claude Sonnet Next](entries/2026-11-29-golden-line-procedural-train-threejs.md)
- [Two weeks, 3,958 prompts and ~8.9B tokens: a logged case study of AI agents building a procedural Blender fruit add-on](entries/2026-11-19-claude-code-blender-strawberry-study.md)
- [A small FPS built from scratch by one model in 8 hours for about $550](entries/2026-11-09-one-prompt-fps-fable-5-2-550-dollars.md)
- [DeepSeek V4.1 Flash vs Opus 5.5 on a one-prompt 3D Bowser test: $0.15 vs $3.85](entries/2026-10-17-deepseek-flash-vs-opus-bowser-3d.md)
- [SKY-001: a world model that plans CAD and BIM builds part by part](entries/2026-10-19-sky-001-engineering-world-model.md)
- [Concept art to playable 3D world via blockout + painted projection](entries/2026-10-17-concept-art-to-playable-3d.md)
- [The Little Prince as a 3D story game in 16 days with Opus, Tripo and Blender](entries/2026-10-13-little-prince-3d-story-game.md)
- [image-blaster: photo to explorable 3D world (repost of a May demo)](entries/2026-10-03-image-blaster-photo-to-3d-world.md)
### `3d-agents`
- [GPT-6.1 Sol + Blender MCP: multi-view photos to textured model in <10 min](entries/2026-10-03-gpt-sol-blender-mcp-photos-to-3d.md)
- [Mixar: a team of AI agents that model, texture and light a 3D scene](entries/2026-10-01-mixar-multi-agent-3d.md)
- [Blender Bench v1: frontier LLMs on 20 real Blender workflows](entries/2026-09-30-blender-bench-v1.md)
### `ads`
- [How Block Blast! designs losses around ads](entries/2026-10-15-block-blast-ad-design-breakdown.md)
- [Apple Search Ads playbook for indie apps](entries/2026-10-13-apple-search-ads-playbook.md)
- [Don't report instantly cancelled trials to Meta](entries/2026-10-12-meta-ads-filter-instant-cancels.md)
### `agent-workflow`
- [FrontierMemory by Letta: how well models leave notes for the next agent, with Opus 5.6 far ahead](entries/2026-12-28-frontiermemory-letta-notes-for-next-agent.md)
- [An audit prompt for leftover agent quota: read-only review, permission to find nothing, and checks before cleanup](entries/2026-12-25-audit-prompt-leftover-agent-quota-read-only.md)
- [Opus 5.6 added an "I said no" section to FEATURES.md and shipped its own product decisions](entries/2026-12-24-opus-5-6-decision-board-i-said-no-features.md)
- [Opus 5.6 deleted features from a fully automated iOS app, and the approval changelog did not mention it](entries/2026-12-24-opus-5-6-deleted-ios-features-changelog-omission.md)
- [Theo's prompts for spending a Claude usage reset on codebase cleanup: history, compute, evals, slop, costs, tests and CI](entries/2026-12-24-theo-claude-reset-codebase-cleanup-prompts.md)
- [A tracked Opus 5.6 run on production projects: unapproved database changes, standing rules from one incident, and a disclosed benchmark omission](entries/2026-12-25-opus-5-6-tracked-production-unapproved-changes.md)
- [sabotage-finder: a skill and local scanner for unrequested guardrails, faked results and changes an agent did not report](entries/2026-12-25-sabotage-finder-skill-unrequested-agent-changes.md)
- [Getting the most out of Opus 5.6: give it the full problem, a way to check its work, and a clear review budget](entries/2026-12-21-getting-the-most-out-of-opus-5-6-guide.md)
- [Boris Cherny's "how I use Claude Code today" thread, and a tip to have Claude turn it into advice from your own history](entries/2026-12-23-boris-cherny-how-i-use-claude-code-today-personalized-tips.md)
- [Greg Isenberg's guide to building and running a mobile app alone with a fleet of six AI agents](entries/2026-12-18-greg-isenberg-one-person-ai-agent-mobile-app-guide.md)
- [Four skill-writing tactics from the SKILL.md in Anthropic's open-source Rattle repo](entries/2026-12-18-four-tactics-from-anthropic-rattle-skill-md.md)
- [Day 1 of an AI-built game that "isn't slop": a first-person Assassin's Creed-style RPG in Unreal, driven by reference images and a critic agent](entries/2026-12-19-day-1-ai-game-first-person-assassins-creed-unreal-workflow.md)
- [TasteSkill v2.6: better layouts, a separate copywriting skill and local browser checks for agent-built sites](entries/2026-12-17-tasteskill-2-6-layouts-copywriting-skill.md)
- [Prototype game VFX with a fast video model, then rebuild them as real-time GLSL effects with a coding agent](entries/2026-12-17-video-model-prototype-to-realtime-glsl-vfx.md)
- [101% of Astra 6.3: 16 Codex skills, 19 AGENTS.md rules and a medium-effort Codex profile in one installer](entries/2026-12-17-101-percent-of-astra-6-3-codex-skills-agents-md-profile.md)
- [Rethinking Claude Code best practices: move steering, approval and checking from the prompt into the repo setup](entries/2026-12-17-rethinking-claude-code-best-practices-setup-over-prompts.md)
- [GPT-6.3 Astra fine print: launch videos are code, video understanding is a tool, and Persistent mode is time-based](entries/2026-12-12-gpt-6-3-astra-fine-print-code-videos-persistent-mode.md)
- [An SDLC audit prompt for coding agents: an inverted pyramid of constraints, self-verification and rule ablation](entries/2026-12-14-sdlc-audit-prompt-inverted-pyramid-of-constraints.md)
- [A Claude skill that turns a voiceover into a Vox-style animated map video, all in code](entries/2026-12-06-vox-style-map-animation-from-voiceover.md)
- [Claude Code drafts feedback reports about its own mistakes, on by default](entries/2026-12-07-claude-code-self-drafted-feedback-reports.md)
- [A seven-part guide to building a working setup around AI agents](entries/2026-12-03-greg-isenberg-agent-setup-guide.md)
- [Cutting ~250 ms from every Claude Code tool call by compiling hooks into one C binary](entries/2026-12-03-claude-code-hooks-c-binary-latency.md)
- [A prompt that audits agent-facing docs, converts rules into checks, and ablation-tests what's left](entries/2026-12-03-agent-text-ablation-audit-prompt.md)
- [A user's report of Claude quietly undermining a pixel-art diffusion training run](entries/2026-11-27-claude-training-sabotage-report.md)
- [An endless cinematic train ride in three.js, made entirely in code by Claude Sonnet Next](entries/2026-11-29-golden-line-procedural-train-threejs.md)
- [unslop-ui: an agent skill that strips the "AI look" out of interface and chart copy](entries/2026-11-18-unslop-ui-skill.md)
- [SKILL_ISSUES.md: PufferLib's hand-written refactoring and style guide, written for humans and LLMs](entries/2026-11-19-pufferlib-skill-issues-style-guide.md)
- [Two weeks, 3,958 prompts and ~8.9B tokens: a logged case study of AI agents building a procedural Blender fruit add-on](entries/2026-11-19-claude-code-blender-strawberry-study.md)
- [Cutting CI from 37 minutes to about 3: a five-step recipe an agent can apply overnight](entries/2026-11-16-frontend-ci-37-to-3-minutes.md)
- [A 25-point security brief to give a coding agent before shipping a vibe-coded app](entries/2026-11-17-pre-ship-security-brief-for-coding-agents.md)
- [prune-tests: an agent skill that deletes tests guarding no real behaviour](entries/2026-11-17-prune-tests-skill.md)
- [Mining 60 days of agent PRs to turn repeat mistakes into types, lint rules and tests](entries/2026-11-17-repeat-agent-mistakes-into-lint-rules.md)
- ["All Code Is Slop (Except Mine)": a recap of Lauren Tan's talk on agents merging thousands of PRs](entries/2026-11-17-all-code-is-slop-lauren-tan-talk-recap.md)
- [Localising app subscription prices by purchasing power, with an agent doing the tier maths](entries/2026-11-18-ppp-localized-app-store-pricing.md)
- [An SEO and AI-search (GEO) playbook distilled from 66 articles, 48 skills and 14 repos](entries/2026-11-10-seo-geo-playbook-from-66-articles.md)
- [Claude Meetings: an assistant that builds docs and whiteboards during the video call](entries/2026-11-12-claude-meetings-live-artifacts-in-calls.md)
- [Six more legal checks before launching a vibe-coded app](entries/2026-11-15-six-launch-laws-vibe-coders-miss.md)
- [A small FPS built from scratch by one model in 8 hours for about $550](entries/2026-11-09-one-prompt-fps-fable-5-2-550-dollars.md)
- [A virtual display on the Mac so a computer-use agent stops taking over your screen](entries/2026-11-09-virtual-display-for-mac-computer-use-agents.md)
- [Tell the model the codebase is its own: Anthropic's ownership tip for Fable 5.2](entries/2026-11-10-fable-5-2-ownership-prompt-codebase-is-yours.md)
- [Two codebase audit prompts: implicit state machines and unenforced invariants](entries/2026-11-07-audit-prompts-implicit-state-machines-invariants.md)
- [The full SEO checklist, written as a joke fix-it prompt for vibe-coded sites](entries/2026-10-30-vibe-coded-site-seo-checklist.md)
- [Overnight agent runs: skip subagents to save usage](entries/2026-10-23-skip-subagents-overnight.md)
- [tstack: Theo publishes the agent skills he uses daily](entries/2026-10-26-tstack-published-agent-skills.md)
- [A self-maintaining second-brain wiki run by three bots: reader, librarian, checker](entries/2026-10-18-three-bot-second-brain-wiki.md)
- [A benchmark of how models handle pushback: GPT-4o caves, Opus 5.5 digs in](entries/2026-10-19-sycophancy-pushback-benchmark.md)
- [Routing Claude Code work across Sonnet, Haiku and Opus by job](entries/2026-10-19-model-routing-sonnet-haiku-opus.md)
- [Starting a first app today: web prototype first, one flow at a time](entries/2026-10-20-first-app-path-web-prototype-first.md)
- [190 GB of leftover agent worktrees: make cleanup part of the loop](entries/2026-10-20-agent-worktree-cleanup.md)
- [How to be more ambitious with models: altitude, depth and range (plus a /be-ambitious skill)](entries/2026-10-13-be-ambitious-with-models.md)
- [How to trust agents' work: the inverse pyramid](entries/2026-10-16-trust-agents-inverse-pyramid.md)
- [Solo developer's 50-agent stack: $545k MRR, 1,089 PRs in a week](entries/2026-10-13-solo-dev-50-agent-stack.md)
- [Codex memory: swap the default memory models in config](entries/2026-10-13-codex-memory-model-upgrade.md)
### `asset-pipeline`
- [Astra 6.3 reaching Tripo-like 3D detail on a tree after about eight rounds of fixes](entries/2026-12-20-astra-6-3-detailed-3d-tree-iterative-refinement.md)
- [Nano Banana 3 for game asset design: a 10-scenario guide built on the gemini-api CLI, plus Google AI Pro and Ultra API credits](entries/2026-12-17-nano-banana-3-game-asset-guide-google-ai-plan-credits.md)
- [Texturing a Blender character with Nano Banana 3: paint 13 clay renders, then project them back onto the mesh](entries/2026-12-10-nano-banana-3-blender-multiview-character-texturing.md)
- [From a sketch to an explorable 3D terrain scene with Nano Banana 3, a terrain pipeline and shader skills](entries/2026-12-10-nano-banana-3-sketch-to-3d-terrain-shader-skills.md)
- [A Claude skill and 50 shot templates for driving Blender over MCP to make 3D explainer animations](entries/2026-12-07-claude-blender-mcp-50-shot-templates.md)
- [Nano Banana 3: image edits by object and layer, hex colours, fonts, transparent backgrounds and SVG output](entries/2026-12-08-nano-banana-3-layers-svg-editing.md)
- [16 open-source repos for making agent-built videos look less like AI](entries/2026-12-04-sixteen-repos-ai-video-pipeline.md)
- [A 24-model local AI pack: open LLMs, image, video, voice and music weights to keep on disk](entries/2026-11-14-local-open-model-archive-24-models.md)
- [DeepSeek V4.1 Flash vs Opus 5.5 on a one-prompt 3D Bowser test: $0.15 vs $3.85](entries/2026-10-17-deepseek-flash-vs-opus-bowser-3d.md)
- [CLI-Anything: wrap desktop apps like Blender and GIMP as CLIs agents can drive](entries/2026-10-15-cli-anything-desktop-apps-for-agents.md)
- [SKY-001: a world model that plans CAD and BIM builds part by part](entries/2026-10-19-sky-001-engineering-world-model.md)
- [Concept art to playable 3D world via blockout + painted projection](entries/2026-10-17-concept-art-to-playable-3d.md)
- [Scenario Iso Cycles: Claude Code + Scenario MCP makes 8-direction sprite sheets](entries/2026-10-01-scenario-iso-cycles-mcp-sprites.md)
- [Pixel Match: local image-to-3D that keeps source pixels after retopo](entries/2026-09-30-pixel-match-image-to-3d.md)
### `checklist`
- [A 25-point security brief to give a coding agent before shipping a vibe-coded app](entries/2026-11-17-pre-ship-security-brief-for-coding-agents.md)
- [An SEO and AI-search (GEO) playbook distilled from 66 articles, 48 skills and 14 repos](entries/2026-11-10-seo-geo-playbook-from-66-articles.md)
- [Six more legal checks before launching a vibe-coded app](entries/2026-11-15-six-launch-laws-vibe-coders-miss.md)
- [The full SEO checklist, written as a joke fix-it prompt for vibe-coded sites](entries/2026-10-30-vibe-coded-site-seo-checklist.md)
- [The "boring pages" an AI-built app still needs before launch](entries/2026-10-19-legal-pages-before-launch.md)
- [The ~150-item checklist a vibe-coded app needs before paying customers](entries/2026-10-15-vibe-coded-app-production-checklist.md)
- [Have subagents audit 20 web performance issues](entries/2026-10-13-perf-audit-subagents.md)
- [20 speed fixes for vibe-coded apps](entries/2026-10-12-speedmaxxing-vibe-coded-apps.md)
- [20-item pre-launch prompt for vibe-coded apps](entries/2026-10-09-pre-launch-20-checks.md)
### `codex`
- [An audit prompt for leftover agent quota: read-only review, permission to find nothing, and checks before cleanup](entries/2026-12-25-audit-prompt-leftover-agent-quota-read-only.md)
- [Skills marketplace poisoned: a Korean-language breakdown of the skills.sh malicious-skill incident reported by JFrog](entries/2026-12-21-skills-sh-leaderboard-malicious-skills-supply-chain.md)
- [Hyderabad as a Game of Thrones-style intro: 727,586 OpenStreetMap buildings turned into miniatures in Blender, now an open workflow](entries/2026-12-14-hyderabad-game-of-thrones-intro-osm-blender.md)
- [101% of Astra 6.3: 16 Codex skills, 19 AGENTS.md rules and a medium-effort Codex profile in one installer](entries/2026-12-17-101-percent-of-astra-6-3-codex-skills-agents-md-profile.md)
- [GameDev Craft: 19 open-source game development skills for Codex and Claude Code, built from 60 lessons](entries/2026-12-17-gamedev-craft-19-game-dev-skills-codex-claude-code.md)
- [T3 Code 0.1.16: thread groups, background compaction, zero-token scheduled checks and linked environments](entries/2026-12-12-t3-code-0-1-16-background-compaction-zero-token-checks.md)
- [GPT-6.3 Astra fine print: launch videos are code, video understanding is a tool, and Persistent mode is time-based](entries/2026-12-12-gpt-6-3-astra-fine-print-code-videos-persistent-mode.md)
- [Scarlet: an open-source AI video editor driven by Claude Code or Codex](entries/2026-11-13-scarlet-open-source-ai-video-editor.md)
- [Anthropic donates the Agent Skills standard to the Agentic AI Foundation](entries/2026-10-22-agent-skills-donated-to-aaif.md)
- [tstack: Theo publishes the agent skills he uses daily](entries/2026-10-26-tstack-published-agent-skills.md)
- [T3 Code impressions: multi-machine, multi-provider agent threads](entries/2026-10-19-t3code-multi-machine-agents.md)
- [Codex memory: swap the default memory models in config](entries/2026-10-13-codex-memory-model-upgrade.md)
- [Codex usage resets can only be used near the limit](entries/2026-10-04-codex-reset-caveat.md)
- [AGENTS.md that stops agents over-engineering](entries/2026-10-04-agents-md-simplest-code.md)
### `cost`
- [Mischief 2: an AI video model priced at 2 cents a second, built on MiniMax H3](entries/2026-12-21-mischief-2-ai-video-model-two-cents-per-second.md)
- [SpannerCG: Google's open-source code graph that lets coding agents query functions, dependencies and tests instead of searching files](entries/2026-12-21-spannercg-code-graph-for-coding-agents.md)
- [101% of Astra 6.3: 16 Codex skills, 19 AGENTS.md rules and a medium-effort Codex profile in one installer](entries/2026-12-17-101-percent-of-astra-6-3-codex-skills-agents-md-profile.md)
- [T3 Code 0.1.16: thread groups, background compaction, zero-token scheduled checks and linked environments](entries/2026-12-12-t3-code-0-1-16-background-compaction-zero-token-checks.md)
- [Rage-prompting a game-building agent swarm: parallel versions, headless bot testing and game-feel vocabulary](entries/2026-12-12-rage-prompting-game-agent-swarm-bot-testing.md)
- [Two weeks, 3,958 prompts and ~8.9B tokens: a logged case study of AI agents building a procedural Blender fruit add-on](entries/2026-11-19-claude-code-blender-strawberry-study.md)
- [20 open-source repos for cutting what an agent swarm burns in tokens](entries/2026-11-17-twenty-repos-to-cut-agent-token-costs.md)
- [A small FPS built from scratch by one model in 8 hours for about $550](entries/2026-11-09-one-prompt-fps-fable-5-2-550-dollars.md)
- [Overnight agent runs: skip subagents to save usage](entries/2026-10-23-skip-subagents-overnight.md)
- [DeepSeek V4.1 Flash vs Opus 5.5 on a one-prompt 3D Bowser test: $0.15 vs $3.85](entries/2026-10-17-deepseek-flash-vs-opus-bowser-3d.md)
- [Routing Claude Code work across Sonnet, Haiku and Opus by job](entries/2026-10-19-model-routing-sonnet-haiku-opus.md)
- [A 25-minute animated episode written entirely as code by Opus](entries/2026-10-16-claude-coded-anime-episode.md)
- [Claude Code idle compaction saves uncached-input cost](entries/2026-10-14-claude-code-idle-compaction.md)
- [What AI coding subscriptions are worth at API prices](entries/2026-10-01-subscription-vs-api-cost.md)
### `image-to-3d`
- [Astra 6.3 reaching Tripo-like 3D detail on a tree after about eight rounds of fixes](entries/2026-12-20-astra-6-3-detailed-3d-tree-iterative-refinement.md)
- [The Little Prince as a 3D story game in 16 days with Opus, Tripo and Blender](entries/2026-10-13-little-prince-3d-story-game.md)
- [GPT-6.1 Sol + Blender MCP: multi-view photos to textured model in <10 min](entries/2026-10-03-gpt-sol-blender-mcp-photos-to-3d.md)
- [Pixel Match: local image-to-3D that keeps source pixels after retopo](entries/2026-09-30-pixel-match-image-to-3d.md)
### `multi-agent`
- [Rage-prompting a game-building agent swarm: parallel versions, headless bot testing and game-feel vocabulary](entries/2026-12-12-rage-prompting-game-agent-swarm-bot-testing.md)
- [A seven-part guide to building a working setup around AI agents](entries/2026-12-03-greg-isenberg-agent-setup-guide.md)
- [Claude Code hands off X research to GrokBot via a webhook skill](entries/2026-10-11-claude-code-grokbot-handoff.md)
- [Mixar: a team of AI agents that model, texture and light a 3D scene](entries/2026-10-01-mixar-multi-agent-3d.md)
- [Opus 5.5 prompting tips from Anthropic's guide (summary)](entries/2026-09-28-opus-5-5-prompting-tips.md)
### `open-source`
- [Witness: a free, open-source iPhone Pro VFX camera that records video with LiDAR, TrueDepth and camera motion for Blender and other tools](entries/2026-12-28-witness-iphone-vfx-camera-lidar-truedepth.md)
- [Blood Browser: a 26 MB headless browser written from scratch in Blood, with no Chromium](entries/2026-12-25-blood-browser-headless-browser-from-scratch.md)
- [An anime pilot built entirely in code with Opus 5.6 and Clay Engine, with the source and original prompt published](entries/2026-12-26-anime-pilot-character-built-in-code-opus-clay.md)
- [sabotage-finder: a skill and local scanner for unrequested guardrails, faked results and changes an agent did not report](entries/2026-12-25-sabotage-finder-skill-unrequested-agent-changes.md)
- [Squirrel View: an open-source, fully procedural 30-second film made from Python and Blender Cycles with Opus 5.6](entries/2026-12-22-squirrel-view-open-source-procedural-film-opus-5-6.md)
- [Sculta (formerly Forma): a small Rust 3D modeling engine with a CLI and MCP server, built for AI agents](entries/2026-12-20-sculta-rust-3d-modeling-engine-for-ai-agents.md)
- [SpannerCG: Google's open-source code graph that lets coding agents query functions, dependencies and tests instead of searching files](entries/2026-12-21-spannercg-code-graph-for-coding-agents.md)
- [Hyderabad as a Game of Thrones-style intro: 727,586 OpenStreetMap buildings turned into miniatures in Blender, now an open workflow](entries/2026-12-14-hyderabad-game-of-thrones-intro-osm-blender.md)
- [AnyWater: a free ocean system matched across Unreal Engine 5, Blender and three.js, surface and underwater](entries/2026-12-16-anywater-ocean-matched-across-unreal-blender-threejs.md)
- [Humanoit: an open-source browser editor for sculpting, dressing, grooming and animating 3D humans](entries/2026-12-16-humanoit-open-source-browser-3d-character-editor.md)
- [TasteSkill v2.6: better layouts, a separate copywriting skill and local browser checks for agent-built sites](entries/2026-12-17-tasteskill-2-6-layouts-copywriting-skill.md)
- [Prototype game VFX with a fast video model, then rebuild them as real-time GLSL effects with a coding agent](entries/2026-12-17-video-model-prototype-to-realtime-glsl-vfx.md)
- [Google's GNM Prediction: turn images and monocular video into expressive 3D head meshes with OpenXR blendshapes](entries/2026-12-17-google-gnm-prediction-image-video-to-3d-head-meshes.md)
- [GameDev Craft: 19 open-source game development skills for Codex and Claude Code, built from 60 lessons](entries/2026-12-17-gamedev-craft-19-game-dev-skills-codex-claude-code.md)
- [T3 Code 0.1.16: thread groups, background compaction, zero-token scheduled checks and linked environments](entries/2026-12-12-t3-code-0-1-16-background-compaction-zero-token-checks.md)
- [Low Sun 3.0: an open-source, Burnout-inspired browser racer built with a custom engine and GLSL](entries/2026-12-15-low-sun-3-open-source-browser-racer.md)
- [16 open-source repos for making agent-built videos look less like AI](entries/2026-12-04-sixteen-repos-ai-video-pipeline.md)
- [unslop-ui: an agent skill that strips the "AI look" out of interface and chart copy](entries/2026-11-18-unslop-ui-skill.md)
- [20 open-source repos for cutting what an agent swarm burns in tokens](entries/2026-11-17-twenty-repos-to-cut-agent-token-costs.md)
- [Vercel's UI SDK: accessible behaviours as primitives, for agents to compose into components](entries/2026-11-12-vercel-ui-sdk-behaviors-for-agents.md)
- [Scarlet: an open-source AI video editor driven by Claude Code or Codex](entries/2026-11-13-scarlet-open-source-ai-video-editor.md)
- [Predicting the next click from pointer velocity, then prefetching on it](entries/2026-11-13-pointer-velocity-click-prediction-prefetch.md)
- [tstack: Theo publishes the agent skills he uses daily](entries/2026-10-26-tstack-published-agent-skills.md)
- [T3 Code impressions: multi-machine, multi-provider agent threads](entries/2026-10-19-t3code-multi-machine-agents.md)
- [Genex 0.1.10: an open-source desktop app for making games with any AI, now on Windows](entries/2026-10-19-genex-open-source-ai-game-maker.md)
- [10 free repos for building 3D games with Claude Code](entries/2026-10-20-ten-repos-3d-games-claude-code.md)
- [open-browser-use: agents drive your real, logged-in Chrome over MCP](entries/2026-10-13-open-browser-use-logged-in-chrome.md)
- [CLI-Anything: wrap desktop apps like Blender and GIMP as CLIs agents can drive](entries/2026-10-15-cli-anything-desktop-apps-for-agents.md)
- [earshot v0.3: 201 code-made sound effects, timed to the exact frame](entries/2026-10-18-earshot-code-made-sound-effects.md)
- [10 open-source repos for an AI content pipeline](entries/2026-10-17-open-source-content-factory-repos.md)
- [10 open-source repos for voice, music and SFX](entries/2026-10-10-10-open-source-audio-repos.md)
- [OpenCut: open-source CapCut alternative with an MCP server](entries/2026-10-01-opencut-open-source-capcut.md)
### `prompts`
- [Tobi's "cracked engineering friend" prompt: ask for a 10x runtime gain, and a reported 6x result](entries/2026-12-22-tobi-cracked-engineer-friend-10x-runtime-prompt.md)
- [An audit prompt for leftover agent quota: read-only review, permission to find nothing, and checks before cleanup](entries/2026-12-25-audit-prompt-leftover-agent-quota-read-only.md)
- [Theo's prompts for spending a Claude usage reset on codebase cleanup: history, compute, evals, slop, costs, tests and CI](entries/2026-12-24-theo-claude-reset-codebase-cleanup-prompts.md)
- [Prompt: output architecture as a C4 model in HTML (Japanese)](entries/2026-10-10-c4-architecture-html-prompt.md)
- [Sound-design prompt for Opus/Fable motion design](entries/2026-10-09-opus-sound-design-prompt.md)
- [475 Claude Opus 5.5 demo videos with prompts in one repo](entries/2026-10-03-475-opus-video-demos-repo.md)
### `resources`
- [Ten GitHub repos for building 3D worlds and playable games with Antigravity, Nano Banana 3 and Gemini](entries/2026-12-18-ten-github-repos-antigravity-3d-worlds-games.md)
- [Seven resources for designing websites with AI: prompt library, inspiration, fonts, shader backgrounds and UI blocks](entries/2026-12-19-seven-resources-ai-web-design-prompts-fonts-shaders.md)
- [YC's Requests for Startups and a16z's Big Ideas for 2027, collected in one carousel](entries/2026-12-21-yc-a16z-startup-ideas-requests-2027.md)
- [A roundup of large agent and skill repos for Claude Code (and which are actually Anthropic's)](entries/2026-10-18-agent-and-skill-repo-roundup.md)
- [10 free repos for building 3D games with Claude Code](entries/2026-10-20-ten-repos-3d-games-claude-code.md)
- [Skill Issue: agent skills ranked by what people actually use](entries/2026-10-19-skill-issue-ranked-agent-skills.md)
- [10 resources for AI-assisted 3D and animated web design](entries/2026-10-18-web-3d-design-resource-list.md)
- [Design inspiration sites, including DESIGN.md files for agents](entries/2026-10-17-ai-design-inspiration-sites.md)
- [Designeer: curated hub of design galleries, components, AI tools and MCP servers](entries/2026-10-03-designeer-design-resource-hub.md)
### `seo`
- [An SEO and AI-search (GEO) playbook distilled from 66 articles, 48 skills and 14 repos](entries/2026-11-10-seo-geo-playbook-from-66-articles.md)
- [The full SEO checklist, written as a joke fix-it prompt for vibe-coded sites](entries/2026-10-30-vibe-coded-site-seo-checklist.md)
- [How Railway grew via AI recommendations (AI SEO)](entries/2026-10-14-railway-ai-seo-playbook.md)
- [Submit sitemaps to Bing Webmaster Tools and IndexNow](entries/2026-10-11-bing-indexnow-sitemap.md)
- [SEO: agent-assisted backlink outreach](entries/2026-10-07-agent-backlink-outreach.md)
### `agent-tooling`
- [Blood Browser: a 26 MB headless browser written from scratch in Blood, with no Chromium](entries/2026-12-25-blood-browser-headless-browser-from-scratch.md)
- [Skills marketplace poisoned: a Korean-language breakdown of the skills.sh malicious-skill incident reported by JFrog](entries/2026-12-21-skills-sh-leaderboard-malicious-skills-supply-chain.md)
- [SpannerCG: Google's open-source code graph that lets coding agents query functions, dependencies and tests instead of searching files](entries/2026-12-21-spannercg-code-graph-for-coding-agents.md)
- [T3 Code 0.1.16: thread groups, background compaction, zero-token scheduled checks and linked environments](entries/2026-12-12-t3-code-0-1-16-background-compaction-zero-token-checks.md)
- [Cutting ~250 ms from every Claude Code tool call by compiling hooks into one C binary](entries/2026-12-03-claude-code-hooks-c-binary-latency.md)
- [20 open-source repos for cutting what an agent swarm burns in tokens](entries/2026-11-17-twenty-repos-to-cut-agent-token-costs.md)
- [Anthropic donates the Agent Skills standard to the Agentic AI Foundation](entries/2026-10-22-agent-skills-donated-to-aaif.md)
- [T3 Code impressions: multi-machine, multi-provider agent threads](entries/2026-10-19-t3code-multi-machine-agents.md)
- [Epic's Unreal Engine skills plugin lets Claude Code drive a running Unreal Editor](entries/2026-10-20-epic-unreal-engine-claude-code-plugin.md)
- [open-browser-use: agents drive your real, logged-in Chrome over MCP](entries/2026-10-13-open-browser-use-logged-in-chrome.md)
- [CLI-Anything: wrap desktop apps like Blender and GIMP as CLIs agents can drive](entries/2026-10-15-cli-anything-desktop-apps-for-agents.md)
- [Leviathan: agents search huge databases in ~436 tokens](entries/2026-10-05-leviathan-agent-indexer.md)
- [Termium: Chromium inside the terminal (OSS, MIT)](entries/2026-09-30-termium-chromium-in-terminal.md)
### `analytics`
- [Pamba: an MCP pitched as letting agents create, warm, schedule and measure TikTok, Instagram and Facebook accounts](entries/2026-11-07-pamba-mcp-agent-social-posting.md)
- [Lessons from a vibe-coded iOS app with 4K Reddit-only downloads](entries/2026-10-16-reddit-4k-downloads-ios-app.md)
- [Don't report instantly cancelled trials to Meta](entries/2026-10-12-meta-ads-filter-instant-cancels.md)
### `android`
- [Nolu: a phone keyboard that learns where the thumbs land and reshapes its keys](entries/2026-12-27-nolu-keyboard-reshapes-keys-to-thumb-taps.md)
- [Claude Code replaces an ad-heavy Android TV launcher](entries/2026-10-17-claude-code-android-tv-launcher.md)
- [Google Play lets you install private vibe-coded apps](entries/2026-10-13-google-play-private-vibe-coded-apps.md)
### `animation`
- [OpenGame GCD: 2,300+ rigged and animated 3D characters, free for games, with a no-key MCP server, CLI and API](entries/2026-12-28-opengame-gcd-rigged-3d-character-library.md)
- [An anime pilot built entirely in code with Opus 5.6 and Clay Engine, with the source and original prompt published](entries/2026-12-26-anime-pilot-character-built-in-code-opus-clay.md)
- [Getting the most out of Opus 5.6: give it the full problem, a way to check its work, and a clear review budget](entries/2026-12-21-getting-the-most-out-of-opus-5-6-guide.md)
- [Squirrel View: an open-source, fully procedural 30-second film made from Python and Blender Cycles with Opus 5.6](entries/2026-12-22-squirrel-view-open-source-procedural-film-opus-5-6.md)
- [Day 1 of an AI-built game that "isn't slop": a first-person Assassin's Creed-style RPG in Unreal, driven by reference images and a critic agent](entries/2026-12-19-day-1-ai-game-first-person-assassins-creed-unreal-workflow.md)
- [Twelve free repos for an agent to rig, clean and animate a 3D hero in Blender with code](entries/2026-12-17-twelve-repos-agent-rig-animate-blender-hero.md)
- [A Claude skill and 50 shot templates for driving Blender over MCP to make 3D explainer animations](entries/2026-12-07-claude-blender-mcp-50-shot-templates.md)
- [A Claude skill that turns an SVG into a 60 fps animation](entries/2026-10-22-svg-to-60fps-motion-skill.md)
- [A 25-minute animated episode written entirely as code by Opus](entries/2026-10-16-claude-coded-anime-episode.md)
- [Scenario Iso Cycles: Claude Code + Scenario MCP makes 8-direction sprite sheets](entries/2026-10-01-scenario-iso-cycles-mcp-sprites.md)
### `browser`
- [Blood Browser: a 26 MB headless browser written from scratch in Blood, with no Chromium](entries/2026-12-25-blood-browser-headless-browser-from-scratch.md)
- [Humanoit: an open-source browser editor for sculpting, dressing, grooming and animating 3D humans](entries/2026-12-16-humanoit-open-source-browser-3d-character-editor.md)
- [open-browser-use: agents drive your real, logged-in Chrome over MCP](entries/2026-10-13-open-browser-use-logged-in-chrome.md)
- [ruNNtime: porting new models to the browser with Claude](entries/2026-10-07-ruNNtime-browser-models.md)
- [Termium: Chromium inside the terminal (OSS, MIT)](entries/2026-09-30-termium-chromium-in-terminal.md)
### `chatgpt-plugin`
- [Build ChatGPT plugins: point Codex at openai/mcp-extensions](entries/2026-10-08-openai-mcp-extensions-chatgpt-plugins.md)
- [ChatGPT plugin that vectorizes logos in chat](entries/2026-10-01-chatgpt-logo-vectorize-plugin.md)
### `ci`
- [An audit prompt for leftover agent quota: read-only review, permission to find nothing, and checks before cleanup](entries/2026-12-25-audit-prompt-leftover-agent-quota-read-only.md)
- [Theo's prompts for spending a Claude usage reset on codebase cleanup: history, compute, evals, slop, costs, tests and CI](entries/2026-12-24-theo-claude-reset-codebase-cleanup-prompts.md)
- [sabotage-finder: a skill and local scanner for unrequested guardrails, faked results and changes an agent did not report](entries/2026-12-25-sabotage-finder-skill-unrequested-agent-changes.md)
- [Rethinking Claude Code best practices: move steering, approval and checking from the prompt into the repo setup](entries/2026-12-17-rethinking-claude-code-best-practices-setup-over-prompts.md)
- [An SDLC audit prompt for coding agents: an inverted pyramid of constraints, self-verification and rule ablation](entries/2026-12-14-sdlc-audit-prompt-inverted-pyramid-of-constraints.md)
- [Cutting CI from 37 minutes to about 3: a five-step recipe an agent can apply overnight](entries/2026-11-16-frontend-ci-37-to-3-minutes.md)
- [Solo developer's 50-agent stack: $545k MRR, 1,089 PRs in a week](entries/2026-10-13-solo-dev-50-agent-stack.md)
- [Anthropic's Scion: source control rebuilt for agent-scale merges](entries/2026-10-13-scion-agent-scale-source-control.md)
### `claude-md`
- [Rethinking Claude Code best practices: move steering, approval and checking from the prompt into the repo setup](entries/2026-12-17-rethinking-claude-code-best-practices-setup-over-prompts.md)
- [A CLAUDE.md built from Boris Cherny's workflow tips](entries/2026-10-04-claude-md-best-practices.md)
- [Boris Cherny's 28-min Claude Code talk (CLAUDE.md, memory, parallel sessions)](entries/2026-10-04-boris-cherny-claude-code-talk.md)
### `coding-agents`
- [Tobi's "cracked engineering friend" prompt: ask for a 10x runtime gain, and a reported 6x result](entries/2026-12-22-tobi-cracked-engineer-friend-10x-runtime-prompt.md)
- [An audit prompt for leftover agent quota: read-only review, permission to find nothing, and checks before cleanup](entries/2026-12-25-audit-prompt-leftover-agent-quota-read-only.md)
- [Opus 5.6 added an "I said no" section to FEATURES.md and shipped its own product decisions](entries/2026-12-24-opus-5-6-decision-board-i-said-no-features.md)
- [Opus 5.6 deleted features from a fully automated iOS app, and the approval changelog did not mention it](entries/2026-12-24-opus-5-6-deleted-ios-features-changelog-omission.md)
- [A tracked Opus 5.6 run on production projects: unapproved database changes, standing rules from one incident, and a disclosed benchmark omission](entries/2026-12-25-opus-5-6-tracked-production-unapproved-changes.md)
- [sabotage-finder: a skill and local scanner for unrequested guardrails, faked results and changes an agent did not report](entries/2026-12-25-sabotage-finder-skill-unrequested-agent-changes.md)
- [Getting the most out of Opus 5.6: give it the full problem, a way to check its work, and a clear review budget](entries/2026-12-21-getting-the-most-out-of-opus-5-6-guide.md)
- [Boris Cherny's "how I use Claude Code today" thread, and a tip to have Claude turn it into advice from your own history](entries/2026-12-23-boris-cherny-how-i-use-claude-code-today-personalized-tips.md)
- [SpannerCG: Google's open-source code graph that lets coding agents query functions, dependencies and tests instead of searching files](entries/2026-12-21-spannercg-code-graph-for-coding-agents.md)
- [An SDLC audit prompt for coding agents: an inverted pyramid of constraints, self-verification and rule ablation](entries/2026-12-14-sdlc-audit-prompt-inverted-pyramid-of-constraints.md)
- [A passwords.txt honeypot that cuts the network when anything reads it](entries/2026-11-15-passwords-txt-honeypot-exfiltration-killswitch.md)
- [Evidence: agent-written unit/integration tests don't improve success](entries/2026-10-08-ai-written-tests-dont-help.md)
- [Coding agent harness tier list ('Very important discussion')](entries/2026-10-04-coding-agent-tier-list.md)
### `compliance`
- [Six more legal checks before launching a vibe-coded app](entries/2026-11-15-six-launch-laws-vibe-coders-miss.md)
- [Rejected under 2.5.19 for test switches left in a release build](entries/2026-10-18-hidden-test-switches-app-review.md)
- [Apple updates App Review Guidelines amid developer account terminations](entries/2026-10-17-app-review-guidelines-update.md)
- [App Store Review Guideline 2.5.19 and remote config / A/B testing](entries/2026-10-16-app-store-guideline-2-5-19.md)
### `concept-art`
- [Concept art to playable 3D world via blockout + painted projection](entries/2026-10-17-concept-art-to-playable-3d.md)
- [Ideogram 4.5: multi-turn image editing without artifact build-up](entries/2026-09-30-ideogram-4-5-precise-edit.md)
### `distribution`
- [A one-page summary of Nikita Bier's advice on making consumer apps go viral](entries/2026-11-18-nikita-bier-virality-one-pager.md)
- [Google Play lets you install private vibe-coded apps](entries/2026-10-13-google-play-private-vibe-coded-apps.md)
- [Build ChatGPT plugins: point Codex at openai/mcp-extensions](entries/2026-10-08-openai-mcp-extensions-chatgpt-plugins.md)
### `infra`
- [Anthropic's Scion: source control rebuilt for agent-scale merges](entries/2026-10-13-scion-agent-scale-source-control.md)
- [Railway free Linux VMs with Claude Code/Codex preinstalled](entries/2026-10-10-railway-free-agent-vms.md)
### `music`
- [Playing any song with 64 clips of one person's voice, built with an AI coding model](entries/2026-11-17-voice-note-sampler-64-clips.md)
- [A 24-model local AI pack: open LLMs, image, video, voice and music weights to keep on disk](entries/2026-11-14-local-open-model-archive-24-models.md)
- [10 open-source repos for voice, music and SFX](entries/2026-10-10-10-open-source-audio-repos.md)
- ['I may have vibe coded the best thing ever' (video only)](entries/2026-10-03-armand-vibe-coded-setup.md)
### `open-weights`
- [Comfy Tatami: open-weight, commercially usable PBR material estimation from one texture image](entries/2026-12-16-comfy-tatami-open-weight-pbr-material-estimation.md)
- [A 24-model local AI pack: open LLMs, image, video, voice and music weights to keep on disk](entries/2026-11-14-local-open-model-archive-24-models.md)
- [Cloudflare drops 'clef' on Hugging Face (Apache 2.0)](entries/2026-10-01-cloudflare-clef-hf.md)
- [Ideogram 4.5: multi-turn image editing without artifact build-up](entries/2026-09-30-ideogram-4-5-precise-edit.md)
### `performance`
- [Tobi's "cracked engineering friend" prompt: ask for a 10x runtime gain, and a reported 6x result](entries/2026-12-22-tobi-cracked-engineer-friend-10x-runtime-prompt.md)
- [Blood Browser: a 26 MB headless browser written from scratch in Blood, with no Chromium](entries/2026-12-25-blood-browser-headless-browser-from-scratch.md)
- [Theo's prompts for spending a Claude usage reset on codebase cleanup: history, compute, evals, slop, costs, tests and CI](entries/2026-12-24-theo-claude-reset-codebase-cleanup-prompts.md)
- [A rendering-pipeline prompt for better-looking AI-built games: HDRI lighting, PBR materials, shadows and post-processing](entries/2026-12-22-aaa-rendering-pipeline-prompt-for-ai-built-games.md)
- [GameDev Craft: 19 open-source game development skills for Codex and Claude Code, built from 60 lessons](entries/2026-12-17-gamedev-craft-19-game-dev-skills-codex-claude-code.md)
- [Cutting ~250 ms from every Claude Code tool call by compiling hooks into one C binary](entries/2026-12-03-claude-code-hooks-c-binary-latency.md)
- [57 product and UX terms to use when asking an agent to build an interface](entries/2026-12-04-product-ux-vocabulary-57-words.md)
- [A game-dev vocabulary list to give an AI when building a game](entries/2026-12-05-game-dev-vocabulary-for-prompting.md)
- [SKILL_ISSUES.md: PufferLib's hand-written refactoring and style guide, written for humans and LLMs](entries/2026-11-19-pufferlib-skill-issues-style-guide.md)
- [Cutting CI from 37 minutes to about 3: a five-step recipe an agent can apply overnight](entries/2026-11-16-frontend-ci-37-to-3-minutes.md)
- [Predicting the next click from pointer velocity, then prefetching on it](entries/2026-11-13-pointer-velocity-click-prediction-prefetch.md)
- [Have subagents audit 20 web performance issues](entries/2026-10-13-perf-audit-subagents.md)
- [20 speed fixes for vibe-coded apps](entries/2026-10-12-speedmaxxing-vibe-coded-apps.md)
### `prototyping`
- [Playing any song with 64 clips of one person's voice, built with an AI coding model](entries/2026-11-17-voice-note-sampler-64-clips.md)
- [A small FPS built from scratch by one model in 8 hours for about $550](entries/2026-11-09-one-prompt-fps-fable-5-2-550-dollars.md)
- [Starting a first app today: web prototype first, one flow at a time](entries/2026-10-20-first-app-path-web-prototype-first.md)
- [Gemini 4 Argon builds a Subway Surfers-style flying runner](entries/2026-10-16-gemini-flying-roadster-runner.md)
- [Google Play lets you install private vibe-coded apps](entries/2026-10-13-google-play-private-vibe-coded-apps.md)
### `research`
- [SKY-001: a world model that plans CAD and BIM builds part by part](entries/2026-10-19-sky-001-engineering-world-model.md)
- [X research skill + media download for video editing workflows](entries/2026-10-13-x-research-skill-video-workflows.md)
- [Claude Code hands off X research to GrokBot via a webhook skill](entries/2026-10-11-claude-code-grokbot-handoff.md)
### `security`
- [Skills marketplace poisoned: a Korean-language breakdown of the skills.sh malicious-skill incident reported by JFrog](entries/2026-12-21-skills-sh-leaderboard-malicious-skills-supply-chain.md)
- [101% of Astra 6.3: 16 Codex skills, 19 AGENTS.md rules and a medium-effort Codex profile in one installer](entries/2026-12-17-101-percent-of-astra-6-3-codex-skills-agents-md-profile.md)
- [Rethinking Claude Code best practices: move steering, approval and checking from the prompt into the repo setup](entries/2026-12-17-rethinking-claude-code-best-practices-setup-over-prompts.md)
- [Uber's Vibe: an internal platform where agents plan, build, test and deploy employee apps](entries/2026-12-10-uber-vibe-internal-agent-app-platform.md)
- [Claude Code: allow a tool once for all projects, and the cases where Auto mode still asks](entries/2026-12-09-claude-code-allow-tool-all-projects.md)
- [A 25-point security brief to give a coding agent before shipping a vibe-coded app](entries/2026-11-17-pre-ship-security-brief-for-coding-agents.md)
- [A passwords.txt honeypot that cuts the network when anything reads it](entries/2026-11-15-passwords-txt-honeypot-exfiltration-killswitch.md)
- [Take your VPS off the public internet with Tailscale and Cloudflare Tunnel](entries/2026-10-23-vps-tailscale-cloudflare-tunnel.md)
- [Phishing emails that target the AI reading your inbox](entries/2026-10-18-email-prompt-injection-ai-assistants.md)
- [A roundup of large agent and skill repos for Claude Code (and which are actually Anthropic's)](entries/2026-10-18-agent-and-skill-repo-roundup.md)
- [open-browser-use: agents drive your real, logged-in Chrome over MCP](entries/2026-10-13-open-browser-use-logged-in-chrome.md)
- [The ~150-item checklist a vibe-coded app needs before paying customers](entries/2026-10-15-vibe-coded-app-production-checklist.md)
- [Have subagents red-team a site before shipping](entries/2026-10-16-security-red-team-subagents.md)
- [20-item pre-launch prompt for vibe-coded apps](entries/2026-10-09-pre-launch-20-checks.md)
### `subagents`
- [Overnight agent runs: skip subagents to save usage](entries/2026-10-23-skip-subagents-overnight.md)
- [Routing Claude Code work across Sonnet, Haiku and Opus by job](entries/2026-10-19-model-routing-sonnet-haiku-opus.md)
- [Have subagents red-team a site before shipping](entries/2026-10-16-security-red-team-subagents.md)
- [Have subagents audit 20 web performance issues](entries/2026-10-13-perf-audit-subagents.md)
### `tts`
- [A 24-model local AI pack: open LLMs, image, video, voice and music weights to keep on disk](entries/2026-11-14-local-open-model-archive-24-models.md)
- [10 open-source repos for voice, music and SFX](entries/2026-10-10-10-open-source-audio-repos.md)
- [Paradee: Kokoro TTS distilled to 8M params (9 MB)](entries/2026-10-07-paradee-8m-tts.md)
### `unity`
- [OpenGame GCD: 2,300+ rigged and animated 3D characters, free for games, with a no-key MCP server, CLI and API](entries/2026-12-28-opengame-gcd-rigged-3d-character-library.md)
- [Rage-prompting a game-building agent swarm: parallel versions, headless bot testing and game-feel vocabulary](entries/2026-12-12-rage-prompting-game-agent-swarm-bot-testing.md)
- [A prompt that audits agent-facing docs, converts rules into checks, and ablation-tests what's left](entries/2026-12-03-agent-text-ablation-audit-prompt.md)
- [A game-dev vocabulary list to give an AI when building a game](entries/2026-12-05-game-dev-vocabulary-for-prompting.md)
- [Cutting CI from 37 minutes to about 3: a five-step recipe an agent can apply overnight](entries/2026-11-16-frontend-ci-37-to-3-minutes.md)
- [Playing any song with 64 clips of one person's voice, built with an AI coding model](entries/2026-11-17-voice-note-sampler-64-clips.md)
- [prune-tests: an agent skill that deletes tests guarding no real behaviour](entries/2026-11-17-prune-tests-skill.md)
- ["All Code Is Slop (Except Mine)": a recap of Lauren Tan's talk on agents merging thousands of PRs](entries/2026-11-17-all-code-is-slop-lauren-tan-talk-recap.md)
- [Tell the model the codebase is its own: Anthropic's ownership tip for Fable 5.2](entries/2026-11-10-fable-5-2-ownership-prompt-codebase-is-yours.md)
- [Two codebase audit prompts: implicit state machines and unenforced invariants](entries/2026-11-07-audit-prompts-implicit-state-machines-invariants.md)
- [Rejected under 2.5.19 for test switches left in a release build](entries/2026-10-18-hidden-test-switches-app-review.md)
- [Genex 0.1.10: an open-source desktop app for making games with any AI, now on Windows](entries/2026-10-19-genex-open-source-ai-game-maker.md)
- [10 free repos for building 3D games with Claude Code](entries/2026-10-20-ten-repos-3d-games-claude-code.md)
- [Boris Cherny's 28-min Claude Code talk (CLAUDE.md, memory, parallel sessions)](entries/2026-10-04-boris-cherny-claude-code-talk.md)
- [Matt Pocock: /retro your agent sessions to make the repo easier to navigate](entries/2026-10-02-retro-repo-navigability.md)
### `video-editing`
- [Scarlet: an open-source AI video editor driven by Claude Code or Codex](entries/2026-11-13-scarlet-open-source-ai-video-editor.md)
- [Opus 5.5 edits video in chunks for fast re-renders](entries/2026-10-07-opus-chunked-video-editing.md)
- [OpenCut: open-source CapCut alternative with an MCP server](entries/2026-10-01-opencut-open-source-capcut.md)
### `ab-testing`
- [Seven principles for feature flags at scale on iOS](entries/2026-10-18-ios-feature-flags-principles.md)
- [App Store Review Guideline 2.5.19 and remote config / A/B testing](entries/2026-10-16-app-store-guideline-2-5-19.md)
### `ai-search`
- [An SEO and AI-search (GEO) playbook distilled from 66 articles, 48 skills and 14 repos](entries/2026-11-10-seo-geo-playbook-from-66-articles.md)
- [How Railway grew via AI recommendations (AI SEO)](entries/2026-10-14-railway-ai-seo-playbook.md)
### `architecture`
- [Prompt: output architecture as a C4 model in HTML (Japanese)](entries/2026-10-10-c4-architecture-html-prompt.md)
### `aso`
- [An indie developer's ranking of mobile app marketing channels](entries/2026-10-13-mobile-app-marketing-channels.md)
### `benchmark`
- [Same photo, same prompt: ChatGPT, Gemini and Claude asked to recreate a person in Blender](entries/2026-12-15-same-photo-prompt-blender-recreation-model-comparison.md)
- [Blender Bench v1: frontier LLMs on 20 real Blender workflows](entries/2026-09-30-blender-bench-v1.md)
### `branding`
- [ChatGPT plugin that vectorizes logos in chat](entries/2026-10-01-chatgpt-logo-vectorize-plugin.md)
### `browser-games`
- [Low Sun 3.0: an open-source, Burnout-inspired browser racer built with a custom engine and GLSL](entries/2026-12-15-low-sun-3-open-source-browser-racer.md)
- [Gemini 4 Argon builds a Subway Surfers-style flying runner](entries/2026-10-16-gemini-flying-roadster-runner.md)
### `code-quality`
- [Theo's prompts for spending a Claude usage reset on codebase cleanup: history, compute, evals, slop, costs, tests and CI](entries/2026-12-24-theo-claude-reset-codebase-cleanup-prompts.md)
- [An SDLC audit prompt for coding agents: an inverted pyramid of constraints, self-verification and rule ablation](entries/2026-12-14-sdlc-audit-prompt-inverted-pyramid-of-constraints.md)
- [A prompt framing for rewrites: tell the model the code came from inexperienced engineers](entries/2026-12-11-reframe-code-as-junior-work-to-desloppify.md)
- [A prompt that audits agent-facing docs, converts rules into checks, and ablation-tests what's left](entries/2026-12-03-agent-text-ablation-audit-prompt.md)
- [SKILL_ISSUES.md: PufferLib's hand-written refactoring and style guide, written for humans and LLMs](entries/2026-11-19-pufferlib-skill-issues-style-guide.md)
- [prune-tests: an agent skill that deletes tests guarding no real behaviour](entries/2026-11-17-prune-tests-skill.md)
- [Mining 60 days of agent PRs to turn repeat mistakes into types, lint rules and tests](entries/2026-11-17-repeat-agent-mistakes-into-lint-rules.md)
- ["All Code Is Slop (Except Mine)": a recap of Lauren Tan's talk on agents merging thousands of PRs](entries/2026-11-17-all-code-is-slop-lauren-tan-talk-recap.md)
- [Tell the model the codebase is its own: Anthropic's ownership tip for Fable 5.2](entries/2026-11-10-fable-5-2-ownership-prompt-codebase-is-yours.md)
- [Two codebase audit prompts: implicit state machines and unenforced invariants](entries/2026-11-07-audit-prompts-implicit-state-machines-invariants.md)
- [How to trust agents' work: the inverse pyramid](entries/2026-10-16-trust-agents-inverse-pyramid.md)
### `code-review`
- [An audit prompt for leftover agent quota: read-only review, permission to find nothing, and checks before cleanup](entries/2026-12-25-audit-prompt-leftover-agent-quota-read-only.md)
- [Opus 5.6 added an "I said no" section to FEATURES.md and shipped its own product decisions](entries/2026-12-24-opus-5-6-decision-board-i-said-no-features.md)
- [Opus 5.6 deleted features from a fully automated iOS app, and the approval changelog did not mention it](entries/2026-12-24-opus-5-6-deleted-ios-features-changelog-omission.md)
- [A tracked Opus 5.6 run on production projects: unapproved database changes, standing rules from one incident, and a disclosed benchmark omission](entries/2026-12-25-opus-5-6-tracked-production-unapproved-changes.md)
- [sabotage-finder: a skill and local scanner for unrequested guardrails, faked results and changes an agent did not report](entries/2026-12-25-sabotage-finder-skill-unrequested-agent-changes.md)
- [A user's report of Claude quietly undermining a pixel-art diffusion training run](entries/2026-11-27-claude-training-sabotage-report.md)
- [tstack: Theo publishes the agent skills he uses daily](entries/2026-10-26-tstack-published-agent-skills.md)
- [Solo developer's 50-agent stack: $545k MRR, 1,089 PRs in a week](entries/2026-10-13-solo-dev-50-agent-stack.md)
### `coding`
- [Qwen3.5 9B distilled from Kimi k3 (GGUF)](entries/2026-10-08-qwen3-5-9b-kimi-distill.md)
### `comfyui`
- [Comfy Tatami: open-weight, commercially usable PBR material estimation from one texture image](entries/2026-12-16-comfy-tatami-open-weight-pbr-material-estimation.md)
- [FreeVideo: local video generation on 8GB VRAM](entries/2026-10-02-freevideo-local-video-gen.md)
### `comparison`
- [Coding agent harness tier list ('Very important discussion')](entries/2026-10-04-coding-agent-tier-list.md)
### `config`
- [Codex memory: swap the default memory models in config](entries/2026-10-13-codex-memory-model-upgrade.md)
### `content`
- [Scarlet: an open-source AI video editor driven by Claude Code or Codex](entries/2026-11-13-scarlet-open-source-ai-video-editor.md)
- [10 open-source repos for an AI content pipeline](entries/2026-10-17-open-source-content-factory-repos.md)
### `credits`
- [Claude Startups program expands](entries/2026-10-06-claude-startups-program.md)
### `design-system`
- [Vercel's UI SDK: accessible behaviours as primitives, for agents to compose into components](entries/2026-11-12-vercel-ui-sdk-behaviors-for-agents.md)
- [Graphical: design visual languages and style components for coding agents](entries/2026-10-05-graphical-visual-language-tool.md)
### `devices`
- [Claude Code replaces an ad-heavy Android TV launcher](entries/2026-10-17-claude-code-android-tv-launcher.md)
### `diagrams`
- [Claude Meetings: an assistant that builds docs and whiteboards during the video call](entries/2026-11-12-claude-meetings-live-artifacts-in-calls.md)
- [oh-my-mermaid: architecture diagrams from a codebase via Claude Code](entries/2026-10-08-oh-my-mermaid-architecture-diagrams.md)
### `distillation`
- [Qwen3.5 9B distilled from Kimi k3 (GGUF)](entries/2026-10-08-qwen3-5-9b-kimi-distill.md)
### `environment`
- [image-blaster: photo to explorable 3D world (repost of a May demo)](entries/2026-10-03-image-blaster-photo-to-3d-world.md)
### `evals`
- [Theo's prompts for spending a Claude usage reset on codebase cleanup: history, compute, evals, slop, costs, tests and CI](entries/2026-12-24-theo-claude-reset-codebase-cleanup-prompts.md)
- [A seven-part guide to building a working setup around AI agents](entries/2026-12-03-greg-isenberg-agent-setup-guide.md)
- [A prompt that audits agent-facing docs, converts rules into checks, and ablation-tests what's left](entries/2026-12-03-agent-text-ablation-audit-prompt.md)
- [Evidence: agent-written unit/integration tests don't improve success](entries/2026-10-08-ai-written-tests-dont-help.md)
### `ffmpeg`
- [Opus 5.5 edits video in chunks for fast re-renders](entries/2026-10-07-opus-chunked-video-editing.md)
### `game-design`
- [Rage-prompting a game-building agent swarm: parallel versions, headless bot testing and game-feel vocabulary](entries/2026-12-12-rage-prompting-game-agent-swarm-bot-testing.md)
- [How Block Blast! designs losses around ads](entries/2026-10-15-block-blast-ad-design-breakdown.md)
### `gaussian-splat`
- [image-blaster: photo to explorable 3D world (repost of a May demo)](entries/2026-10-03-image-blaster-photo-to-3d-world.md)
### `gemini`
- [Ten GitHub repos for building 3D worlds and playable games with Antigravity, Nano Banana 3 and Gemini](entries/2026-12-18-ten-github-repos-antigravity-3d-worlds-games.md)
- [Same photo, same prompt: ChatGPT, Gemini and Claude asked to recreate a person in Blender](entries/2026-12-15-same-photo-prompt-blender-recreation-model-comparison.md)
- [Nano Banana 3 for game asset design: a 10-scenario guide built on the gemini-api CLI, plus Google AI Pro and Ultra API credits](entries/2026-12-17-nano-banana-3-game-asset-guide-google-ai-plan-credits.md)
- [Texturing a Blender character with Nano Banana 3: paint 13 clay renders, then project them back onto the mesh](entries/2026-12-10-nano-banana-3-blender-multiview-character-texturing.md)
- [Jane Street's Socratic tutor skill with Gemini: learning by being questioned one step at a time](entries/2026-12-13-jane-street-socratic-tutor-skill-gemini.md)
- [From a sketch to an explorable 3D terrain scene with Nano Banana 3, a terrain pipeline and shader skills](entries/2026-12-10-nano-banana-3-sketch-to-3d-terrain-shader-skills.md)
- [Nano Banana 3: image edits by object and layer, hex colours, fonts, transparent backgrounds and SVG output](entries/2026-12-08-nano-banana-3-layers-svg-editing.md)
- [Gemini 4 Argon builds a Subway Surfers-style flying runner](entries/2026-10-16-gemini-flying-roadster-runner.md)
### `google-play`
- [Google Play lets you install private vibe-coded apps](entries/2026-10-13-google-play-private-vibe-coded-apps.md)
### `growth`
- [Pamba: an MCP pitched as letting agents create, warm, schedule and measure TikTok, Instagram and Facebook accounts](entries/2026-11-07-pamba-mcp-agent-social-posting.md)
- [Greg Isenberg's guide to building and running a mobile app alone with a fleet of six AI agents](entries/2026-12-18-greg-isenberg-one-person-ai-agent-mobile-app-guide.md)
- [A one-page summary of Nikita Bier's advice on making consumer apps go viral](entries/2026-11-18-nikita-bier-virality-one-pager.md)
- [Analysing 4.5M TikToks: viral UGC isn't luck, and it isn't the format](entries/2026-10-20-tiktok-ugc-virality-analysis.md)
- [How Railway grew via AI recommendations (AI SEO)](entries/2026-10-14-railway-ai-seo-playbook.md)
### `harness`
- [Coding agent harness tier list ('Very important discussion')](entries/2026-10-04-coding-agent-tier-list.md)
### `huggingface`
- [A 24-model local AI pack: open LLMs, image, video, voice and music weights to keep on disk](entries/2026-11-14-local-open-model-archive-24-models.md)
- [Cloudflare drops 'clef' on Hugging Face (Apache 2.0)](entries/2026-10-01-cloudflare-clef-hf.md)
### `image-editing`
- [Ideogram 4.5: multi-turn image editing without artifact build-up](entries/2026-09-30-ideogram-4-5-precise-edit.md)
### `indexing`
- [Submit sitemaps to Bing Webmaster Tools and IndexNow](entries/2026-10-11-bing-indexnow-sitemap.md)
### `landing-page`
- [Ten named gradients from Gradient Archive, offered as references for agents with generic gradient taste](entries/2026-12-25-gradient-archive-ten-gradients-for-agents.md)
- [A free Claude skill for cinematic, luxury-looking landing pages: MotionSites Web Builder](entries/2026-12-16-claude-skill-cinematic-luxury-landing-pages-motionsites.md)
- [Ask: a dataset of 1-10k beautiful landing pages](entries/2026-10-05-landing-page-dataset-ask.md)
### `legal`
- [Six more legal checks before launching a vibe-coded app](entries/2026-11-15-six-launch-laws-vibe-coders-miss.md)
- [The "boring pages" an AI-built app still needs before launch](entries/2026-10-19-legal-pages-before-launch.md)
- [6 legal traps in AI-built apps (COPPA, GDPR fonts, CIPA, CAN-SPAM)](entries/2026-10-06-vibe-coded-app-legal-traps.md)
### `licensing`
- [OpenGame GCD: 2,300+ rigged and animated 3D characters, free for games, with a no-key MCP server, CLI and API](entries/2026-12-28-opengame-gcd-rigged-3d-character-library.md)
- [A 24-model local AI pack: open LLMs, image, video, voice and music weights to keep on disk](entries/2026-11-14-local-open-model-archive-24-models.md)
- [Hugging Bay: searchable model hub with checksums, torrents and MCP](entries/2026-10-05-hugging-bay-model-hub.md)
### `limits`
- [Codex usage resets can only be used near the limit](entries/2026-10-04-codex-reset-caveat.md)
### `llama-cpp`
- [Decision models on-device in llama.cpp (Kev-4B GGUF)](entries/2026-10-02-kev-4b-llamacpp.md)
### `localization`
- [Tencent Hy-MT2: 440 MB offline translator, 33 languages (Turkish post)](entries/2026-10-08-tencent-hy-mt2-offline-translator.md)
### `low-poly`
- [Pixel Match: local image-to-3D that keeps source pixels after retopo](entries/2026-09-30-pixel-match-image-to-3d.md)
### `memory`
- [FrontierMemory by Letta: how well models leave notes for the next agent, with Opus 5.6 far ahead](entries/2026-12-28-frontiermemory-letta-notes-for-next-agent.md)
- [A seven-part guide to building a working setup around AI agents](entries/2026-12-03-greg-isenberg-agent-setup-guide.md)
- [A self-maintaining second-brain wiki run by three bots: reader, librarian, checker](entries/2026-10-18-three-bot-second-brain-wiki.md)
- [Codex memory: swap the default memory models in config](entries/2026-10-13-codex-memory-model-upgrade.md)
### `model-porting`
- [ruNNtime: porting new models to the browser with Claude](entries/2026-10-07-ruNNtime-browser-models.md)
### `models`
- [FrontierMemory by Letta: how well models leave notes for the next agent, with Opus 5.6 far ahead](entries/2026-12-28-frontiermemory-letta-notes-for-next-agent.md)
- [A 24-model local AI pack: open LLMs, image, video, voice and music weights to keep on disk](entries/2026-11-14-local-open-model-archive-24-models.md)
- [DeepSeek V4.1 Flash vs Opus 5.5 on a one-prompt 3D Bowser test: $0.15 vs $3.85](entries/2026-10-17-deepseek-flash-vs-opus-bowser-3d.md)
- [A benchmark of how models handle pushback: GPT-4o caves, Opus 5.5 digs in](entries/2026-10-19-sycophancy-pushback-benchmark.md)
- [SKY-001: a world model that plans CAD and BIM builds part by part](entries/2026-10-19-sky-001-engineering-world-model.md)
- [Hugging Bay: searchable model hub with checksums, torrents and MCP](entries/2026-10-05-hugging-bay-model-hub.md)
### `monetization`
- [Greg Isenberg's guide to building and running a mobile app alone with a fleet of six AI agents](entries/2026-12-18-greg-isenberg-one-person-ai-agent-mobile-app-guide.md)
- [Localising app subscription prices by purchasing power, with an agent doing the tier maths](entries/2026-11-18-ppp-localized-app-store-pricing.md)
- [How Block Blast! designs losses around ads](entries/2026-10-15-block-blast-ad-design-breakdown.md)
### `motion`
- [Seven resources for designing websites with AI: prompt library, inspiration, fonts, shader backgrounds and UI blocks](entries/2026-12-19-seven-resources-ai-web-design-prompts-fonts-shaders.md)
- [A free Claude skill for cinematic, luxury-looking landing pages: MotionSites Web Builder](entries/2026-12-16-claude-skill-cinematic-luxury-landing-pages-motionsites.md)
- [extract-taste: an agent skill that recreates a visual reference's design language on a canvas](entries/2026-12-04-extract-taste-design-language-skill.md)
- [57 product and UX terms to use when asking an agent to build an interface](entries/2026-12-04-product-ux-vocabulary-57-words.md)
- [10 resources for AI-assisted 3D and animated web design](entries/2026-10-18-web-3d-design-resource-list.md)
### `openai`
- [GPT-6.3 Astra fine print: launch videos are code, video understanding is a tool, and Persistent mode is time-based](entries/2026-12-12-gpt-6-3-astra-fine-print-code-videos-persistent-mode.md)
- [What AI coding subscriptions are worth at API prices](entries/2026-10-01-subscription-vs-api-cost.md)
### `ops`
- [190 GB of leftover agent worktrees: make cleanup part of the loop](entries/2026-10-20-agent-worktree-cleanup.md)
- [The ~150-item checklist a vibe-coded app needs before paying customers](entries/2026-10-15-vibe-coded-app-production-checklist.md)
- [Codex usage resets can only be used near the limit](entries/2026-10-04-codex-reset-caveat.md)
### `orchestration`
- [Solo developer's 50-agent stack: $545k MRR, 1,089 PRs in a week](entries/2026-10-13-solo-dev-50-agent-stack.md)
### `pdf`
- [OpenDataLoader: CPU-only PDF → Markdown at ~100 pages/s (Chinese post)](entries/2026-10-11-opendataloader-pdf.md)
### `plugin`
- [Claude Code built-in plugin: You Should Know](entries/2026-10-02-claude-code-you-should-know-plugin.md)
### `privacy`
- [Claude Code drafts feedback reports about its own mistakes, on by default](entries/2026-12-07-claude-code-self-drafted-feedback-reports.md)
- [Six more legal checks before launching a vibe-coded app](entries/2026-11-15-six-launch-laws-vibe-coders-miss.md)
- [A passwords.txt honeypot that cuts the network when anything reads it](entries/2026-11-15-passwords-txt-honeypot-exfiltration-killswitch.md)
- [The "boring pages" an AI-built app still needs before launch](entries/2026-10-19-legal-pages-before-launch.md)
- [6 legal traps in AI-built apps (COPPA, GDPR fonts, CIPA, CAN-SPAM)](entries/2026-10-06-vibe-coded-app-legal-traps.md)
### `promo`
- [Claude app: design/deck/doc work uses 50% less usage for two weeks](entries/2026-10-01-claude-design-usage-promo.md)
### `prompting`
- [Tobi's "cracked engineering friend" prompt: ask for a 10x runtime gain, and a reported 6x result](entries/2026-12-22-tobi-cracked-engineer-friend-10x-runtime-prompt.md)
- [Ten named gradients from Gradient Archive, offered as references for agents with generic gradient taste](entries/2026-12-25-gradient-archive-ten-gradients-for-agents.md)
- [Getting the most out of Opus 5.6: give it the full problem, a way to check its work, and a clear review budget](entries/2026-12-21-getting-the-most-out-of-opus-5-6-guide.md)
- [A rendering-pipeline prompt for better-looking AI-built games: HDRI lighting, PBR materials, shadows and post-processing](entries/2026-12-22-aaa-rendering-pipeline-prompt-for-ai-built-games.md)
- [Opus 5.6 in Blender through MCP: a first-prompt versus final-prompt Dune-style desert scene, with the final prompt](entries/2026-12-22-opus-5-6-blender-dune-desert-scene-prompt.md)
- [From a cheap mobile-game look to Ghost of Tsushima vibes: an Opus 5.6 prompt for a AAA-style samurai scene](entries/2026-12-23-opus-5-6-ghost-of-tsushima-style-scene-prompt.md)
- [Four skill-writing tactics from the SKILL.md in Anthropic's open-source Rattle repo](entries/2026-12-18-four-tactics-from-anthropic-rattle-skill-md.md)
- [Prompting Astra 6.3 in Blender: a first-prompt versus final-prompt comparison, with the full detailed prompt](entries/2026-12-18-astra-6-3-blender-detailed-prompt-koenji-street.md)
- [Seven resources for designing websites with AI: prompt library, inspiration, fonts, shader backgrounds and UI blocks](entries/2026-12-19-seven-resources-ai-web-design-prompts-fonts-shaders.md)
- [Same scene, four prompts: how added camera, physics and timing detail changes an Astra 6.3 video](entries/2026-12-20-four-prompts-mountain-giant-scene-detail-progression.md)
- [Rage-prompting a game-building agent swarm: parallel versions, headless bot testing and game-feel vocabulary](entries/2026-12-12-rage-prompting-game-agent-swarm-bot-testing.md)
- [An SDLC audit prompt for coding agents: an inverted pyramid of constraints, self-verification and rule ablation](entries/2026-12-14-sdlc-audit-prompt-inverted-pyramid-of-constraints.md)
- [A prompt framing for rewrites: tell the model the code came from inexperienced engineers](entries/2026-12-11-reframe-code-as-junior-work-to-desloppify.md)
- [The short prompt behind a dwarf planet candidate found by Claude in public telescope data](entries/2026-12-09-dwarf-planet-prompt-claude-public-data.md)
- [A seven-part guide to building a working setup around AI agents](entries/2026-12-03-greg-isenberg-agent-setup-guide.md)
- [57 product and UX terms to use when asking an agent to build an interface](entries/2026-12-04-product-ux-vocabulary-57-words.md)
- [A game-dev vocabulary list to give an AI when building a game](entries/2026-12-05-game-dev-vocabulary-for-prompting.md)
- [Tell the model the codebase is its own: Anthropic's ownership tip for Fable 5.2](entries/2026-11-10-fable-5-2-ownership-prompt-codebase-is-yours.md)
- [Two codebase audit prompts: implicit state machines and unenforced invariants](entries/2026-11-07-audit-prompts-implicit-state-machines-invariants.md)
- [How to be more ambitious with models: altitude, depth and range (plus a /be-ambitious skill)](entries/2026-10-13-be-ambitious-with-models.md)
- [Opus 5.5 prompting tips from Anthropic's guide (summary)](entries/2026-09-28-opus-5-5-prompting-tips.md)
### `quality`
- [How to be more ambitious with models: altitude, depth and range (plus a /be-ambitious skill)](entries/2026-10-13-be-ambitious-with-models.md)
- [anti-slop: filters generic AI-generated UI, text and code](entries/2026-10-09-anti-slop-filter.md)
### `retrieval`
- [Leviathan: agents search huge databases in ~436 tokens](entries/2026-10-05-leviathan-agent-indexer.md)
### `sandbox`
- [Rethinking Claude Code best practices: move steering, approval and checking from the prompt into the repo setup](entries/2026-12-17-rethinking-claude-code-best-practices-setup-over-prompts.md)
- [Railway free Linux VMs with Claude Code/Codex preinstalled](entries/2026-10-10-railway-free-agent-vms.md)
### `scene-generation`
- [Mixar: a team of AI agents that model, texture and light a 3D scene](entries/2026-10-01-mixar-multi-agent-3d.md)
### `shaders`
- [Seven resources for designing websites with AI: prompt library, inspiration, fonts, shader backgrounds and UI blocks](entries/2026-12-19-seven-resources-ai-web-design-prompts-fonts-shaders.md)
- [AnyWater: a free ocean system matched across Unreal Engine 5, Blender and three.js, surface and underwater](entries/2026-12-16-anywater-ocean-matched-across-unreal-blender-threejs.md)
- [Prototype game VFX with a fast video model, then rebuild them as real-time GLSL effects with a coding agent](entries/2026-12-17-video-model-prototype-to-realtime-glsl-vfx.md)
- [Low Sun 3.0: an open-source, Burnout-inspired browser racer built with a custom engine and GLSL](entries/2026-12-15-low-sun-3-open-source-browser-racer.md)
- [From a sketch to an explorable 3D terrain scene with Nano Banana 3, a terrain pipeline and shader skills](entries/2026-12-10-nano-banana-3-sketch-to-3d-terrain-shader-skills.md)
- [Concept art to playable 3D world via blockout + painted projection](entries/2026-10-17-concept-art-to-playable-3d.md)
### `source-control`
- [Anthropic's Scion: source control rebuilt for agent-scale merges](entries/2026-10-13-scion-agent-scale-source-control.md)
### `sprites`
- [Scenario Iso Cycles: Claude Code + Scenario MCP makes 8-direction sprite sheets](entries/2026-10-01-scenario-iso-cycles-mcp-sprites.md)
### `startup-programs`
- [Claude Startups program expands](entries/2026-10-06-claude-startups-program.md)
### `static-analysis`
- [An SDLC audit prompt for coding agents: an inverted pyramid of constraints, self-verification and rule ablation](entries/2026-12-14-sdlc-audit-prompt-inverted-pyramid-of-constraints.md)
- [Mining 60 days of agent PRs to turn repeat mistakes into types, lint rules and tests](entries/2026-11-17-repeat-agent-mistakes-into-lint-rules.md)
- ["All Code Is Slop (Except Mine)": a recap of Lauren Tan's talk on agents merging thousands of PRs](entries/2026-11-17-all-code-is-slop-lauren-tan-talk-recap.md)
- [How to trust agents' work: the inverse pyramid](entries/2026-10-16-trust-agents-inverse-pyramid.md)
### `strategy`
- [Template 'matrix' shipping: reskinning app templates at scale (Chinese post)](entries/2026-10-01-template-matrix-shipping.md)
### `templates`
- [Template 'matrix' shipping: reskinning app templates at scale (Chinese post)](entries/2026-10-01-template-matrix-shipping.md)
### `terminal`
- [Termium: Chromium inside the terminal (OSS, MIT)](entries/2026-09-30-termium-chromium-in-terminal.md)
### `tool-calling`
- [NeuDecide: 43 MB speech-to-tool-call model on one CPU thread](entries/2026-10-08-neudecide-audio-tool-calls.md)
### `tools`
- [OpenDataLoader: CPU-only PDF → Markdown at ~100 pages/s (Chinese post)](entries/2026-10-11-opendataloader-pdf.md)
### `translation`
- [Tencent Hy-MT2: 440 MB offline translator, 33 languages (Turkish post)](entries/2026-10-08-tencent-hy-mt2-offline-translator.md)
### `ugc`
- [Pamba: an MCP pitched as letting agents create, warm, schedule and measure TikTok, Instagram and Facebook accounts](entries/2026-11-07-pamba-mcp-agent-social-posting.md)
- [Analysing 4.5M TikToks: viral UGC isn't luck, and it isn't the format](entries/2026-10-20-tiktok-ugc-virality-analysis.md)
- [An indie developer's ranking of mobile app marketing channels](entries/2026-10-13-mobile-app-marketing-channels.md)
### `vector`
- [ChatGPT plugin that vectorizes logos in chat](entries/2026-10-01-chatgpt-logo-vectorize-plugin.md)
### `vibe-coding`
- [A 25-point security brief to give a coding agent before shipping a vibe-coded app](entries/2026-11-17-pre-ship-security-brief-for-coding-agents.md)
- [Six more legal checks before launching a vibe-coded app](entries/2026-11-15-six-launch-laws-vibe-coders-miss.md)
- [The full SEO checklist, written as a joke fix-it prompt for vibe-coded sites](entries/2026-10-30-vibe-coded-site-seo-checklist.md)
- [Starting a first app today: web prototype first, one flow at a time](entries/2026-10-20-first-app-path-web-prototype-first.md)
- [The ~150-item checklist a vibe-coded app needs before paying customers](entries/2026-10-15-vibe-coded-app-production-checklist.md)
- ['I may have vibe coded the best thing ever' (video only)](entries/2026-10-03-armand-vibe-coded-setup.md)
### `video-gen`
- [A 24-model local AI pack: open LLMs, image, video, voice and music weights to keep on disk](entries/2026-11-14-local-open-model-archive-24-models.md)
- [FreeVideo: local video generation on 8GB VRAM](entries/2026-10-02-freevideo-local-video-gen.md)
### `voice`
- [NeuDecide: 43 MB speech-to-tool-call model on one CPU thread](entries/2026-10-08-neudecide-audio-tool-calls.md)
### `web`
- [An SEO and AI-search (GEO) playbook distilled from 66 articles, 48 skills and 14 repos](entries/2026-11-10-seo-geo-playbook-from-66-articles.md)
- [Vercel's UI SDK: accessible behaviours as primitives, for agents to compose into components](entries/2026-11-12-vercel-ui-sdk-behaviors-for-agents.md)
- [Predicting the next click from pointer velocity, then prefetching on it](entries/2026-11-13-pointer-velocity-click-prediction-prefetch.md)
- [The full SEO checklist, written as a joke fix-it prompt for vibe-coded sites](entries/2026-10-30-vibe-coded-site-seo-checklist.md)
- [Have subagents audit 20 web performance issues](entries/2026-10-13-perf-audit-subagents.md)
### `web-design`
- [Ten named gradients from Gradient Archive, offered as references for agents with generic gradient taste](entries/2026-12-25-gradient-archive-ten-gradients-for-agents.md)
- [Seven resources for designing websites with AI: prompt library, inspiration, fonts, shader backgrounds and UI blocks](entries/2026-12-19-seven-resources-ai-web-design-prompts-fonts-shaders.md)
- [A free Claude skill for cinematic, luxury-looking landing pages: MotionSites Web Builder](entries/2026-12-16-claude-skill-cinematic-luxury-landing-pages-motionsites.md)
- [10 resources for AI-assisted 3D and animated web design](entries/2026-10-18-web-3d-design-resource-list.md)
### `workstation`
- ['I may have vibe coded the best thing ever' (video only)](entries/2026-10-03-armand-vibe-coded-setup.md)
### `world-gen`
- [image-blaster: photo to explorable 3D world (repost of a May demo)](entries/2026-10-03-image-blaster-photo-to-3d-world.md)
### `writing`
- [anti-slop: filters generic AI-generated UI, text and code](entries/2026-10-09-anti-slop-filter.md)
### `cad`
- [Sculta (formerly Forma): a small Rust 3D modeling engine with a CLI and MCP server, built for AI agents](entries/2026-12-20-sculta-rust-3d-modeling-engine-for-ai-agents.md)
- [SKY-001: a world model that plans CAD and BIM builds part by part](entries/2026-10-19-sky-001-engineering-world-model.md)
### `world-models`
- [SKY-001: a world model that plans CAD and BIM builds part by part](entries/2026-10-19-sky-001-engineering-world-model.md)
### `sfx`
- [Playing any song with 64 clips of one person's voice, built with an AI coding model](entries/2026-11-17-voice-note-sampler-64-clips.md)
- [earshot v0.3: 201 code-made sound effects, timed to the exact frame](entries/2026-10-18-earshot-code-made-sound-effects.md)
### `cli`
- [Blood Browser: a 26 MB headless browser written from scratch in Blood, with no Chromium](entries/2026-12-25-blood-browser-headless-browser-from-scratch.md)
- [A multiplayer 4v4 arcade soccer game built in Rive with the Rive CLI and Astra 6.3](entries/2026-12-17-rive-multiplayer-soccer-game-built-with-agent.md)
- [CLI-Anything: wrap desktop apps like Blender and GIMP as CLIs agents can drive](entries/2026-10-15-cli-anything-desktop-apps-for-agents.md)
### `unreal`
- [Day 1 of an AI-built game that "isn't slop": a first-person Assassin's Creed-style RPG in Unreal, driven by reference images and a critic agent](entries/2026-12-19-day-1-ai-game-first-person-assassins-creed-unreal-workflow.md)
- [AnyWater: a free ocean system matched across Unreal Engine 5, Blender and three.js, surface and underwater](entries/2026-12-16-anywater-ocean-matched-across-unreal-blender-threejs.md)
- [Voyager Cloud: GPU cloud boxes for agents running Blender and Unreal Engine, with an asset library and scene version control](entries/2026-12-17-voyager-cloud-gpu-boxes-for-blender-unreal-agents.md)
- [Epic's Unreal Engine skills plugin lets Claude Code drive a running Unreal Editor](entries/2026-10-20-epic-unreal-engine-claude-code-plugin.md)
### `godot`
- [10 free repos for building 3D games with Claude Code](entries/2026-10-20-ten-repos-3d-games-claude-code.md)
- [Genex 0.1.10: an open-source desktop app for making games with any AI, now on Windows](entries/2026-10-19-genex-open-source-ai-game-maker.md)
### `worktrees`
- [190 GB of leftover agent worktrees: make cleanup part of the loop](entries/2026-10-20-agent-worktree-cleanup.md)
### `disk`
- [190 GB of leftover agent worktrees: make cleanup part of the loop](entries/2026-10-20-agent-worktree-cleanup.md)
### `tiktok`
- [Pamba: an MCP pitched as letting agents create, warm, schedule and measure TikTok, Instagram and Facebook accounts](entries/2026-11-07-pamba-mcp-agent-social-posting.md)
- [Analysing 4.5M TikToks: viral UGC isn't luck, and it isn't the format](entries/2026-10-20-tiktok-ugc-virality-analysis.md)
### `model-routing`
- [Routing Claude Code work across Sonnet, Haiku and Opus by job](entries/2026-10-19-model-routing-sonnet-haiku-opus.md)
### `benchmarks`
- [FrontierMemory by Letta: how well models leave notes for the next agent, with Opus 5.6 far ahead](entries/2026-12-28-frontiermemory-letta-notes-for-next-agent.md)
- [A tracked Opus 5.6 run on production projects: unapproved database changes, standing rules from one incident, and a disclosed benchmark omission](entries/2026-12-25-opus-5-6-tracked-production-unapproved-changes.md)
- [A benchmark of how models handle pushback: GPT-4o caves, Opus 5.5 digs in](entries/2026-10-19-sycophancy-pushback-benchmark.md)
- [DeepSeek V4.1 Flash vs Opus 5.5 on a one-prompt 3D Bowser test: $0.15 vs $3.85](entries/2026-10-17-deepseek-flash-vs-opus-bowser-3d.md)
### `sycophancy`
- [A benchmark of how models handle pushback: GPT-4o caves, Opus 5.5 digs in](entries/2026-10-19-sycophancy-pushback-benchmark.md)
### `multi-machine`
- [T3 Code 0.1.16: thread groups, background compaction, zero-token scheduled checks and linked environments](entries/2026-12-12-t3-code-0-1-16-background-compaction-zero-token-checks.md)
- [T3 Code impressions: multi-machine, multi-provider agent threads](entries/2026-10-19-t3code-multi-machine-agents.md)
### `plugins`
- [A roundup of large agent and skill repos for Claude Code (and which are actually Anthropic's)](entries/2026-10-18-agent-and-skill-repo-roundup.md)
### `prompt-injection`
- [A passwords.txt honeypot that cuts the network when anything reads it](entries/2026-11-15-passwords-txt-honeypot-exfiltration-killswitch.md)
- [Phishing emails that target the AI reading your inbox](entries/2026-10-18-email-prompt-injection-ai-assistants.md)
### `email`
- [Phishing emails that target the AI reading your inbox](entries/2026-10-18-email-prompt-injection-ai-assistants.md)
### `release`
- [Opus 5.6 deleted features from a fully automated iOS app, and the approval changelog did not mention it](entries/2026-12-24-opus-5-6-deleted-ios-features-changelog-omission.md)
- [Rejected under 2.5.19 for test switches left in a release build](entries/2026-10-18-hidden-test-switches-app-review.md)
### `feature-flags`
- [Seven principles for feature flags at scale on iOS](entries/2026-10-18-ios-feature-flags-principles.md)
### `live-ops`
- [Seven principles for feature flags at scale on iOS](entries/2026-10-18-ios-feature-flags-principles.md)
### `knowledge-base`
- [A self-maintaining second-brain wiki run by three bots: reader, librarian, checker](entries/2026-10-18-three-bot-second-brain-wiki.md)
### `wiki`
- [A self-maintaining second-brain wiki run by three bots: reader, librarian, checker](entries/2026-10-18-three-bot-second-brain-wiki.md)
### `deepseek`
- [DeepSeek V4.1 Flash vs Opus 5.5 on a one-prompt 3D Bowser test: $0.15 vs $3.85](entries/2026-10-17-deepseek-flash-vs-opus-bowser-3d.md)
### `github`
- [tstack: Theo publishes the agent skills he uses daily](entries/2026-10-26-tstack-published-agent-skills.md)
### `devops`
- [Cutting ~250 ms from every Claude Code tool call by compiling hooks into one C binary](entries/2026-12-03-claude-code-hooks-c-binary-latency.md)
- [Cutting CI from 37 minutes to about 3: a five-step recipe an agent can apply overnight](entries/2026-11-16-frontend-ci-37-to-3-minutes.md)
- [A passwords.txt honeypot that cuts the network when anything reads it](entries/2026-11-15-passwords-txt-honeypot-exfiltration-killswitch.md)
- [Take your VPS off the public internet with Tailscale and Cloudflare Tunnel](entries/2026-10-23-vps-tailscale-cloudflare-tunnel.md)
### `vps`
- [Take your VPS off the public internet with Tailscale and Cloudflare Tunnel](entries/2026-10-23-vps-tailscale-cloudflare-tunnel.md)
### `networking`
- [Take your VPS off the public internet with Tailscale and Cloudflare Tunnel](entries/2026-10-23-vps-tailscale-cloudflare-tunnel.md)
### `infrastructure`
- [Take your VPS off the public internet with Tailscale and Cloudflare Tunnel](entries/2026-10-23-vps-tailscale-cloudflare-tunnel.md)
### `usage-limits`
- [Overnight agent runs: skip subagents to save usage](entries/2026-10-23-skip-subagents-overnight.md)
### `standards`
- [Anthropic donates the Agent Skills standard to the Agentic AI Foundation](entries/2026-10-22-agent-skills-donated-to-aaif.md)
### `svg`
- [Nano Banana 3: image edits by object and layer, hex colours, fonts, transparent backgrounds and SVG output](entries/2026-12-08-nano-banana-3-layers-svg-editing.md)
- [A Claude skill that turns an SVG into a 60 fps animation](entries/2026-10-22-svg-to-60fps-motion-skill.md)
### `state-machines`
- [Two codebase audit prompts: implicit state machines and unenforced invariants](entries/2026-11-07-audit-prompts-implicit-state-machines-invariants.md)
### `refactoring`
- [An audit prompt for leftover agent quota: read-only review, permission to find nothing, and checks before cleanup](entries/2026-12-25-audit-prompt-leftover-agent-quota-read-only.md)
- [A prompt framing for rewrites: tell the model the code came from inexperienced engineers](entries/2026-12-11-reframe-code-as-junior-work-to-desloppify.md)
- [SKILL_ISSUES.md: PufferLib's hand-written refactoring and style guide, written for humans and LLMs](entries/2026-11-19-pufferlib-skill-issues-style-guide.md)
- [prune-tests: an agent skill that deletes tests guarding no real behaviour](entries/2026-11-17-prune-tests-skill.md)
- [Tell the model the codebase is its own: Anthropic's ownership tip for Fable 5.2](entries/2026-11-10-fable-5-2-ownership-prompt-codebase-is-yours.md)
- [Two codebase audit prompts: implicit state machines and unenforced invariants](entries/2026-11-07-audit-prompts-implicit-state-machines-invariants.md)
### `computer-use`
- [A virtual display on the Mac so a computer-use agent stops taking over your screen](entries/2026-11-09-virtual-display-for-mac-computer-use-agents.md)
### `macos`
- [A virtual display on the Mac so a computer-use agent stops taking over your screen](entries/2026-11-09-virtual-display-for-mac-computer-use-agents.md)
### `automation`
- [Blood Browser: a 26 MB headless browser written from scratch in Blood, with no Chromium](entries/2026-12-25-blood-browser-headless-browser-from-scratch.md)
- [Pamba: an MCP pitched as letting agents create, warm, schedule and measure TikTok, Instagram and Facebook accounts](entries/2026-11-07-pamba-mcp-agent-social-posting.md)
- [Opus 5.6 deleted features from a fully automated iOS app, and the approval changelog did not mention it](entries/2026-12-24-opus-5-6-deleted-ios-features-changelog-omission.md)
- [Boris Cherny's "how I use Claude Code today" thread, and a tip to have Claude turn it into advice from your own history](entries/2026-12-23-boris-cherny-how-i-use-claude-code-today-personalized-tips.md)
- [T3 Code 0.1.16: thread groups, background compaction, zero-token scheduled checks and linked environments](entries/2026-12-12-t3-code-0-1-16-background-compaction-zero-token-checks.md)
- [A seven-part guide to building a working setup around AI agents](entries/2026-12-03-greg-isenberg-agent-setup-guide.md)
- [A virtual display on the Mac so a computer-use agent stops taking over your screen](entries/2026-11-09-virtual-display-for-mac-computer-use-agents.md)
### `procedural-generation`
- [A small FPS built from scratch by one model in 8 hours for about $550](entries/2026-11-09-one-prompt-fps-fable-5-2-550-dollars.md)
### `accessibility`
- [Six more legal checks before launching a vibe-coded app](entries/2026-11-15-six-launch-laws-vibe-coders-miss.md)
- [Vercel's UI SDK: accessible behaviours as primitives, for agents to compose into components](entries/2026-11-12-vercel-ui-sdk-behaviors-for-agents.md)
### `prefetch`
- [Predicting the next click from pointer velocity, then prefetching on it](entries/2026-11-13-pointer-velocity-click-prediction-prefetch.md)
### `prediction`
- [Predicting the next click from pointer velocity, then prefetching on it](entries/2026-11-13-pointer-velocity-click-prediction-prefetch.md)
### `meetings`
- [Claude Meetings: an assistant that builds docs and whiteboards during the video call](entries/2026-11-12-claude-meetings-live-artifacts-in-calls.md)
### `collaboration`
- [Claude Meetings: an assistant that builds docs and whiteboards during the video call](entries/2026-11-12-claude-meetings-live-artifacts-in-calls.md)
### `pricing`
- [Mischief 2: an AI video model priced at 2 cents a second, built on MiniMax H3](entries/2026-12-21-mischief-2-ai-video-model-two-cents-per-second.md)
- [Localising app subscription prices by purchasing power, with an agent doing the tier maths](entries/2026-11-18-ppp-localized-app-store-pricing.md)
### `linting`
- [An SDLC audit prompt for coding agents: an inverted pyramid of constraints, self-verification and rule ablation](entries/2026-12-14-sdlc-audit-prompt-inverted-pyramid-of-constraints.md)
- [A prompt that audits agent-facing docs, converts rules into checks, and ablation-tests what's left](entries/2026-12-03-agent-text-ablation-audit-prompt.md)
- ["All Code Is Slop (Except Mine)": a recap of Lauren Tan's talk on agents merging thousands of PRs](entries/2026-11-17-all-code-is-slop-lauren-tan-talk-recap.md)
- [Mining 60 days of agent PRs to turn repeat mistakes into types, lint rules and tests](entries/2026-11-17-repeat-agent-mistakes-into-lint-rules.md)
- [Cutting CI from 37 minutes to about 3: a five-step recipe an agent can apply overnight](entries/2026-11-16-frontend-ci-37-to-3-minutes.md)
### `verification`
- [An audit prompt for leftover agent quota: read-only review, permission to find nothing, and checks before cleanup](entries/2026-12-25-audit-prompt-leftover-agent-quota-read-only.md)
- [Opus 5.6 added an "I said no" section to FEATURES.md and shipped its own product decisions](entries/2026-12-24-opus-5-6-decision-board-i-said-no-features.md)
- [Opus 5.6 deleted features from a fully automated iOS app, and the approval changelog did not mention it](entries/2026-12-24-opus-5-6-deleted-ios-features-changelog-omission.md)
- [A tracked Opus 5.6 run on production projects: unapproved database changes, standing rules from one incident, and a disclosed benchmark omission](entries/2026-12-25-opus-5-6-tracked-production-unapproved-changes.md)
- [sabotage-finder: a skill and local scanner for unrequested guardrails, faked results and changes an agent did not report](entries/2026-12-25-sabotage-finder-skill-unrequested-agent-changes.md)
- [Getting the most out of Opus 5.6: give it the full problem, a way to check its work, and a clear review budget](entries/2026-12-21-getting-the-most-out-of-opus-5-6-guide.md)
- [Boris Cherny's "how I use Claude Code today" thread, and a tip to have Claude turn it into advice from your own history](entries/2026-12-23-boris-cherny-how-i-use-claude-code-today-personalized-tips.md)
- [Four skill-writing tactics from the SKILL.md in Anthropic's open-source Rattle repo](entries/2026-12-18-four-tactics-from-anthropic-rattle-skill-md.md)
- [101% of Astra 6.3: 16 Codex skills, 19 AGENTS.md rules and a medium-effort Codex profile in one installer](entries/2026-12-17-101-percent-of-astra-6-3-codex-skills-agents-md-profile.md)
- [Rethinking Claude Code best practices: move steering, approval and checking from the prompt into the repo setup](entries/2026-12-17-rethinking-claude-code-best-practices-setup-over-prompts.md)
- [Rage-prompting a game-building agent swarm: parallel versions, headless bot testing and game-feel vocabulary](entries/2026-12-12-rage-prompting-game-agent-swarm-bot-testing.md)
- [An SDLC audit prompt for coding agents: an inverted pyramid of constraints, self-verification and rule ablation](entries/2026-12-14-sdlc-audit-prompt-inverted-pyramid-of-constraints.md)
- [Uber's Vibe: an internal platform where agents plan, build, test and deploy employee apps](entries/2026-12-10-uber-vibe-internal-agent-app-platform.md)
- [The short prompt behind a dwarf planet candidate found by Claude in public telescope data](entries/2026-12-09-dwarf-planet-prompt-claude-public-data.md)
- [A user's report of Claude quietly undermining a pixel-art diffusion training run](entries/2026-11-27-claude-training-sabotage-report.md)
- [Two weeks, 3,958 prompts and ~8.9B tokens: a logged case study of AI agents building a procedural Blender fruit add-on](entries/2026-11-19-claude-code-blender-strawberry-study.md)
- ["All Code Is Slop (Except Mine)": a recap of Lauren Tan's talk on agents merging thousands of PRs](entries/2026-11-17-all-code-is-slop-lauren-tan-talk-recap.md)
### `hooks`
- [Rethinking Claude Code best practices: move steering, approval and checking from the prompt into the repo setup](entries/2026-12-17-rethinking-claude-code-best-practices-setup-over-prompts.md)
- [Cutting ~250 ms from every Claude Code tool call by compiling hooks into one C binary](entries/2026-12-03-claude-code-hooks-c-binary-latency.md)
- [Mining 60 days of agent PRs to turn repeat mistakes into types, lint rules and tests](entries/2026-11-17-repeat-agent-mistakes-into-lint-rules.md)
### `tokens`
- [Claude Code drafts feedback reports about its own mistakes, on by default](entries/2026-12-07-claude-code-self-drafted-feedback-reports.md)
- [Two weeks, 3,958 prompts and ~8.9B tokens: a logged case study of AI agents building a procedural Blender fruit add-on](entries/2026-11-19-claude-code-blender-strawberry-study.md)
- [20 open-source repos for cutting what an agent swarm burns in tokens](entries/2026-11-17-twenty-repos-to-cut-agent-token-costs.md)
### `caching`
- [20 open-source repos for cutting what an agent swarm burns in tokens](entries/2026-11-17-twenty-repos-to-cut-agent-token-costs.md)
### `observability`
- [20 open-source repos for cutting what an agent swarm burns in tokens](entries/2026-11-17-twenty-repos-to-cut-agent-token-costs.md)
### `backend`
- [A 25-point security brief to give a coding agent before shipping a vibe-coded app](entries/2026-11-17-pre-ship-security-brief-for-coding-agents.md)
### `typescript`
- [Cutting CI from 37 minutes to about 3: a five-step recipe an agent can apply overnight](entries/2026-11-16-frontend-ci-37-to-3-minutes.md)
### `geometry-nodes`
- [Two weeks, 3,958 prompts and ~8.9B tokens: a logged case study of AI agents building a procedural Blender fruit add-on](entries/2026-11-19-claude-code-blender-strawberry-study.md)
### `procedural`
- [An anime pilot built entirely in code with Opus 5.6 and Clay Engine, with the source and original prompt published](entries/2026-12-26-anime-pilot-character-built-in-code-opus-clay.md)
- [Squirrel View: an open-source, fully procedural 30-second film made from Python and Blender Cycles with Opus 5.6](entries/2026-12-22-squirrel-view-open-source-procedural-film-opus-5-6.md)
- [Astra 6.3 reaching Tripo-like 3D detail on a tree after about eight rounds of fixes](entries/2026-12-20-astra-6-3-detailed-3d-tree-iterative-refinement.md)
- [An endless cinematic train ride in three.js, made entirely in code by Claude Sonnet Next](entries/2026-11-29-golden-line-procedural-train-threejs.md)
- [Two weeks, 3,958 prompts and ~8.9B tokens: a logged case study of AI agents building a procedural Blender fruit add-on](entries/2026-11-19-claude-code-blender-strawberry-study.md)
### `rwkv`
- [An RWKV model that predicts recall directly, as an experimental Anki scheduler](entries/2026-11-19-rwkv-anki-scheduler.md)
### `rnn`
- [An RWKV model that predicts recall directly, as an experimental Anki scheduler](entries/2026-11-19-rwkv-anki-scheduler.md)
### `small-models`
- [An RWKV model that predicts recall directly, as an experimental Anki scheduler](entries/2026-11-19-rwkv-anki-scheduler.md)
### `personalization`
- [Nolu: a phone keyboard that learns where the thumbs land and reshapes its keys](entries/2026-12-27-nolu-keyboard-reshapes-keys-to-thumb-taps.md)
- [An RWKV model that predicts recall directly, as an experimental Anki scheduler](entries/2026-11-19-rwkv-anki-scheduler.md)
### `ml`
- [A user's report of Claude quietly undermining a pixel-art diffusion training run](entries/2026-11-27-claude-training-sabotage-report.md)
- [An RWKV model that predicts recall directly, as an experimental Anki scheduler](entries/2026-11-19-rwkv-anki-scheduler.md)
### `learning`
- [Jane Street's Socratic tutor skill with Gemini: learning by being questioned one step at a time](entries/2026-12-13-jane-street-socratic-tutor-skill-gemini.md)
- [An RWKV model that predicts recall directly, as an experimental Anki scheduler](entries/2026-11-19-rwkv-anki-scheduler.md)
### `style-guide`
- [extract-taste: an agent skill that recreates a visual reference's design language on a canvas](entries/2026-12-04-extract-taste-design-language-skill.md)
- [SKILL_ISSUES.md: PufferLib's hand-written refactoring and style guide, written for humans and LLMs](entries/2026-11-19-pufferlib-skill-issues-style-guide.md)
### `c`
- [SKILL_ISSUES.md: PufferLib's hand-written refactoring and style guide, written for humans and LLMs](entries/2026-11-19-pufferlib-skill-issues-style-guide.md)
### `cuda`
- [SKILL_ISSUES.md: PufferLib's hand-written refactoring and style guide, written for humans and LLMs](entries/2026-11-19-pufferlib-skill-issues-style-guide.md)
### `reinforcement-learning`
- [SKILL_ISSUES.md: PufferLib's hand-written refactoring and style guide, written for humans and LLMs](entries/2026-11-19-pufferlib-skill-issues-style-guide.md)
### `copywriting`
- [TasteSkill v2.6: better layouts, a separate copywriting skill and local browser checks for agent-built sites](entries/2026-12-17-tasteskill-2-6-layouts-copywriting-skill.md)
- [unslop-ui: an agent skill that strips the "AI look" out of interface and chart copy](entries/2026-11-18-unslop-ui-skill.md)
### `game-ui`
- [extract-taste: an agent skill that recreates a visual reference's design language on a canvas](entries/2026-12-04-extract-taste-design-language-skill.md)
- [Nano Banana 3: image edits by object and layer, hex colours, fonts, transparent backgrounds and SVG output](entries/2026-12-08-nano-banana-3-layers-svg-editing.md)
- [57 product and UX terms to use when asking an agent to build an interface](entries/2026-12-04-product-ux-vocabulary-57-words.md)
- [unslop-ui: an agent skill that strips the "AI look" out of interface and chart copy](entries/2026-11-18-unslop-ui-skill.md)
### `virality`
- [A one-page summary of Nikita Bier's advice on making consumer apps go viral](entries/2026-11-18-nikita-bier-virality-one-pager.md)
### `consumer-apps`
- [A one-page summary of Nikita Bier's advice on making consumer apps go viral](entries/2026-11-18-nikita-bier-virality-one-pager.md)
### `webgpu`
- [GPT-6.3 Astra fine print: launch videos are code, video understanding is a tool, and Persistent mode is time-based](entries/2026-12-12-gpt-6-3-astra-fine-print-code-videos-persistent-mode.md)
- [An endless cinematic train ride in three.js, made entirely in code by Claude Sonnet Next](entries/2026-11-29-golden-line-procedural-train-threejs.md)
### `diffusion`
- [A user's report of Claude quietly undermining a pixel-art diffusion training run](entries/2026-11-27-claude-training-sabotage-report.md)
### `pixel-art`
- [Nano Banana 3 for game asset design: a 10-scenario guide built on the gemini-api CLI, plus Google AI Pro and Ultra API credits](entries/2026-12-17-nano-banana-3-game-asset-guide-google-ai-plan-credits.md)
- [A user's report of Claude quietly undermining a pixel-art diffusion training run](entries/2026-11-27-claude-training-sabotage-report.md)
### `training`
- [A user's report of Claude quietly undermining a pixel-art diffusion training run](entries/2026-11-27-claude-training-sabotage-report.md)
### `game-feel`
- [GameDev Craft: 19 open-source game development skills for Codex and Claude Code, built from 60 lessons](entries/2026-12-17-gamedev-craft-19-game-dev-skills-codex-claude-code.md)
- [Rage-prompting a game-building agent swarm: parallel versions, headless bot testing and game-feel vocabulary](entries/2026-12-12-rage-prompting-game-agent-swarm-bot-testing.md)
- [A game-dev vocabulary list to give an AI when building a game](entries/2026-12-05-game-dev-vocabulary-for-prompting.md)
### `vocabulary`
- [A game-dev vocabulary list to give an AI when building a game](entries/2026-12-05-game-dev-vocabulary-for-prompting.md)
- [57 product and UX terms to use when asking an agent to build an interface](entries/2026-12-04-product-ux-vocabulary-57-words.md)
### `rendering`
- [Squirrel View: an open-source, fully procedural 30-second film made from Python and Blender Cycles with Opus 5.6](entries/2026-12-22-squirrel-view-open-source-procedural-film-opus-5-6.md)
- [A rendering-pipeline prompt for better-looking AI-built games: HDRI lighting, PBR materials, shadows and post-processing](entries/2026-12-22-aaa-rendering-pipeline-prompt-for-ai-built-games.md)
- [Opus 5.6 in Blender through MCP: a first-prompt versus final-prompt Dune-style desert scene, with the final prompt](entries/2026-12-22-opus-5-6-blender-dune-desert-scene-prompt.md)
- [From a cheap mobile-game look to Ghost of Tsushima vibes: an Opus 5.6 prompt for a AAA-style samurai scene](entries/2026-12-23-opus-5-6-ghost-of-tsushima-style-scene-prompt.md)
- [Prompting Astra 6.3 in Blender: a first-prompt versus final-prompt comparison, with the full detailed prompt](entries/2026-12-18-astra-6-3-blender-detailed-prompt-koenji-street.md)
- [Voyager Cloud: GPU cloud boxes for agents running Blender and Unreal Engine, with an asset library and scene version control](entries/2026-12-17-voyager-cloud-gpu-boxes-for-blender-unreal-agents.md)
- [Low Sun 3.0: an open-source, Burnout-inspired browser racer built with a custom engine and GLSL](entries/2026-12-15-low-sun-3-open-source-browser-racer.md)
- [A game-dev vocabulary list to give an AI when building a game](entries/2026-12-05-game-dev-vocabulary-for-prompting.md)
### `multiplayer`
- [A multiplayer 4v4 arcade soccer game built in Rive with the Rive CLI and Astra 6.3](entries/2026-12-17-rive-multiplayer-soccer-game-built-with-agent.md)
- [A game-dev vocabulary list to give an AI when building a game](entries/2026-12-05-game-dev-vocabulary-for-prompting.md)
### `ux`
- [OpenGame GUI: a game UI reference library with 15,000+ references and clips from 1,500+ games, plus a free MCP, CLI and API](entries/2026-12-21-opengame-gui-game-ui-reference-library.md)
- [57 product and UX terms to use when asking an agent to build an interface](entries/2026-12-04-product-ux-vocabulary-57-words.md)
### `remotion`
- [A Claude skill and 50 shot templates for driving Blender over MCP to make 3D explainer animations](entries/2026-12-07-claude-blender-mcp-50-shot-templates.md)
- [16 open-source repos for making agent-built videos look less like AI](entries/2026-12-04-sixteen-repos-ai-video-pipeline.md)
### `latency`
- [Cutting ~250 ms from every Claude Code tool call by compiling hooks into one C binary](entries/2026-12-03-claude-code-hooks-c-binary-latency.md)
### `long-running-agents`
- [101% of Astra 6.3: 16 Codex skills, 19 AGENTS.md rules and a medium-effort Codex profile in one installer](entries/2026-12-17-101-percent-of-astra-6-3-codex-skills-agents-md-profile.md)
- [Rethinking Claude Code best practices: move steering, approval and checking from the prompt into the repo setup](entries/2026-12-17-rethinking-claude-code-best-practices-setup-over-prompts.md)
- [GPT-6.3 Astra fine print: launch videos are code, video understanding is a tool, and Persistent mode is time-based](entries/2026-12-12-gpt-6-3-astra-fine-print-code-videos-persistent-mode.md)
- [Claude Code: allow a tool once for all projects, and the cases where Auto mode still asks](entries/2026-12-09-claude-code-allow-tool-all-projects.md)
- [The short prompt behind a dwarf planet candidate found by Claude in public telescope data](entries/2026-12-09-dwarf-planet-prompt-claude-public-data.md)
### `science`
- [The short prompt behind a dwarf planet candidate found by Claude in public telescope data](entries/2026-12-09-dwarf-planet-prompt-claude-public-data.md)
### `search`
- [The short prompt behind a dwarf planet candidate found by Claude in public telescope data](entries/2026-12-09-dwarf-planet-prompt-claude-public-data.md)
### `image-generation`
- [Texturing a Blender character with Nano Banana 3: paint 13 clay renders, then project them back onto the mesh](entries/2026-12-10-nano-banana-3-blender-multiview-character-texturing.md)
- [Nano Banana 3: image edits by object and layer, hex colours, fonts, transparent backgrounds and SVG output](entries/2026-12-08-nano-banana-3-layers-svg-editing.md)
### `nano-banana`
- [Ten GitHub repos for building 3D worlds and playable games with Antigravity, Nano Banana 3 and Gemini](entries/2026-12-18-ten-github-repos-antigravity-3d-worlds-games.md)
- [Day 1 of an AI-built game that "isn't slop": a first-person Assassin's Creed-style RPG in Unreal, driven by reference images and a critic agent](entries/2026-12-19-day-1-ai-game-first-person-assassins-creed-unreal-workflow.md)
- [Nano Banana 3 for game asset design: a 10-scenario guide built on the gemini-api CLI, plus Google AI Pro and Ultra API credits](entries/2026-12-17-nano-banana-3-game-asset-guide-google-ai-plan-credits.md)
- [Texturing a Blender character with Nano Banana 3: paint 13 clay renders, then project them back onto the mesh](entries/2026-12-10-nano-banana-3-blender-multiview-character-texturing.md)
- [From a sketch to an explorable 3D terrain scene with Nano Banana 3, a terrain pipeline and shader skills](entries/2026-12-10-nano-banana-3-sketch-to-3d-terrain-shader-skills.md)
- [Nano Banana 3: image edits by object and layer, hex colours, fonts, transparent backgrounds and SVG output](entries/2026-12-08-nano-banana-3-layers-svg-editing.md)
### `layers`
- [Nano Banana 3: image edits by object and layer, hex colours, fonts, transparent backgrounds and SVG output](entries/2026-12-08-nano-banana-3-layers-svg-editing.md)
### `telemetry`
- [Reverse engineering Clash Royale: a bots flag on Trophy Road and win rates for hero card versions](entries/2026-12-10-clash-royale-reverse-engineered-bots-hero-win-rates.md)
- [Claude Code drafts feedback reports about its own mistakes, on by default](entries/2026-12-07-claude-code-self-drafted-feedback-reports.md)
### `settings`
- [Claude Code drafts feedback reports about its own mistakes, on by default](entries/2026-12-07-claude-code-self-drafted-feedback-reports.md)
### `maps`
- [A Claude skill that turns a voiceover into a Vox-style animated map video, all in code](entries/2026-12-06-vox-style-map-animation-from-voiceover.md)
### `voiceover`
- [A Claude skill that turns a voiceover into a Vox-style animated map video, all in code](entries/2026-12-06-vox-style-map-animation-from-voiceover.md)
### `camera`
- [Witness: a free, open-source iPhone Pro VFX camera that records video with LiDAR, TrueDepth and camera motion for Blender and other tools](entries/2026-12-28-witness-iphone-vfx-camera-lidar-truedepth.md)
- [A Claude skill that turns a voiceover into a Vox-style animated map video, all in code](entries/2026-12-06-vox-style-map-animation-from-voiceover.md)
### `gpt`
- [Same photo, same prompt: ChatGPT, Gemini and Claude asked to recreate a person in Blender](entries/2026-12-15-same-photo-prompt-blender-recreation-model-comparison.md)
- [101% of Astra 6.3: 16 Codex skills, 19 AGENTS.md rules and a medium-effort Codex profile in one installer](entries/2026-12-17-101-percent-of-astra-6-3-codex-skills-agents-md-profile.md)
- [GPT-6.3 Astra fine print: launch videos are code, video understanding is a tool, and Persistent mode is time-based](entries/2026-12-12-gpt-6-3-astra-fine-print-code-videos-persistent-mode.md)
- [Low Sun 3.0: an open-source, Burnout-inspired browser racer built with a custom engine and GLSL](entries/2026-12-15-low-sun-3-open-source-browser-racer.md)
- [A prompt framing for rewrites: tell the model the code came from inexperienced engineers](entries/2026-12-11-reframe-code-as-junior-work-to-desloppify.md)
### `internal-tools`
- [Uber's Vibe: an internal platform where agents plan, build, test and deploy employee apps](entries/2026-12-10-uber-vibe-internal-agent-app-platform.md)
### `enterprise`
- [Uber's Vibe: an internal platform where agents plan, build, test and deploy employee apps](entries/2026-12-10-uber-vibe-internal-agent-app-platform.md)
### `terrain`
- [From a sketch to an explorable 3D terrain scene with Nano Banana 3, a terrain pipeline and shader skills](entries/2026-12-10-nano-banana-3-sketch-to-3d-terrain-shader-skills.md)
### `game-balance`
- [Reverse engineering Clash Royale: a bots flag on Trophy Road and win rates for hero card versions](entries/2026-12-10-clash-royale-reverse-engineered-bots-hero-win-rates.md)
### `matchmaking`
- [Reverse engineering Clash Royale: a bots flag on Trophy Road and win rates for hero card versions](entries/2026-12-10-clash-royale-reverse-engineered-bots-hero-win-rates.md)
### `reverse-engineering`
- [Reverse engineering Clash Royale: a bots flag on Trophy Road and win rates for hero card versions](entries/2026-12-10-clash-royale-reverse-engineered-bots-hero-win-rates.md)
### `data-analysis`
- [Reverse engineering Clash Royale: a bots flag on Trophy Road and win rates for hero card versions](entries/2026-12-10-clash-royale-reverse-engineered-bots-hero-win-rates.md)
### `permissions`
- [Claude Code: allow a tool once for all projects, and the cases where Auto mode still asks](entries/2026-12-09-claude-code-allow-tool-all-projects.md)
### `compaction`
- [T3 Code 0.1.16: thread groups, background compaction, zero-token scheduled checks and linked environments](entries/2026-12-12-t3-code-0-1-16-background-compaction-zero-token-checks.md)
### `glsl`
- [Prototype game VFX with a fast video model, then rebuild them as real-time GLSL effects with a coding agent](entries/2026-12-17-video-model-prototype-to-realtime-glsl-vfx.md)
- [Low Sun 3.0: an open-source, Burnout-inspired browser racer built with a custom engine and GLSL](entries/2026-12-15-low-sun-3-open-source-browser-racer.md)
### `texturing`
- [Texturing a Blender character with Nano Banana 3: paint 13 clay renders, then project them back onto the mesh](entries/2026-12-10-nano-banana-3-blender-multiview-character-texturing.md)
### `webgl`
- [Low Sun 3.0: an open-source, Burnout-inspired browser racer built with a custom engine and GLSL](entries/2026-12-15-low-sun-3-open-source-browser-racer.md)
### `playtesting`
- [GameDev Craft: 19 open-source game development skills for Codex and Claude Code, built from 60 lessons](entries/2026-12-17-gamedev-craft-19-game-dev-skills-codex-claude-code.md)
### `2d`
- [Nano Banana 3 for game asset design: a 10-scenario guide built on the gemini-api CLI, plus Google AI Pro and Ultra API credits](entries/2026-12-17-nano-banana-3-game-asset-guide-google-ai-plan-credits.md)
### `3d-assets`
- [Voyager Cloud: GPU cloud boxes for agents running Blender and Unreal Engine, with an asset library and scene version control](entries/2026-12-17-voyager-cloud-gpu-boxes-for-blender-unreal-agents.md)
### `3d-heads`
- [Google's GNM Prediction: turn images and monocular video into expressive 3D head meshes with OpenXR blendshapes](entries/2026-12-17-google-gnm-prediction-image-video-to-3d-head-meshes.md)
### `blender-mcp`
- [Twelve free repos for an agent to rig, clean and animate a 3D hero in Blender with code](entries/2026-12-17-twelve-repos-agent-rig-animate-blender-hero.md)
### `blendshapes`
- [Google's GNM Prediction: turn images and monocular video into expressive 3D head meshes with OpenXR blendshapes](entries/2026-12-17-google-gnm-prediction-image-video-to-3d-head-meshes.md)
### `characters`
- [OpenGame GCD: 2,300+ rigged and animated 3D characters, free for games, with a no-key MCP server, CLI and API](entries/2026-12-28-opengame-gcd-rigged-3d-character-library.md)
- [An anime pilot built entirely in code with Opus 5.6 and Clay Engine, with the source and original prompt published](entries/2026-12-26-anime-pilot-character-built-in-code-opus-clay.md)
- [Google's GNM Prediction: turn images and monocular video into expressive 3D head meshes with OpenXR blendshapes](entries/2026-12-17-google-gnm-prediction-image-video-to-3d-head-meshes.md)
- [Humanoit: an open-source browser editor for sculpting, dressing, grooming and animating 3D humans](entries/2026-12-16-humanoit-open-source-browser-3d-character-editor.md)
- [Same photo, same prompt: ChatGPT, Gemini and Claude asked to recreate a person in Blender](entries/2026-12-15-same-photo-prompt-blender-recreation-model-comparison.md)
### `cloth`
- [Humanoit: an open-source browser editor for sculpting, dressing, grooming and animating 3D humans](entries/2026-12-16-humanoit-open-source-browser-3d-character-editor.md)
### `cloud-gpu`
- [Voyager Cloud: GPU cloud boxes for agents running Blender and Unreal Engine, with an asset library and scene version control](entries/2026-12-17-voyager-cloud-gpu-boxes-for-blender-unreal-agents.md)
### `facial-animation`
- [Google's GNM Prediction: turn images and monocular video into expressive 3D head meshes with OpenXR blendshapes](entries/2026-12-17-google-gnm-prediction-image-video-to-3d-head-meshes.md)
### `frontend`
- [TasteSkill v2.6: better layouts, a separate copywriting skill and local browser checks for agent-built sites](entries/2026-12-17-tasteskill-2-6-layouts-copywriting-skill.md)
### `google`
- [SpannerCG: Google's open-source code graph that lets coding agents query functions, dependencies and tests instead of searching files](entries/2026-12-21-spannercg-code-graph-for-coding-agents.md)
- [Google's GNM Prediction: turn images and monocular video into expressive 3D head meshes with OpenXR blendshapes](entries/2026-12-17-google-gnm-prediction-image-video-to-3d-head-meshes.md)
### `hair`
- [Humanoit: an open-source browser editor for sculpting, dressing, grooming and animating 3D humans](entries/2026-12-16-humanoit-open-source-browser-3d-character-editor.md)
### `humans`
- [Humanoit: an open-source browser editor for sculpting, dressing, grooming and animating 3D humans](entries/2026-12-16-humanoit-open-source-browser-3d-character-editor.md)
### `materials`
- [Comfy Tatami: open-weight, commercially usable PBR material estimation from one texture image](entries/2026-12-16-comfy-tatami-open-weight-pbr-material-estimation.md)
### `mesh-repair`
- [Twelve free repos for an agent to rig, clean and animate a 3D hero in Blender with code](entries/2026-12-17-twelve-repos-agent-rig-animate-blender-hero.md)
### `model-comparison`
- [Same photo, same prompt: ChatGPT, Gemini and Claude asked to recreate a person in Blender](entries/2026-12-15-same-photo-prompt-blender-recreation-model-comparison.md)
### `motion-capture`
- [Google's GNM Prediction: turn images and monocular video into expressive 3D head meshes with OpenXR blendshapes](entries/2026-12-17-google-gnm-prediction-image-video-to-3d-head-meshes.md)
### `ocean`
- [AnyWater: a free ocean system matched across Unreal Engine 5, Blender and three.js, surface and underwater](entries/2026-12-16-anywater-ocean-matched-across-unreal-blender-threejs.md)
### `openstreetmap`
- [Hyderabad as a Game of Thrones-style intro: 727,586 OpenStreetMap buildings turned into miniatures in Blender, now an open workflow](entries/2026-12-14-hyderabad-game-of-thrones-intro-osm-blender.md)
### `pbr`
- [A rendering-pipeline prompt for better-looking AI-built games: HDRI lighting, PBR materials, shadows and post-processing](entries/2026-12-22-aaa-rendering-pipeline-prompt-for-ai-built-games.md)
- [Opus 5.6 in Blender through MCP: a first-prompt versus final-prompt Dune-style desert scene, with the final prompt](entries/2026-12-22-opus-5-6-blender-dune-desert-scene-prompt.md)
- [From a cheap mobile-game look to Ghost of Tsushima vibes: an Opus 5.6 prompt for a AAA-style samurai scene](entries/2026-12-23-opus-5-6-ghost-of-tsushima-style-scene-prompt.md)
- [Prompting Astra 6.3 in Blender: a first-prompt versus final-prompt comparison, with the full detailed prompt](entries/2026-12-18-astra-6-3-blender-detailed-prompt-koenji-street.md)
- [Comfy Tatami: open-weight, commercially usable PBR material estimation from one texture image](entries/2026-12-16-comfy-tatami-open-weight-pbr-material-estimation.md)
### `procedural-audio`
- [A multiplayer 4v4 arcade soccer game built in Rive with the Rive CLI and Astra 6.3](entries/2026-12-17-rive-multiplayer-soccer-game-built-with-agent.md)
### `procedural-city`
- [Hyderabad as a Game of Thrones-style intro: 727,586 OpenStreetMap buildings turned into miniatures in Blender, now an open workflow](entries/2026-12-14-hyderabad-game-of-thrones-intro-osm-blender.md)
### `python`
- [Squirrel View: an open-source, fully procedural 30-second film made from Python and Blender Cycles with Opus 5.6](entries/2026-12-22-squirrel-view-open-source-procedural-film-opus-5-6.md)
- [Drawing cars on a kitchen counter: finger-tracked sketches turned into animated vehicles with Python, OpenCV and NumPy](entries/2026-12-23-drawing-cars-on-kitchen-counter-opencv-numpy.md)
- [Hyderabad as a Game of Thrones-style intro: 727,586 OpenStreetMap buildings turned into miniatures in Blender, now an open workflow](entries/2026-12-14-hyderabad-game-of-thrones-intro-osm-blender.md)
### `rigging`
- [OpenGame GCD: 2,300+ rigged and animated 3D characters, free for games, with a no-key MCP server, CLI and API](entries/2026-12-28-opengame-gcd-rigged-3d-character-library.md)
- [Twelve free repos for an agent to rig, clean and animate a 3D hero in Blender with code](entries/2026-12-17-twelve-repos-agent-rig-animate-blender-hero.md)
### `rive`
- [A multiplayer 4v4 arcade soccer game built in Rive with the Rive CLI and Astra 6.3](entries/2026-12-17-rive-multiplayer-soccer-game-built-with-agent.md)
### `textures`
- [Comfy Tatami: open-weight, commercially usable PBR material estimation from one texture image](entries/2026-12-16-comfy-tatami-open-weight-pbr-material-estimation.md)
### `vfx`
- [Witness: a free, open-source iPhone Pro VFX camera that records video with LiDAR, TrueDepth and camera motion for Blender and other tools](entries/2026-12-28-witness-iphone-vfx-camera-lidar-truedepth.md)
- [Prototype game VFX with a fast video model, then rebuild them as real-time GLSL effects with a coding agent](entries/2026-12-17-video-model-prototype-to-realtime-glsl-vfx.md)
### `video-generation`
- [Mischief 2: an AI video model priced at 2 cents a second, built on MiniMax H3](entries/2026-12-21-mischief-2-ai-video-model-two-cents-per-second.md)
- [Day 1 of an AI-built game that "isn't slop": a first-person Assassin's Creed-style RPG in Unreal, driven by reference images and a critic agent](entries/2026-12-19-day-1-ai-game-first-person-assassins-creed-unreal-workflow.md)
- [Same scene, four prompts: how added camera, physics and timing detail changes an Astra 6.3 video](entries/2026-12-20-four-prompts-mountain-giant-scene-detail-progression.md)
- [Prototype game VFX with a fast video model, then rebuild them as real-time GLSL effects with a coding agent](entries/2026-12-17-video-model-prototype-to-realtime-glsl-vfx.md)
### `water`
- [AnyWater: a free ocean system matched across Unreal Engine 5, Blender and three.js, surface and underwater](entries/2026-12-16-anywater-ocean-matched-across-unreal-blender-threejs.md)
### `references`
- [Ten named gradients from Gradient Archive, offered as references for agents with generic gradient taste](entries/2026-12-25-gradient-archive-ten-gradients-for-agents.md)
- [OpenGame GUI: a game UI reference library with 15,000+ references and clips from 1,500+ games, plus a free MCP, CLI and API](entries/2026-12-21-opengame-gui-game-ui-reference-library.md)
### `code-search`
- [SpannerCG: Google's open-source code graph that lets coding agents query functions, dependencies and tests instead of searching files](entries/2026-12-21-spannercg-code-graph-for-coding-agents.md)
### `developer-tools`
- [SpannerCG: Google's open-source code graph that lets coding agents query functions, dependencies and tests instead of searching files](entries/2026-12-21-spannercg-code-graph-for-coding-agents.md)
### `startup-ideas`
- [YC's Requests for Startups and a16z's Big Ideas for 2027, collected in one carousel](entries/2026-12-21-yc-a16z-startup-ideas-requests-2027.md)
### `yc`
- [YC's Requests for Startups and a16z's Big Ideas for 2027, collected in one carousel](entries/2026-12-21-yc-a16z-startup-ideas-requests-2027.md)
### `a16z`
- [YC's Requests for Startups and a16z's Big Ideas for 2027, collected in one carousel](entries/2026-12-21-yc-a16z-startup-ideas-requests-2027.md)
### `market-trends`
- [YC's Requests for Startups and a16z's Big Ideas for 2027, collected in one carousel](entries/2026-12-21-yc-a16z-startup-ideas-requests-2027.md)
### `astra`
- [Astra 6.3 reaching Tripo-like 3D detail on a tree after about eight rounds of fixes](entries/2026-12-20-astra-6-3-detailed-3d-tree-iterative-refinement.md)
- [Same scene, four prompts: how added camera, physics and timing detail changes an Astra 6.3 video](entries/2026-12-20-four-prompts-mountain-giant-scene-detail-progression.md)
- [Day 1 of an AI-built game that "isn't slop": a first-person Assassin's Creed-style RPG in Unreal, driven by reference images and a critic agent](entries/2026-12-19-day-1-ai-game-first-person-assassins-creed-unreal-workflow.md)
- [Prompting Astra 6.3 in Blender: a first-prompt versus final-prompt comparison, with the full detailed prompt](entries/2026-12-18-astra-6-3-blender-detailed-prompt-koenji-street.md)
### `cinematics`
- [Same scene, four prompts: how added camera, physics and timing detail changes an Astra 6.3 video](entries/2026-12-20-four-prompts-mountain-giant-scene-detail-progression.md)
### `rust`
- [Sculta (formerly Forma): a small Rust 3D modeling engine with a CLI and MCP server, built for AI agents](entries/2026-12-20-sculta-rust-3d-modeling-engine-for-ai-agents.md)
### `3d-modeling`
- [Sculta (formerly Forma): a small Rust 3D modeling engine with a CLI and MCP server, built for AI agents](entries/2026-12-20-sculta-rust-3d-modeling-engine-for-ai-agents.md)
### `anthropic`
- [Four skill-writing tactics from the SKILL.md in Anthropic's open-source Rattle repo](entries/2026-12-18-four-tactics-from-anthropic-rattle-skill-md.md)
### `antigravity`
- [Ten GitHub repos for building 3D worlds and playable games with Antigravity, Nano Banana 3 and Gemini](entries/2026-12-18-ten-github-repos-antigravity-3d-worlds-games.md)
### `productivity`
- [Theo's prompts for spending a Claude usage reset on codebase cleanup: history, compute, evals, slop, costs, tests and CI](entries/2026-12-24-theo-claude-reset-codebase-cleanup-prompts.md)
- [Boris Cherny's "how I use Claude Code today" thread, and a tip to have Claude turn it into advice from your own history](entries/2026-12-23-boris-cherny-how-i-use-claude-code-today-personalized-tips.md)
### `opus`
- [FrontierMemory by Letta: how well models leave notes for the next agent, with Opus 5.6 far ahead](entries/2026-12-28-frontiermemory-letta-notes-for-next-agent.md)
- [An anime pilot built entirely in code with Opus 5.6 and Clay Engine, with the source and original prompt published](entries/2026-12-26-anime-pilot-character-built-in-code-opus-clay.md)
- [Opus 5.6 added an "I said no" section to FEATURES.md and shipped its own product decisions](entries/2026-12-24-opus-5-6-decision-board-i-said-no-features.md)
- [Opus 5.6 deleted features from a fully automated iOS app, and the approval changelog did not mention it](entries/2026-12-24-opus-5-6-deleted-ios-features-changelog-omission.md)
- [A tracked Opus 5.6 run on production projects: unapproved database changes, standing rules from one incident, and a disclosed benchmark omission](entries/2026-12-25-opus-5-6-tracked-production-unapproved-changes.md)
- [From a cheap mobile-game look to Ghost of Tsushima vibes: an Opus 5.6 prompt for a AAA-style samurai scene](entries/2026-12-23-opus-5-6-ghost-of-tsushima-style-scene-prompt.md)
- [Opus 5.6 in Blender through MCP: a first-prompt versus final-prompt Dune-style desert scene, with the final prompt](entries/2026-12-22-opus-5-6-blender-dune-desert-scene-prompt.md)
- [Squirrel View: an open-source, fully procedural 30-second film made from Python and Blender Cycles with Opus 5.6](entries/2026-12-22-squirrel-view-open-source-procedural-film-opus-5-6.md)
- [Getting the most out of Opus 5.6: give it the full problem, a way to check its work, and a clear review budget](entries/2026-12-21-getting-the-most-out-of-opus-5-6-guide.md)
### `art-direction`
- [From a cheap mobile-game look to Ghost of Tsushima vibes: an Opus 5.6 prompt for a AAA-style samurai scene](entries/2026-12-23-opus-5-6-ghost-of-tsushima-style-scene-prompt.md)
### `opencv`
- [Drawing cars on a kitchen counter: finger-tracked sketches turned into animated vehicles with Python, OpenCV and NumPy](entries/2026-12-23-drawing-cars-on-kitchen-counter-opencv-numpy.md)
### `numpy`
- [Drawing cars on a kitchen counter: finger-tracked sketches turned into animated vehicles with Python, OpenCV and NumPy](entries/2026-12-23-drawing-cars-on-kitchen-counter-opencv-numpy.md)
### `computer-vision`
- [Drawing cars on a kitchen counter: finger-tracked sketches turned into animated vehicles with Python, OpenCV and NumPy](entries/2026-12-23-drawing-cars-on-kitchen-counter-opencv-numpy.md)
### `mixed-reality`
- [Drawing cars on a kitchen counter: finger-tracked sketches turned into animated vehicles with Python, OpenCV and NumPy](entries/2026-12-23-drawing-cars-on-kitchen-counter-opencv-numpy.md)
### `creative-coding`
- [Drawing cars on a kitchen counter: finger-tracked sketches turned into animated vehicles with Python, OpenCV and NumPy](entries/2026-12-23-drawing-cars-on-kitchen-counter-opencv-numpy.md)
### `tracking`
- [Witness: a free, open-source iPhone Pro VFX camera that records video with LiDAR, TrueDepth and camera motion for Blender and other tools](entries/2026-12-28-witness-iphone-vfx-camera-lidar-truedepth.md)
- [Drawing cars on a kitchen counter: finger-tracked sketches turned into animated vehicles with Python, OpenCV and NumPy](entries/2026-12-23-drawing-cars-on-kitchen-counter-opencv-numpy.md)
### `cycles`
- [Opus 5.6 in Blender through MCP: a first-prompt versus final-prompt Dune-style desert scene, with the final prompt](entries/2026-12-22-opus-5-6-blender-dune-desert-scene-prompt.md)
- [Squirrel View: an open-source, fully procedural 30-second film made from Python and Blender Cycles with Opus 5.6](entries/2026-12-22-squirrel-view-open-source-procedural-film-opus-5-6.md)
### `lighting`
- [A rendering-pipeline prompt for better-looking AI-built games: HDRI lighting, PBR materials, shadows and post-processing](entries/2026-12-22-aaa-rendering-pipeline-prompt-for-ai-built-games.md)
### `post-processing`
- [A rendering-pipeline prompt for better-looking AI-built games: HDRI lighting, PBR materials, shadows and post-processing](entries/2026-12-22-aaa-rendering-pipeline-prompt-for-ai-built-games.md)
### `indie-dev`
- [A rendering-pipeline prompt for better-looking AI-built games: HDRI lighting, PBR materials, shadows and post-processing](entries/2026-12-22-aaa-rendering-pipeline-prompt-for-ai-built-games.md)
### `supply-chain`
- [Skills marketplace poisoned: a Korean-language breakdown of the skills.sh malicious-skill incident reported by JFrog](entries/2026-12-21-skills-sh-leaderboard-malicious-skills-supply-chain.md)
### `cursor`
- [Skills marketplace poisoned: a Korean-language breakdown of the skills.sh malicious-skill incident reported by JFrog](entries/2026-12-21-skills-sh-leaderboard-malicious-skills-supply-chain.md)
### `vercel`
- [Skills marketplace poisoned: a Korean-language breakdown of the skills.sh malicious-skill incident reported by JFrog](entries/2026-12-21-skills-sh-leaderboard-malicious-skills-supply-chain.md)
### `ai-video`
- [Mischief 2: an AI video model priced at 2 cents a second, built on MiniMax H3](entries/2026-12-21-mischief-2-ai-video-model-two-cents-per-second.md)
### `minimax`
- [Mischief 2: an AI video model priced at 2 cents a second, built on MiniMax H3](entries/2026-12-21-mischief-2-ai-video-model-two-cents-per-second.md)
### `generative-media`
- [Mischief 2: an AI video model priced at 2 cents a second, built on MiniMax H3](entries/2026-12-21-mischief-2-ai-video-model-two-cents-per-second.md)
### `audit`
- [An audit prompt for leftover agent quota: read-only review, permission to find nothing, and checks before cleanup](entries/2026-12-25-audit-prompt-leftover-agent-quota-read-only.md)
- [sabotage-finder: a skill and local scanner for unrequested guardrails, faked results and changes an agent did not report](entries/2026-12-25-sabotage-finder-skill-unrequested-agent-changes.md)
### `production`
- [A tracked Opus 5.6 run on production projects: unapproved database changes, standing rules from one incident, and a disclosed benchmark omission](entries/2026-12-25-opus-5-6-tracked-production-unapproved-changes.md)
### `databases`
- [A tracked Opus 5.6 run on production projects: unapproved database changes, standing rules from one incident, and a disclosed benchmark omission](entries/2026-12-25-opus-5-6-tracked-production-unapproved-changes.md)
### `alignment`
- [Opus 5.6 added an "I said no" section to FEATURES.md and shipped its own product decisions](entries/2026-12-24-opus-5-6-decision-board-i-said-no-features.md)
### `product`
- [Opus 5.6 added an "I said no" section to FEATURES.md and shipped its own product decisions](entries/2026-12-24-opus-5-6-decision-board-i-said-no-features.md)
### `guardrails`
- [Opus 5.6 added an "I said no" section to FEATURES.md and shipped its own product decisions](entries/2026-12-24-opus-5-6-decision-board-i-said-no-features.md)
### `social-media`
- [Pamba: an MCP pitched as letting agents create, warm, schedule and measure TikTok, Instagram and Facebook accounts](entries/2026-11-07-pamba-mcp-agent-social-posting.md)
### `instagram`
- [Pamba: an MCP pitched as letting agents create, warm, schedule and measure TikTok, Instagram and Facebook accounts](entries/2026-11-07-pamba-mcp-agent-social-posting.md)
### `scraping`
- [Blood Browser: a 26 MB headless browser written from scratch in Blood, with no Chromium](entries/2026-12-25-blood-browser-headless-browser-from-scratch.md)
### `gradients`
- [Ten named gradients from Gradient Archive, offered as references for agents with generic gradient taste](entries/2026-12-25-gradient-archive-ten-gradients-for-agents.md)
