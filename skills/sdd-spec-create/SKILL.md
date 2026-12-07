---
name: sdd-spec-create
description: Scaffold an isolated openspec/changes/<change-id>/ proposal, task checklist, and optional spec deltas. Use when starting a structural feature or architectural change in an SDD workspace.
---

# sdd-spec-create

## Scope
Open a new change folder under `openspec/changes/<change-id>/` containing `proposal.md`, `tasks.md`, and `specs/` without starting code implementation.

## Workflow
1. Verify `openspec/changes/` exists. If missing, instruct the user to run `sdd-init` and stop.
2. Obtain and validate `<change-id>`: lowercase kebab-case, starts with a letter, unique in `openspec/changes/`. Suggest a corrected slug if invalid.
3. Map impacted files proportionally:
   - Skip codebase scanning if impacted files are already mapped in the conversation.
   - Read target files directly when scope is small and localized.
   - Invoke native `research` only for broad or multi-module impact scans.
4. Present a concise creation summary (`<change-id>`, files to scaffold, and detected spec targets) and wait for user confirmation.
5. Create `openspec/changes/<change-id>/` and `openspec/changes/<change-id>/specs/`.
6. Read `resources/proposal-template.md` and `resources/tasks-template.md` relative to this `SKILL.md`, populate `proposal.md` and `tasks.md` with `<change-id>`, ISO date, and mapped context.
7. Optionally scaffold `specs/` stubs when canonical specs are affected:
   - For updates to an existing `openspec/specs/<target>.md`, create `openspec/changes/<change-id>/specs/<target>-delta.md`.
   - For a new domain, create `openspec/changes/<change-id>/specs/<new-domain>.md` following `../sdd-init/resources/spec-template.md`.

## Rules
- Do not write or edit production code during this skill.
- Resolve `resources/` paths relative to this `SKILL.md` directory, never relative to the target workspace.
- Never place `*-delta.md` files inside `openspec/specs/`.

## Output
List the created files under `openspec/changes/<change-id>/` and recommend completing `proposal.md`, running `sdd-spec-validate`, and obtaining approval before implementation.

## Resources
- `resources/proposal-template.md` — Lean change proposal template.
- `resources/tasks-template.md` — Change task checklist template.
- `../sdd-init/resources/spec-template.md` — Canonical living spec template for new domains.
