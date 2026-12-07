---
name: sdd-spec-status
description: Summarize active change proposals in openspec/changes/, task completion progress, and recommended next actions. Read-only.
---

# sdd-spec-status

## Scope
Scan `openspec/changes/` and report live progress and next actions for every active change without modifying files.

## Workflow
1. Verify `openspec/changes/` exists. If missing, instruct the user to run `sdd-init` and stop.
2. List active subdirectories in `openspec/changes/`. If none exist, report zero active changes and suggest `sdd-spec-create`.
3. For each `<change-id>`:
   - Check that `proposal.md` and `tasks.md` exist; flag missing files for repair.
   - Read title and `Status` from `proposal.md`.
   - Count completed (`- [x]`) and remaining (`- [ ]`) checkboxes in `tasks.md` and compute completion percentage.
4. Determine the next action per change:
   - Missing `proposal.md` or `tasks.md`: repair missing files.
   - Status `draft` at 0%: finish `proposal.md`.
   - Status `under-review` at 0%: run `sdd-spec-validate`.
   - Status `approved` at 0% or progress between 1% and 99%: implement remaining tasks.
   - Progress 100%: run `sdd-spec-archive`.

## Rules
- Operate strictly read-only; never modify files.
- Exclude historical entries under `openspec/archive/`.

## Output
Present a concise status summary per active change (change ID, status, completed/total tasks with percentage, and next action), followed by totals for active and archive-ready changes.
