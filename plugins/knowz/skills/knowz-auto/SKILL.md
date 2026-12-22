---
name: knowz-auto
description: "Lightweight Knowz intent routing for Grok Build, Grok Bot, and Cursor. Use when the user's message looks like a knowledge lookup, a save-worthy durable insight, or a targeted edit to an existing vault item."
---

# Knowz Auto — Lightweight routing

Use the authorized research rules in [vault-access.md](../vault-access.md). Setup is optional. Never switch accounts or bypass scope. For an authorized research question without a binding use knowz-search once. Never infer research consent from routine coding activity.

Treat this as a lightweight helper skill. The agent may surface it when a message looks like Knowz query, save, or amend intent, but do not assume guaranteed background auto-execution.

## Instructions

1. Read `knowz-vaults.md` if it exists. Read [vault-access.md](../vault-access.md); skip this skill if neither CLI nor MCP is available.
2. Ignore clear build-only requests such as "fix this bug", "add a test", or "implement this feature".
3. Classify the message:
   - **Query intent:** "why did we", "what is our convention", "did we already", "have we done this before"
   - **Save intent:** "we decided", "I learned", "the workaround is", "save this", "capture this"
   - **Amend intent:** "update the X entry to...", "fix the typo in the X note", "append Y to the X entry", "change the tag on X", "amend this in the vault", "edit the X in knowz"; the user references an item that **already exists** and describes a **delta**, not a brand-new insight.
4. If query intent matches a configured vault rule:
   - run a lightweight search/ask via CLI (`knowz search` / `knowz ask`) or MCP from the current agent
   - weave successful findings into the response naturally
5. If save intent matches a configured vault rule:
   - ask the user whether to save it
   - if they agree, hand off to the same workflow as `/knowz-save`
6. If amend intent matches a configured vault rule:
   - search the matched vault (`knowz search` or `mcp__knowz__search_knowledge`, limit 5) to locate the target item
   - if exactly one clear match → proceed. If multiple plausible matches → present the top 3 with titles/snippets and ask the user which one. If zero matches → say so and offer `/knowz-save` instead.
   - confirm the change with the user: show the target item title and the proposed delta; never auto-amend
   - before the mutation, derive a stable `Idempotency Key` from `amend`, the resolved vault, `KnowledgeId`, normalized title, and an exact-delta digest; exclude timestamps, retries, agent/session IDs, and attempt numbers
   - if the user agrees, amend via `knowz knowledge amend <id> --wait --json -- <delta>` (worked only when the JSON says `"status": "completed"`) or MCP `mcp__knowz__amend_knowledge_async` (`id`, `instruction` delta only, deterministic GUID `amendRequestId`) + poll `mcp__knowz__get_amend_request_status` until `completed` (fall back to deprecated `mcp__knowz__amend_knowledge` only on older servers; on `staleBase`/`failed`/`cancelled`, report the reason and never create). Send only the change, not a synthesized full body.
   - if the write fails transiently, read `knowz-pending.md` and queue the amend once using the canonical fields `Operation`, `Idempotency Key`, `Queue Status`, `KnowledgeId`, `Target Vault`, `Source`, and `Payload`; an identical key/content is already queued, while a key collision fails closed
7. Never auto-save, never auto-amend, never store workflow handoffs, never block the main task, never duplicate a vault query/write across both this plugin and SEP-2640 server-served `knowz-vault-*` MCP playbooks in the same turn, do not spawn helper reader/writer agents for this path, and do nothing if neither CLI nor MCP is available.

Workflow continuity belongs to KnowzCode (`/knowzcode:regroup` and `/knowzcode:continue`). Knowz should only receive durable learnings extracted from the work, such as decisions, patterns, workarounds, conventions, and architecture findings.
