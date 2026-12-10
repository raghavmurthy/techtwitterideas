# The short prompt behind a dwarf planet candidate found by Claude in public telescope data

**X post:** https://x.com/deedydas/status/2130667648249696572  
**Author:** Deedy (@deedydas) · posted 2026-12-09 (UTC) · 3,700 likes, 111 replies  
**Source:** the post, the Anthropic post it quotes (https://x.com/AnthropicAI/status/2130380804639375667), Anthropic's write-up (https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data), and replies

## What it is
The post shares the prompt a University of Toronto astrophysics PhD student gave Claude Fable 5.2, which led to a new dwarf planet candidate, and draws prompting lessons from it: constraints on compute resources, links to examples, motivational framing and explicit research techniques.

Per Anthropic's write-up, the prompt was three short paragraphs. It asked the model to look for Planet 9 in public datasets, set limits (work only in its own directory, cap storage at 100 GB, share the server's compute considerately), gave a fallback goal of finding a bright dwarf planet candidate that could be added to a specific public table, encouraged it to take the hard problem seriously, and pointed to a paper on stacking archival images. In just under five hours the model wrote its own shift-and-stack software, spent most of its effort on subtracting starlight (testing approaches on fake objects planted in real images), chose a little-searched region along the Milky Way, and tried up to 25,000 motion paths per patch of sky. It found the object in TESS images from 2019, then again in later TESS data, Zwicky Transient Facility and Pan-STARRS images; the student then confirmed it in an archival Subaru image that had not been used to fit the orbit, and submitted measurements to the Minor Planet Center. The object is estimated at 700 to 900 km across, about a third of Pluto's diameter. An MIT team found the same object independently, and the student joined their paper as a co-author.

## Thread highlights
> **@deedydas:** We are in the "here is my magic incantation" era of scientific discovery.

> **@AnthropicAI:** It is an estimated 700 to 900km across, about a third the diameter of Pluto. A team at MIT found the same object independently, and Nolan has now joined their paper as a co-author.

> **@BTC_Limitless:** The explicit research techniques part is the real lesson, since the model only searches as well as the method you hand it.

> **@bub_dot_md:** it's not a legendary prompt. in fact i see a lot of red flags that actually hinder the task, the user is lucky fable is just that good that it did it well anyway.

> **@ChenBuildsAI:** Public data, five hours, one candidate. How much of the work was Claude searching versus the student knowing what a real signal looks like?

## Implications
- **The verification loop did the real work:** the model's key effort went into synthetic injection tests (planting fake objects) and repeat detections across independent datasets; the same pattern makes agent output trustworthy in any search or optimisation task.
- **Resource limits belong in the prompt:** stating storage, directory and shared-compute limits up front is what makes a long unattended run safe on a shared machine or build server.
- **Brute-force search plus a strong prior beats cleverness:** trying 25,000 paths per field found what an earlier search missed; for 3D work the analogue is sweeping many compression or LOD settings automatically and scoring them.
- **Experiment:** give an agent a five-line brief to find the smallest mesh-compression and texture settings for a set of game assets that keep a visual-difference score under a threshold, with explicit disk and time limits, a link to one reference technique, and a requirement to validate on assets it did not tune on; check its picks by eye on device.

## Tags
`prompting` `agents` `long-running-agents` `science` `verification` `search` `compression` `claude`
