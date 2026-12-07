---
name: sdd-init
description: Initialize the openspec/ SDD workspace layout and generate an auto-detected sdd-stack-contract.md. Use when setting up Spec-Driven Development in a repository.
---

# sdd-init

## Scope
Create the `openspec/` directory hierarchy (`specs/`, `changes/`, `archive/`) and seed `openspec/specs/sdd-stack-contract.md` pre-filled from detected repository manifests.

## Workflow
1. Check whether `openspec/` exists at the workspace root. If it exists, warn the user and wait for explicit confirmation before creating or overwriting files.
2. Inspect root manifests (`package.json`, `pom.xml`, `build.gradle`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Dockerfile`, and CI configs) to detect language, runtime, framework, package manager, test/lint commands, and database tools.
3. Present a short execution summary listing directories to create and detected stack values; wait for user confirmation.
4. Create `openspec/specs/`, `openspec/changes/`, and `openspec/archive/`.
5. Read `resources/sdd-stack-contract.md` relative to this `SKILL.md` directory and write `openspec/specs/sdd-stack-contract.md` with detected values (`TBD` for unknown fields).

## Rules
- Resolve `resources/` paths relative to this `SKILL.md` file, never relative to the target workspace root.
- Do not create empty `.agents/` directories, `openspec/changes/_example/`, or `openspec/specs/_template.md` in the target workspace.
- Do not modify or overwrite existing workspace files without explicit user confirmation.

## Output
Report created directories, the generated `openspec/specs/sdd-stack-contract.md` path, any `TBD` fields requiring review, and the next step (`sdd-spec-create`).

## Resources
- `resources/sdd-stack-contract.md` — Stack contract template written to `openspec/specs/sdd-stack-contract.md`.
- `resources/spec-template.md` — Canonical living spec template used on demand by `sdd-spec-create` and `sdd-spec-archive`.
