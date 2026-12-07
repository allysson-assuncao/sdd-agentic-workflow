---
name: sdd-spec-archive
description: Close a completed openspec/changes/<change-id>/ by checking tasks, merging spec deltas into openspec/specs/, and archiving to openspec/archive/ (or deleting when relying on Git history).
---

# sdd-spec-archive

## Scope
Verify task completion, consolidate change specifications into canonical living specs under `openspec/specs/`, and close `openspec/changes/<change-id>/`.

## Workflow
1. Identify `<change-id>` and verify `openspec/changes/<change-id>/` and `openspec/specs/` exist. Stop if missing.
2. Read `openspec/changes/<change-id>/tasks.md` and inspect unchecked tasks (`- [ ]`):
   - If unchecked tasks remain, list them and ask the user whether to finish them first or apply an explicit override (recording deferred or split items in the closure summary).
   - Proceed only when all tasks are `[x]` or the user explicitly confirms an override.
3. Consolidate every file under `openspec/changes/<change-id>/specs/` (skip if empty):
   - For a new domain file (not ending in `-delta.md`): check conformance with `../sdd-init/resources/spec-template.md`, ask confirmation if `openspec/specs/<filename>` already exists, and write `openspec/specs/<filename>`.
   - For a delta file (`*-delta.md`): locate target `openspec/specs/<target>.md`, semantically merge updates in present tense, remove change-scoped phrasing, bump `version`, and append a revision entry with `<change-id>`. If the target does not exist, convert the delta into a canonical spec without `-delta`.
4. Scan `openspec/specs/` and verify zero files end in `-delta.md`. If any exist, remove them and alert the user before closing.
5. Close `openspec/changes/<change-id>/`:
   - Default (archive mode): ensure `openspec/archive/` exists and move `openspec/changes/<change-id>/` to `openspec/archive/<YYYYMMDDTHHMMSSZ>-<change-id>/`.
   - Optional (Git-first delete mode): only when explicitly requested by the user, delete `openspec/changes/<change-id>/` after spec consolidation, relying on Git history for change records.

## Rules
- Never copy or write `*-delta.md` files into `openspec/specs/`.
- Never bypass unchecked tasks without explicit user confirmation.
- Never delete `openspec/changes/<change-id>/` instead of archiving unless the user explicitly chooses Git-first deletion.
- Do not modify files in `openspec/specs/` unrelated to this change.

## Output
Report consolidated files in `openspec/specs/`, any deferred tasks accepted via override, and the final closure outcome (archive path or Git-first deletion).

## Resources
- `../sdd-init/resources/spec-template.md` — Canonical living spec template for new domains and delta conversions.
