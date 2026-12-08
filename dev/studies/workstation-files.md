# Giving agents access to a macOS workstation's files

Gathered on 2026-12-08 (OpenClaw doc at commit 0751e74); design after step 1 (OC-20). Maintainer's requirement: restrict on the fly which folders each agent reaches, same requirement for the browser; one macOS account per agent or per scope is deemed too heavy.

## Facts

- Without OpenClaw.app (which requires macOS 26.2), the workstation joins as a **headless node** (`openclaw node run`, Node CLI, macOS 13.5 or later).
- Exec approvals and per-agent allowlists apply to **commands**, not folders; the doc says so: neither a user boundary nor a filesystem policy.
- `--commands` on the node also disables the MCP servers it hosts.

## Lead (Claude's, not validated, to test)

- The workstation node hosts file MCP servers (`nodeHost.mcp.servers`, doc `nodes/mcp-and-skills.md`), one per scope, each started with its own folders only (e.g. `@modelcontextprotocol/server-filesystem /path`) and a tool filter (`toolFilter.include`, e.g. read-only). The node publishes their tools to the gateway; each agent only gets the tools allowed by `agents.entries.<agent>.tools.allow/deny`. The folder boundary is held by the server's code, not by the model. Changing the server list needs no node re-pairing (node restart).
- Workstation shell (`system.run`): deny it globally (`gateway.nodes.commands.deny`) or keep every command under approval. Do not use `--commands` for this setup.
- Browser, same logic: browser tool allowed or not per agent; SSRF policy (`browser.ssrfPolicy`, `allowedHostnames`, private network blocked by default); browser container on a Docker network without local network access; separate profiles (cookies, sessions) per use.
