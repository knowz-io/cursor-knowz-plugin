# KnowzCode Rules

This project uses KnowzCode for structured TDD development.

Knowz MCP is optional and never blocks KnowzCode work. On Grok Build, prefer the `knowz` CLI when it is on PATH; otherwise Knowz MCP after `/mcps` → **knowz** → `i`.

## Required reading

Before any feature work, read:

- `knowzcode/knowzcode_loop.md` — Complete methodology
- `knowzcode/knowzcode_project.md` — Project context
- `knowzcode/knowzcode_tracker.md` — Active WorkGroups
- `knowzcode/knowzcode_architecture.md` — Architecture docs

## Phase rules

### Phase 1A: Impact Analysis

- Identify affected components and propose a Change Set
- NodeIDs are domain concepts (PascalCase), not tasks
- Check `knowzcode/specs/` before creating new specs
- PAUSE for user approval before proceeding

### Phase 1B: Specification

- Use 4-section format: Rules & Decisions, Interfaces, Verification Criteria, Debt & Gaps
- Minimum: 2+ VERIFY statements per spec
- PAUSE for user approval, then commit specs

### Phase 2A: Implementation

- TDD is mandatory: write failing test FIRST, then minimal code, then refactor
- Run the meaningful test set before reporting complete
- PAUSE after implementation

### Phase 2B: Audit

- READ-ONLY — do not modify source files
- Compare implementation vs spec VERIFY statements
- Report completion percentage and gaps
- PAUSE for user decision

### Phase 3: Finalization

- Update specs to As-Built status
- Update tracker and log
- Check architecture for drift
- Final commit

## Enforcement

- Never skip phases or quality gates
- TDD is mandatory — no production code without a failing test
- Every WorkGroup todo starts with `KnowzCode:` prefix
- Consolidate specs when domains overlap >50%
- Target <20 specs per project
- Log completions in `knowzcode/knowzcode_log.md`

## Knowledge capture

Every durable candidate — decisions, patterns, gotchas, workarounds — should be classified by the lead with `node knowzcode/context_efficiency_runtime.mjs vault-delta` when that runtime exists.
`skip` and `batch` perform no MCP, CLI, or pending-queue write. Persist only the returned `amend`, `update`, or consolidated `flush`, always passing the configured `vaultId` when a Knowz backend exists (CLI or MCP).
When Knowz is unavailable, keep `batch` in the WorkGroup journal and queue only a required classified persistence action once. Never let insights die in the conversation, and never block the phase on Knowz.
Use `/knowz-save` as an explicit-save candidate when the Knowz plugin is installed; it still passes through the classifier.
List the planned vault capture at the last approval gate; approving the gate approves the save and `no capture` skips it. With several Knowz connections and none recorded in `knowz-vaults.md`, name the connection at the gate, or in autonomous mode queue with `Target Vault: ask`.
Treat vault entries as point-in-time leads to verify against the live codebase.

## Slash commands

`/knowzcode:work`, `/knowzcode:explore`, `/knowzcode:fix`, `/knowzcode:setup`, `/knowzcode:status`, `/knowzcode:continue`, `/knowzcode:relay`, `/knowzcode:regroup`
