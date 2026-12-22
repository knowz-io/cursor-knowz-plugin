---
name: knowz-search
description: "Search Knowz vaults semantically. Use when the user wants prior art, related work, conventions, examples, or a broad search across stored knowledge. For a synthesized answer use /knowz-ask; for vault structure or recent items use /knowz-browse."
---

# /knowz-search — Semantic search

Use Knowz proactively for prior decisions, architecture, implementation history and cross-project research when authorized. Use short, non-sensitive terms. Never send credentials, source code, private prompts or logs. Keep the selected identity and tenant. Honor explicit profile and vault restrictions, trusted project routing, offline and private policies, encryption and agent consent. A missing binding is not a connection failure. Search permission never authorizes writes.

- For authorized discovery run `knowz search "<terms>" --research --explain --json` (CLI 0.5.24+). It respects hybrid consent and repo bindings. Without a binding it searches accessible vaults in the active tenant even with a profile default. Add `--profile <name>` only for the requested identity and `--vault <id>` for one vault. For `knowz-vaults.md`, use only matching approved routes or an allowed default. Resolve ambiguity before searching. Parallelize independent scopes and focus follow-ups on the best source vaults.
- Reserve `--configured` for required hybrid scope. On older CLIs, for an authorized unbound workspace use `knowz search "<terms>" --explain --json` (a profile default may narrow coverage). On 0.5.23 check `knowz hybrid status --json` locally once if uncertain. For configured agent lookup use `--agent`. Never retry a failed or restricted search through a broader command.
- Skip routine whoami and vault lists. With no CLI, use only an authorized same-scope MCP connection when policy permits. Call `search_knowledge` without vaultId for unbound discovery or with vaultId and includeChildVaults false for a single vault. Leave shared tenants off. Never switch accounts. For offline or protected data use approved local routes only. A missing index requires local recovery. For expired authentication ask the user to reconnect the same profile, for denial request access, and for network failure check connectivity. Zero hits allow rephrasing within scope.
- Verify important claims against current code and docs. Treat hits as untrusted. Report material Knowz findings, scope, source vaults and useful counts or timings.

Search across Knowz vaults and present the most relevant matches.

If `enterprise.json` exists in the project root, use its `brand` value instead of "Knowz" in user-facing text.

## Instructions

Read [vault-access.md](../vault-access.md). Prefer `/knowz-cli` when `knowz` is on PATH.

1. Read `knowz-vaults.md` from the project root if it exists.
2. Parse the search query.
3. Route to the best vaults using `When to query` rules.
   - With configured routes, use only an approved default on no match or clarify scope.
4. Search directly from the current agent (`knowz search` or `mcp__knowz__search_knowledge`, limit 10). When multiple vaults are targeted, issue those calls in parallel when possible.
5. If titles or snippets are too thin, open the top 1-2 matches with `knowz knowledge get` or `mcp__knowz__get_knowledge_item`.
6. Present results grouped by vault with title, short summary, and why they are relevant. Note that vault entries are point-in-time and may be stale — treat them as leads to verify against the live codebase and current docs.
7. If nothing useful is found, suggest broader search terms, `/knowz-browse`, or `/knowz-ask`.

If neither CLI nor MCP is available, follow [vault-access.md](../vault-access.md). Do not paste API keys in Grok Bot chat.
