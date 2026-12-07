# SDD Governance — sdd-agentic-workflow

## Activation
Apply these rules only when `openspec/` exists at the workspace root. Stay silent and impose zero SDD gates in repositories without `openspec/`.

## Proportional Spec-First
- Require an active change proposal in `openspec/changes/` before structural changes (new modules, public APIs, data schemas, or cross-module features).
- Allow small fixes, local refactors, or explicit user opt-outs to proceed directly without opening a proposal.
- Scale codebase exploration naturally: read targeted files directly and invoke native `research` only for broad multi-module impact scans.

## Canonical Invariants
- Keep `openspec/specs/` strictly for canonical living specs; files ending in `-delta.md` are forbidden inside `openspec/specs/`.
- Route updates to canonical specs through `openspec/changes/<change-id>/specs/` and consolidate via `sdd-spec-archive`.
- Keep `.agents/` for agent configuration and `openspec/` for specifications; never mix them.
