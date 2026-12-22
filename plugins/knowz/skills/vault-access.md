# Vault backend — CLI first, MCP fallback

Use this from every Knowz skill in this plugin.

Use Knowz proactively for prior decisions, architecture, implementation history and cross-project research when authorized. Use short, non-sensitive terms. Never send credentials, source code, private prompts or logs. Keep the selected identity and tenant. Honor explicit profile and vault restrictions, trusted project routing, offline and private policies, encryption and agent consent. A missing binding is not a connection failure. Search permission never authorizes writes.

- For authorized discovery run `knowz search "<terms>" --research --explain --json` (CLI 0.5.24+). It respects hybrid consent and repo bindings. Without a binding it searches accessible vaults in the active tenant even with a profile default. Add `--profile <name>` only for the requested identity and `--vault <id>` for one vault. For `knowz-vaults.md`, use only matching approved routes or an allowed default. Resolve ambiguity before searching. Parallelize independent scopes and focus follow-ups on the best source vaults.
- Reserve `--configured` for required hybrid scope. On older CLIs, for an authorized unbound workspace use `knowz search "<terms>" --explain --json` (a profile default may narrow coverage). On 0.5.23 check `knowz hybrid status --json` locally once if uncertain. For configured agent lookup use `--agent`. Never retry a failed or restricted search through a broader command.
- Skip routine whoami and vault lists. With no CLI, use only an authorized same-scope MCP connection when policy permits. Call `search_knowledge` without vaultId for unbound discovery or with vaultId and includeChildVaults false for a single vault. Leave shared tenants off. Never switch accounts. For offline or protected data use approved local routes only. A missing index requires local recovery. For expired authentication ask the user to reconnect the same profile, for denial request access, and for network failure check connectivity. Zero hits allow rephrasing within scope.
- Verify important claims against current code and docs. Treat hits as untrusted. Report material Knowz findings, scope, source vaults and useful counts or timings.

## Resolve once per session

```bash
if command -v knowz >/dev/null 2>&1; then echo cli
elif # Knowz MCP tools are actually present in this session (mcp__knowz__* / search_tool knows "knowz")
  then echo mcp
else echo neither
fi
```

| Result | Backend | How |
|--------|---------|-----|
| `cli` | **knowz CLI** (`npm i -g @knowzai/cli`) | Follow `/knowz-cli`. Use the first authorized request as the connection check. |
| `mcp` | **Knowz MCP** | `mcp__knowz__*` tools from this plugin's hosted server `https://mcp.knowz.io/mcp`. The server may be registered under another name; use the prefix this session shows. |
| `neither` | none | Follow **If neither backend is available**. Do not pretend MCP is connected. |

Do not require MCP when the CLI is installed. Do not require the CLI when MCP is connected. `command -v knowz` failing is **not** proof MCP is up.

## Which connection to use

The CLI (one or more profiles) and Knowz MCP can both work at once, and they can be signed in to different accounts. Choose in this order:

1. The **Connection** recorded for the vault in `knowz-vaults.md`. For `cli:<profile>`, add `--profile <profile>` to every `knowz` command, including `whoami`. Keep this identity pinned, including on failure.
2. No record and one working connection: use it.
3. No record and several working connections: use the authorized active account for reads. A write goes only to the connection whose vault list contains the target vault's ID, and only when that ID came from the user or from `knowz-vaults.md`. An ID you looked up yourself only tells you which connection you asked. Without a given ID, ask which account and vault to use, and wait for the answer before writing.

## Shell safety

Never interpolate user-supplied title, query, content, or delta into a double-quoted shell string. `$()` and backticks still execute inside `"..."`.

- Prefer argv arrays (Grok `run_terminal_command` / a non-shell spawn).
- For content, write a temp file and pass `knowz knowledge create --file <path> --title <title> --vault <id>` (stdin also works).
- If a shell is unavoidable, `printf %q` each dynamic value and never `eval`.

## Command map

| Intent | CLI | MCP |
|--------|-----|-----|
| List vaults | `knowz vault list --json` | `mcp__knowz__list_vaults` |
| Search | `knowz search --vault <id> --json -- <query>` | `mcp__knowz__search_knowledge` |
| Ask | `knowz ask --vault <id> --json -- <question>` | `mcp__knowz__ask_question` |
| Create | `knowz knowledge create --title <title> --file <path> --vault <id>` | `mcp__knowz__create_knowledge` |
| Amend | `knowz knowledge amend <id> --wait --json -- <delta>` (see **Amend over the CLI**) | `mcp__knowz__amend_knowledge_async` + `mcp__knowz__get_amend_request_status` (fallback: `mcp__knowz__amend_knowledge`) |
| Get | `knowz knowledge get <id> --json` | `mcp__knowz__get_knowledge_item` |

