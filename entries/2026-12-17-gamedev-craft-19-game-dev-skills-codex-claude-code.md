# GameDev Craft: 19 open-source game development skills for Codex and Claude Code, built from 60 lessons

**X post:** https://x.com/nemanjadragun/status/2133675328417763516  
**Author:** Nemanja Dragun (@nemanjadragun), full-stack engineer with 13+ years of experience working on AI agents, browser games and dev tools, per the X bio · posted 2026-12-17 (UTC) · 429 likes, 13 replies  
**Source:** the post, replies in the thread, and the repository README (https://github.com/ndragun92/gamedev-craft) and website (https://ndragun92.github.io/gamedev-craft/)

## What it is
The author announced that they open-sourced GameDev Craft: "19 skills for Codex and Claude Code, built from 60 lessons I learned making two games", covering "game feel and visuals to performance and AAA quality audits". The two games shown in the repository are the browser games Lullwood and Kringle: The Last Watch. The skills are standalone Markdown files under the MIT licence, and the 60 review questions in the lessons document can also be used without an agent.

The README groups the collection as:

- **Review:** gamedev-craft-audit reviews a game against a quality bar for its genre, follows a player's journey, ranks blockers and improvements, separates what was tested from what was inferred, and ends with a concrete next task. A sample report is included.
- **Coordination:** gamedev-craft-director coordinates a playable milestone. The README suggests Claude Opus or Fable as director and Codex with GPT-6.3 Astra for visual work such as Blender, image generation and in-game review.
- **Start and finish a session:** vertical-slice, loading, onboarding and recovery.
- **Playable world:** controls, movement, level-design, encounters, loot and coop.
- **Readable action:** audio, character-animation, feedback and visual-readability.
- **Measure and ship:** frame-pacing, playtesting and shipping.

Installation does not require an installer: copy a skill folder into the game project (for example under the agent's project skills folder) or into the personal skills folder. An optional Python helper copies skill Markdown only, makes no network requests and refuses to overwrite existing skill folders. The repository also publishes behavioural evaluations with a request and review criteria for every skill. As with any third-party skill, read the skill files before letting an agent follow them.

## Thread highlights
> **@nemanjadragun:** I just open-sourced GameDev Craft 🎮 19 skills for Codex and Claude Code, built from 60 lessons I learned making two games. From game feel and visuals to performance and AAA quality audits.

> **@nemanjadragun:** You should be able to just paste a link into your AI agent, and it should clone the repo for you and use those skills while you prompt.

> **@sleylabs:** I'd try a blind test for game feel. Add two frames of input lag to a jump in one build, then see if the skill can spot the delay without seeing the code change.

> **@marioeliasc:** Game feel is the one I'd love to see in a before/after clip. Same jump, same level, just change the timing and the landing. Which of the 60 lessons made the biggest difference?

> **@QuixoteBuilds:** I use Codex on a broomstick game. I can test whether boost comes back when I release the brake. To tell if a turn feels right, I still fly it over and over. Which lesson about game feel carried over best from your first game to your second?

## Implications
- **Game dev:** the audit skill is a sensible entry point: it produces a prioritised list of gaps with a test for each recommendation, which is easier to review than a vague request to "polish the game".
- **Game feel:** several replies point out that feel is hard to judge from code. Pair these skills with recorded before-and-after clips or input traces so the agent's diagnosis can be checked.
- **Agent workflows:** the skills are plain Markdown and engine-agnostic, so individual skills can be copied in without installing the whole set. Prefer copying by hand over asking an agent to clone and use a repository unseen.
- **Blender and 3D:** the director workflow explicitly assigns visual work, including Blender and image generation, to a separate model, which suggests splitting visual and non-visual game tasks across agents.
- **Experiment:** take one small game, run the audit skill in review-only mode, then introduce a known defect such as two frames of input lag on a jump and see whether the movement or feedback skill finds it without being told.

## Tags
`game-dev` `skills` `codex` `claude-code` `game-feel` `performance` `playtesting` `open-source`
