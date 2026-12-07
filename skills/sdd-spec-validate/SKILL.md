---
name: sdd-spec-validate
description: Audit an openspec/changes/<change-id>/ proposal and task checklist for real engineering, security, contract, and test risks before implementation.
---

# sdd-spec-validate

## Scope
Perform a read-only, risk-focused readiness audit of `proposal.md`, `tasks.md`, and optional `specs/` deltas against workspace invariants and `openspec/specs/sdd-stack-contract.md`.

## Definitions
- `Approved`: Zero blocking risks; implementation may begin once user approves the proposal.
- `Approved with Reservations`: No blockers, only minor non-blocking gaps; require explicit user confirmation before implementing.
- `Rejected`: One or more blocking risks remain; do not begin implementation until resolved.

## Workflow
1. Identify `<change-id>` and verify `openspec/changes/<change-id>/proposal.md` and `tasks.md` exist. Stop if either is missing.
2. Read `proposal.md`, `tasks.md`, files under `openspec/changes/<change-id>/specs/`, and `openspec/specs/sdd-stack-contract.md` (if present). Execute directly; invoke native `research` (inherited model) only when cross-checking large multi-module codebases.
3. Audit five risk dimensions:
   - Stack and contract compliance against `sdd-stack-contract.md` and existing invariants.
   - Scope clarity (`In` and `Out`) with no unfilled placeholders.
   - Verifiable acceptance criteria (accept either concise verifiable statements or Given-When-Then; never reject on formatting).
   - Security and test coverage (input validation, secret isolation, auth impact when applicable, plus happy-path and edge-case tests).
   - Alignment between `proposal.md`, `tasks.md`, and any `specs/` deltas.
4. Classify each finding as blocking or non-blocking and determine the verdict.

## Rules
- Operate strictly read-only; never create, edit, or delete files.
- Focus on real engineering, security, and contract risks; never reject for cosmetic formatting or rigid template phrasing.
- Stop before any code write when the verdict is `Rejected`, or until the user explicitly confirms on `Approved with Reservations`.

## Output
Emit the verdict (`Approved`, `Approved with Reservations`, or `Rejected`), a concise list of blocking issues (if any), non-blocking reservations (if any), and the concrete next action.
