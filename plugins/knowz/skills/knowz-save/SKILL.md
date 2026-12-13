---
name: knowz-save
description: "Capture decisions, patterns, conventions, workarounds, and durable learnings to Knowz vaults. Use when the user shares an insight worth keeping or explicitly asks to save knowledge."
---

# /knowz-save — Capture knowledge

Save a durable insight to the correct Knowz vault.

If `enterprise.json` exists in the project root, use its `brand` value instead of "Knowz" in user-facing text.

## Instructions

Read [vault-access.md](../vault-access.md). Prefer `/knowz-cli` when `knowz` is on PATH.

1. Read `knowz-vaults.md` from the project root if it exists.
2. Parse the content the user wants to save.
3. Perform reads and writes directly from the current agent. Do not assume delegated writer agents.
4. Classify the capture:
   - pattern/reusable/utility → Pattern
   - chose/decided/trade-off → Decision
   - workaround/limitation/temporary → Workaround
   - faster/optimized/cache → Performance
   - security/vulnerability/auth → Security
   - always/never/standard/convention → Convention
   - otherwise → Note
5. Route to the best vault using `When to save` rules.
   - Multiple strong matches → ask the user to choose.
   - No match → use the default vault when available.
   - Several working connections and no **Connection** recorded for the vault → follow "Which connection to use" in [vault-access.md](../vault-access.md) before writing.
6. Expand terse input into a self-contained body:
   ```
   [CONTEXT] Where and why this arose
   [INSIGHT] The reusable knowledge
   [RATIONALE] Why this approach or decision won
   [TAGS] category, technology, domain keywords
   ```
7. Generate a title in the form `{Category}: {Descriptive summary}`.
8. Run a dedupe check (`knowz search` or `mcp__knowz__search_knowledge`) using the title and target vault. If there is a close match, offer the user four choices:
   - **Create anyway** — new, separate entry
   - **Skip** — don't save
   - **Amend existing item** — apply a targeted delta (add a line, fix a phrase, change a tag). Preferred for partial changes.
   - **Replace existing item** — full rewrite with a complete new body
9. Resolve one stable `Idempotency Key` before the mutation. Derive it from the chosen operation, resolved target vault, matched `KnowledgeId` or semantic identity when present, normalized title, and a digest of the exact payload. It MUST NOT contain a timestamp, retry count, agent/session ID, or attempt number. Reuse the same key if the response is lost or the operation is retried.
10. Execute the chosen path:
   - **Create (default, no dedupe match, or "Create anyway"):** `knowz knowledge create` or `mcp__knowz__create_knowledge` with `knowledgeType: "Note"`, the chosen `vaultId`, and tags.
   - **Amend:** `knowz knowledge amend <id> --wait --json -- <delta>` (exits 0 even on failure; it worked only when the JSON says `"status": "completed"`; on "API route was not found" follow "Amend over the CLI" in [vault-access.md](../vault-access.md)) or MCP `mcp__knowz__amend_knowledge_async` with `id` = matched item's ID, `instruction` = delta only (never a synthesized full body), and a deterministic GUID `amendRequestId`, then poll `mcp__knowz__get_amend_request_status` until `completed` (fall back to deprecated `mcp__knowz__amend_knowledge` only on older servers; on missing target, `staleBase`, `failed`, or `cancelled`, report the conflict/`lastError` and never create).
   - **Replace:** `knowz knowledge update` or `mcp__knowz__update_knowledge` with `id` = the matched item's ID and the complete new payload.
   - **Skip:** report that nothing was saved and stop.
11. If the CLI or MCP write fails, follow "Before any retry" in [vault-access.md](../vault-access.md). If it is still not saved, read `knowz-pending.md` first, then append a capture block using the canonical format only when the same key/content is absent. The same key with different mutation content is a collision and MUST fail closed. Wrap the block in `---` delimiters — the flush parser splits on them.

    ```markdown
    ---

    ### {timestamp} -- {title}
    - **Operation**: create | amend | update
    - **Idempotency Key**: {stable key resolved before the mutation}
    - **Queue Status**: pending
    - **KnowledgeId**: {id}    # required for amend/update, omit for create
    - **Category**: {category}
    - **Target Vault**: {vault; `ask` when nobody has chosen one}
    - **Source**: knowz-save
    - **Payload**:
    {full body for create/update, or the delta for amend}

    ---
    ```

    Report the queued key and that `/knowz-flush` can replay it. Never downgrade a failed amend/update to create.

If neither CLI nor MCP can write, queue as above when the user still wants the capture, and follow [vault-access.md](../vault-access.md) to reconnect. Do not paste API keys in Grok Bot chat.
