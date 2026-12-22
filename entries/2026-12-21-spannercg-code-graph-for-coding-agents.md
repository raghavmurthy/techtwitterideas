# SpannerCG: Google's open-source code graph that lets coding agents query functions, dependencies and tests instead of searching files

**X post:** https://x.com/mark_k/status/2134987138684899572  
**Author:** Mark Kretschmann (@mark_k), who covers AI and tech news from a software engineer's perspective, per the X bio · posted 2026-12-21 (UTC) · 6,423 likes, 378 replies  
**Source:** the post and replies in the thread

## What it is
Mark Kretschmann reports that Google says AI coding agents often spend 40% to 60% of their token budget finding the code they are supposed to work on. He says Google has open-sourced SpannerCG, a tool that builds a map of a whole codebase, including functions, dependencies and relationships across repositories. Instead of repeatedly searching files, an agent can ask which functions call a method, what would break if it changed, and which tests are relevant.

He cites Google's internal benchmarks on large open-source projects: up to 50% less input token consumption and up to 65% fewer tool calls. He also highlights that a whole engineering team can share one index, built once, for developers using Claude Code, Codex or Antigravity. The GitHub repository cloudspannerecosystem/spannercg describes itself as "Spanner Code Graph", empowering coding agents with enterprise codebase context.

## Thread highlights
> **@joeldlgarza:** Derived from CodeGraph, adds a spanner backed graph and optional compiler generated SCIP indexes.

> **@MR0MAMBA:** This is why a good repo map beats a bigger context window. Most of that budget is not reasoning, it is archaeology. Point the agent at the right three files first and the same model suddenly looks much smarter.

> **@Chetnajaina:** Built for huge orgs: It pays off when dozens of engineers share one index across massive multi-repo codebases. My repos are small enough that the hosting cost and maintenance would wipe out any token savings.

> **@amitj0205:** Isn't the codegraph doing this?

## Implications
- **Agent workflows:** a queryable code graph targets the search phase of agent work, which can dominate token use on large codebases; smaller projects may not repay the setup.
- **Game dev:** large Unreal or Unity projects with engine source and many plugins are exactly where agents spend time locating code, though generated code and binary assets are not covered by a call graph.
- **Operations:** a shared index must stay current as code changes, and replies note overlaps with existing tools such as CodeGraph and language servers.
- **Evidence limits:** the savings figures are Google's internal benchmarks as reported in the post.
- **Experiment:** on a mid-sized game codebase, measure tokens and tool calls for the same five change requests with and without a code-graph tool, and note how often the graph points to the right files.

## Tags
`coding-agents` `code-search` `google` `open-source` `agent-tooling` `cost` `developer-tools`
