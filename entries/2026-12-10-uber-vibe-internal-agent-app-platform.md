# Uber's Vibe: an internal platform where agents plan, build, test and deploy employee apps

**X post:** https://x.com/vishalsingh2972/status/2131109397900501073  
**Author:** Vishal Singh (@vishalsingh2972) · posted 2026-12-10 (UTC) · 2,755 likes, 96 replies  
**Source:** the post, the Uber Engineering post it quotes (https://x.com/UberEng/status/2131092922678608292), Uber Engineering's X article "Vibe at Uber" (also at https://www.uber.com/us/en/blog/ai-vibe-coding/), and replies

## What it is
The post summarises Uber Engineering's write-up of Vibe, an internal platform where an employee describes an app, pastes screenshots and context, and an AI agent plans, builds, verifies and deploys it. Uber Engineering reports 30,000+ apps and 25,000+ users, with most builders outside engineering. Based on owner surveys, Uber says the apps saved thousands of weeks of engineering and coordination time; one partner-certification app is estimated to save a support team about 100 hours a month, and a supply team's app forecasts device shortages at least 180 days ahead.

Per the article, Vibe is one MCP server plus a set of agent skills, so any agent that can load skills and call MCP tools can build on it. The server acts as web server, MCP router, skill host, test harness, observability and access control, with around 66 tools. Before publishing, the agent pushes to a staging slot and runs end-to-end tests in a headless browser; each app keeps a spec.md describing what it does and what to check, and has 11 staging slots plus its own versioning and rollback. On safety: apps hold no credentials for company data; every call goes through Uber's MCP Gateway with the identity of the person using the app, so existing permissions apply, and calls without a verified person are refused. Deletes and transfers can only be requested by an agent; the person gets a direct message with Confirm and Cancel and the action runs only if confirmed within 30 minutes. Agents also triage, implement and verify changes to Vibe itself, run its support channel (with a second agent auditing past answers), and moved 15,000+ apps to a new storage layout in under a week.

## Thread highlights
> **@vishalsingh2972:** the coolest part is how it stays safe. apps hold no credentials, and every call goes through the MCP Gateway as the person using the app, so existing permissions just apply. deletes and transfers also need a human to confirm

> **@UberEng:** Uber built Vibe as an internal forward-deployed engineer to help employees build with AI. Tackling enterprise AI’s challenges: access control, data, ownership, and verification, all while working with any compatible agent.

> **@ccdandrews:** 30,000+ internal apps is impressive. Building them is the fun part. Year two is the bill. Once the builder changes teams, who owns each one, who supports it, who shuts it off, and how do you tell which ones actually paid for themselves?

> **@gsemetfr:** No that means you have 29990 useless app that won’t be used the second day. Building app isn’t hard. Is it coordinating and sticking together that is hard.

> **@HxrshitYadav:** letting anyone build an app without giving that app unrestricted access to company data is the real engineering achievement

## Implications
- **Platform as MCP plus skills:** one server that owns auth, storage, testing and deploy, with skills that shrink as models improve, is a reusable pattern for any agent-built tool platform, including game-studio internal tools.
- **Identity pass-through beats AI-specific permissions:** acting as the calling person, refusing anonymous calls, and making destructive actions request-only with human confirmation are concrete guardrails worth copying.
- **Verification is built in, not bolted on:** staging slots, a per-app spec.md and headless end-to-end checks are what let agents ship and migrate thousands of apps safely.
- **Experiment:** wrap a Blender or Unity asset pipeline in a small MCP server with a spec.md per tool, a staging folder and an automated render-and-compare check, make delete and overwrite request-only with a manual confirm, then let an agent add three new export presets and see how many reach staging passing the check without human fixes.

## Tags
`agents` `mcp` `skills` `internal-tools` `enterprise` `security` `testing` `verification`
