# Knowz

Knowz AI plugin for **Grok Build**, **Grok Bot**, and **Cursor**. Product name: **Knowz**.

Connects agents to Knowz vaults: **CLI first** (`knowz` / `/knowz-cli`) then hosted MCP. This plugin is **knowledge only**. For TDD / quality gates, install **KnowzCode** separately — do not merge the two.

## Install

**Grok Build**

```bash
grok plugin marketplace add knowz-io/cursor-knowz-plugin
grok plugin install knowz-io/cursor-knowz-plugin#plugins/knowz --trust
npm i -g @knowzai/cli && knowz login    # optional, preferred
```

`--trust` attaches MCP. Login is separate: `knowz login`, or in the TUI `/mcps` → **knowz** → press `i` to OAuth.

**Grok Bot / Cursor:** Plugins → search **Knowz** → **Add** → **Authorize**.

Do not paste API keys in chat. Do not run `/knowz register` on an existing Knowz account (that creates a new account). Sign in during Authorize. Do not add `knowz-io/knowz-skills` as a Grok marketplace.

Personal + business tenants: one connector named `knowz`, same URL. Sign out of the first Knowz account in the browser before the second Authorize.

## MCP

```json
{
  "mcpServers": {
    "knowz": {
      "type": "http",
      "url": "https://mcp.knowz.io/mcp"
    }
  }
}
```

Auth is Authorize against Knowz. No secrets, `CLIENT_ID`, `bearer_token_env_var`, or `x-api-key` in this package.

`https://mcp.knowz.io/mcp` speaks Streamable HTTP MCP `2024-11-05` through `2026-07-28` and serves SEP-2640 playbooks (`io.modelcontextprotocol/skills`: `knowz-vault-research`, `knowz-vault-capture`, `knowz-vault-amend`). Async amends use `amend_knowledge_async` + `get_amend_request_status` polling.

## Skills

`knowz-ask`, `knowz-save`, `knowz-search`, `knowz-browse`, `knowz-amend`, `knowz-setup`, `knowz-status`, `knowz-flush`, `knowz-auto`, `knowz-cli`

Vault calls follow `skills/vault-access.md`: CLI if `knowz` is on PATH, otherwise MCP.

## License

MIT — publisher **Knowz AI**. Homepage: [https://knowz.io](https://knowz.io)
