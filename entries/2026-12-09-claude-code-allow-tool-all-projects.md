# Claude Code: allow a tool once for all projects, and the cases where Auto mode still asks

**X post:** https://x.com/Kavsik_/status/2130685731379225043  
**Author:** Kavsik YVS (@Kavsik_) · posted 2026-12-09 (UTC) · thread opener 205 likes  
**Source:** the post, the thread it continues, and replies

## What it is
A short Claude Code thread about long unattended tasks stalling on permission prompts. The author describes starting a task, walking away, and coming back to find the agent still waiting for the same tool to be approved, sometimes dozens of times. The fix described: open the permissions settings in the Claude Code terminal, add a new rule on the Allow tab naming the tool (wildcards work for a whole MCP server's tools, for example a browser-control server), and choose to save it for all projects rather than just the current one, so the approval carries over everywhere.

In a reply, the author explains why Auto mode alone did not fix it in their setup. Per the author, Auto mode still stops and asks when an explicit ask rule matches the command (such as a git push), when an MCP tool needs user input, or when its classifier has blocked an action three times in a row (or twenty times in total), after which it falls back to normal prompts. Asked about the CLI flag that skips all permission checks, the author notes it works but skips every check, destructive deletes included.

## Thread highlights
> **@Kavsik_:** i'd start a task, walk away, and come back expecting it to be done. it wasn't. it was sitting there, waiting for me to click "allow" again.

> **@Kavsik_:** Auto handles most of it. But in my setup it still stopped and asked on some tool calls, hence the post.

> **@Kavsik_:** True, --dangerously-skip-permissions works. But it skips every check, rm -rf included. It will solve the current problem, but might create another XD

> **@agenticnexai:** pre-allow the read-only tools and safe commands in the project settings, keep anything that writes outside the repo or touches the network on ask. Walk-away tasks finish, and the risky calls still stop for you.

## Implications
- **Unattended runs need a permission budget, not a blanket bypass:** allow-listing specific tools (or one MCP server's read-only tools) keeps long agent runs moving while risky actions still stop for a human.
- **Know the fallback rules:** Auto mode reverting to prompts after repeated classifier blocks means a long run can stall hours in; a run that keeps getting blocked is also a signal that the task or tool set is wrong.
- **Relevant to Blender and Unity MCP work:** batch renders, scene edits and asset imports through an MCP server are exactly the long, repetitive tool loops that stall on prompts.
- **Experiment:** for a Blender MCP batch job (for example re-exporting 20 assets at two LOD levels), allow only the server's read and export tools for all projects, leave file deletion and network calls on ask, and count how many prompts interrupt a one-hour unattended run versus the default settings.

## Tags
`claude-code` `agents` `permissions` `mcp` `workflow` `long-running-agents` `security`
