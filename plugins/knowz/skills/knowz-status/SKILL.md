---
name: knowz-status
description: "Check Knowz CLI / MCP health, Grok Build /mcps OAuth or Grok Bot Authorize state, vault routing, and pending captures. Use for diagnostics, setup verification, or troubleshooting."
---

# /knowz-status — Check status

Inspect Knowz health and project routing. Read [vault-access.md](../vault-access.md).

## Instructions

1. Resolve backend: `knowz` on PATH and/or Knowz MCP tools (under any server name). Look for every connection, not only the first that works: `knowz profile list` shows CLI profiles. Write through none of them here.
2. List vaults (`knowz vault list --json` or `mcp__knowz__list_vaults` with `includeStats: true`).
3. Check project files only (do not hunt pasted keys):
   - `enterprise.json`
   - `knowz-vaults.md`
   - `knowz-pending.md`
4. If neither backend is available, follow host-specific connect steps in [vault-access.md](../vault-access.md). On Grok Build, `/mcps` → **knowz** → `i` is the OAuth path (`grok mcp doctor knowz` saying OAuth required is that pending step). Do not paste API keys in Grok Bot chat.
5. If tools work but vaults look like the wrong tenant: same-browser-session token reuse, not a missing second URL. Sign out of the first Knowz account in the browser before the second Authorize.
6. Read `knowz-vaults.md` if present and validate listed vault IDs against the server response.
7. Count pending items in `knowz-pending.md` if it exists.
8. Report:
   - Backend: CLI / MCP / neither, the **Connection** recorded in `knowz-vaults.md`, and any other working connection (it may be a different account)
   - MCP connection status (if applicable) and protocol notes (Streamable HTTP `/mcp`, MCP `2024-11-05` through `2026-07-28`; `2026-07-28` caches `tools/list` for up to 5 minutes with scope `private`; JSON-RPC `-32022` means unsupported protocol version, `-32020`/HTTP `400` means a proxy stripped `Mcp-Method`/`Mcp-Name`, `-32601` on `initialize`/`ping` means a `2026-07-28` client sent a removed method, HTTP `405` on `GET /mcp` is expected; SEP-2640 `io.modelcontextprotocol/skills` server playbooks coexist with local plugin skills)
   - server vault count and names
   - vault routing file health
   - pending capture count
   - one concrete next step (Grok Build: `/mcps` `i` or `knowz login`; Grok Bot: Authorize; sign out before a second tenant card; refresh `knowz-vaults.md`; or `/knowz-flush`)