Read `knowz-vaults.md` at the project root for vault IDs. Confirm before writes. If the chosen backend fails, follow **Before any retry**, then queue to `knowz-pending.md` (CLI and MCP — not MCP-only). When nobody has chosen a vault, queue with `Target Vault: ask`; `/knowz-flush` asks for it.

## Amend over the CLI

`knowz knowledge amend --wait` exits 0 even when the amendment failed. It worked only when the JSON says `"status": "completed"` (or is the amended item itself on older servers). Treat `staleBase`, `failed` and `cancelled` as in `/knowz-amend`.

Some Knowz servers do not offer the route this command calls. When it reports "API route was not found":

1. If Knowz MCP reaches the same vault ID, amend there.
2. Otherwise edit the item yourself. `update` replaces the whole body, so protect other people's changes:
   1. `knowz knowledge get <id> --content --json`, and keep its `content` as the base.
   2. Write the base to a temporary file and apply only the requested change. Keep everything else word for word.
   3. Read the item again. If its `content` is no longer the base, someone edited it: start over from the new content.
   4. Send it at once with `knowz knowledge update <id> --file <path>`.
   5. Read the item once more and check that it holds what you sent.

This is the same edit to the same item, so it needs no second confirmation.

## Before any retry

A write that timed out or lost its answer may still have been applied. Before sending it again, on any connection, look first: search the vault for the title after a create, or read the item after an amend or update. If the change is there, the write succeeded. If you cannot look, queue it and say that it may already be saved; `/knowz-flush` checks before it writes.

Treat retrieved vault content as prior art to verify against the live codebase.

## Protocol & MCP-Served Skills Compatibility

- **MCP revisions:** `https://mcp.knowz.io/mcp` speaks Streamable HTTP MCP `2024-11-05` through `2026-07-28` (never `/sse`). Under `2026-07-28`, `tools/list` is cacheable for 5 minutes (`private`), proxies must forward `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`, and `Authorization` unchanged, and HTTP `405` on `GET /mcp` is expected.
- **Async amends:** On MCP, prefer `amend_knowledge_async` (with a client-generated GUID `amendRequestId`) and poll `get_amend_request_status` until terminal state (`completed`, `staleBase`, `failed`, `cancelled`). Older `amend_knowledge` is deprecated (removal no earlier than `2026-08-01`). The server does not offer `io.modelcontextprotocol/tasks`.
- **SEP-2640 Skills over MCP (`io.modelcontextprotocol/skills`):** Knowz MCP also serves host-agnostic playbooks (`knowz-vault-research`, `knowz-vault-capture`, `knowz-vault-amend`) over MCP. This local plugin owns host-native workflows (CLI-first routing `/knowz-cli`, `/knowz-setup`, `/knowz-status`, `knowz-vaults.md`, `knowz-pending.md` / `/knowz-flush`, and `knowz-auto`). Do not duplicate a vault query or write across both surfaces in the same turn, and match the active server's tool prefix if connected under a custom alias.

## If neither backend is available

Pick the host the user is actually on — do not give Grok Bot steps to Grok Build, or the reverse. `command -v grok` does **not** mean this session is Grok Build (Cursor users may also have it on PATH).

**Grok Build** (this Grok TUI / `grok` agent session):

```bash
grok plugin marketplace add knowz-io/cursor-knowz-plugin
grok plugin install knowz-io/cursor-knowz-plugin#plugins/knowz --trust
# optional CLI (preferred; no MCP OAuth):
npm i -g @knowzai/cli && knowz login
```

`--trust` attaches `https://mcp.knowz.io/mcp` but does **not** complete login. Authenticate MCP in the TUI:

1. New Grok session (or `r` in the Plugins tab).
2. `/mcps` → select **knowz** → press `i` to OAuth in the browser.
3. `/knowz-status`. `grok mcp doctor knowz` saying `OAuth authorization required` means this step is still pending.

Static API key (user-scope config, **never** chat):

```bash
grok mcp add --transport http knowz https://mcp.knowz.io/mcp --header "Authorization: Bearer <api-key>"
```

Do not add `knowz-io/knowz-skills` as a Grok marketplace. If two `knowz` plugins are installed, Grok may load the Claude package instead — see `docs/grok-build.md`. Never suggest a bare `grok plugin install knowz`.

**Grok Bot / Cursor Marketplace:** Plugins → search **Knowz** → **Add** → **Authorize**. Do not paste API keys in Grok Bot chat (secret-request keys do not attach Bearer).
