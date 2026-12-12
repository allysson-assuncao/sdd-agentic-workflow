# sdd-agentic-workflow (v5.0.0)

> Lean, workspace-scoped Spec-Driven Development (`openspec/`) plugin for **Google Antigravity**.

`sdd-agentic-workflow` (formerly `agentic-dev-workflow` / `sdd-scaffold-plugin`) provides formal `openspec/` specification governance exclusively for repositories that opt into it—without global rules, rigid locks, custom `flash` subagents, or synchronous hooks.

---

## Scope & Governance

### Workspace Rule (`rules/AGENTS.md`)

`rules/AGENTS.md` stays completely silent in repositories without `openspec/`. When `openspec/` exists at the workspace root, it enforces:

1. **Proportional Spec-First:** structural changes (new modules, public APIs, data schemas, cross-module features) require an active proposal in `openspec/changes/`; small fixes, local refactors, and explicit user opt-outs proceed directly without ceremony.
2. **Natural Exploration Scaling:** targeted files are read directly; broad multi-module scans delegate to Antigravity's native `research` subagent.
3. **Canonical Invariants:**
   - `openspec/specs/` holds canonical living specs only (`*-delta.md` files are forbidden there).
   - Spec updates flow through `openspec/changes/<change-id>/specs/` and consolidate via `sdd-spec-archive`.
   - `.agents/` holds agent configuration and `openspec/` holds specifications; never mix them.

### Bundled Skills (`skills/sdd-*`)

| Skill | Purpose |
| :--- | :--- |
| `sdd-init` | Creates `openspec/{specs,changes,archive}` and generates an auto-detected `openspec/specs/sdd-stack-contract.md`. |
| `sdd-spec-create` | Scaffolds `openspec/changes/<change-id>/` with lean `proposal.md`, `tasks.md`, and optional `specs/` deltas. |
| `sdd-spec-validate` | Runs a read-only, risk-focused readiness audit (`Approved`, `Approved with Reservations`, `Rejected`) without rigid formatting gates. |
| `sdd-spec-status` | Reports read-only progress and next actions for active changes in `openspec/changes/`. |
| `sdd-spec-archive` | Checks tasks (supporting explicit user override for deferred items), merges deltas into `openspec/specs/`, and archives to `openspec/archive/<UTC>-<id>/` (or deletes on explicit Git-first request). |

---

## Composition with `minimal-agentic-workflow`

`sdd-agentic-workflow` is designed to coexist with the global **`minimal-agentic-workflow`** plugin with zero name collisions:

- **`minimal-agentic-workflow` (Global — `~/.gemini/config/plugins/`):** general engineering capabilities (`bug-triage`, `clean-code`, `discovery-align`, `git-workflow`, `linguistic-economy`, `llm-authoring`, `ui-fundamentals`, `quality-audit`, `session-handoff`).
- **`sdd-agentic-workflow` (Workspace — `.agents/plugins/sdd-agentic-workflow/`):** `openspec/` lifecycle only, enabled strictly in repositories that need formal specification governance.

---

## Per-Workspace Installation

Antigravity enforces **workspace containment**: `.agents/plugins/` ignores external paths and symlinks pointing outside the repository root. Install `sdd-agentic-workflow` inside each opting-in repository.

### Recommended for Teams (Portable Core Git)

Add the plugin to a repository using core Git (`fetch` + `read-tree`, which works across every OS/Git installation without requiring the optional `git-subtree` contrib package; anyone cloning the repository gets it immediately without `--recursive`):

```bash
git fetch --depth=1 https://github.com/allysson-assuncao/sdd-agentic-workflow.git main
git read-tree --prefix=.agents/plugins/sdd-agentic-workflow/ -u FETCH_HEAD
git commit -m "chore(agents): add sdd-agentic-workflow workspace plugin"
```

Pull future updates:

```bash
git rm -rf .agents/plugins/sdd-agentic-workflow
git fetch --depth=1 https://github.com/allysson-assuncao/sdd-agentic-workflow.git main
git read-tree --prefix=.agents/plugins/sdd-agentic-workflow/ -u FETCH_HEAD
git commit -m "chore(agents): update sdd-agentic-workflow workspace plugin"
```

*(If your machine has `git-subtree` installed, `git subtree add/pull --prefix=.agents/plugins/sdd-agentic-workflow https://github.com/allysson-assuncao/sdd-agentic-workflow.git main --squash` achieves the same result.)*

### Local-Only Opt-In (Uncommitted)

To activate the plugin locally in a repository without committing it:

```bash
mkdir -p .agents/plugins/sdd-agentic-workflow
rsync -a --delete --exclude='.git' /path/to/sdd-agentic-workflow/ .agents/plugins/sdd-agentic-workflow/
echo ".agents/plugins/sdd-agentic-workflow/" >> .git/info/exclude
```

---

## Migration from `v4.0.0` (`agentic-dev-workflow`)

### Breaking Changes

1. **Plugin renamed to `sdd-agentic-workflow`:** remove legacy copies in `~/.gemini/config/plugins/agentic-dev-workflow`, `~/.gemini/config/plugins/sdd-scaffold-plugin`, or `<repo>/.agents/plugins/agentic-dev-workflow` so `sdd-*` skills and `rules/AGENTS.md` are not loaded twice.
2. **Removed non-SDD skills** (now owned by global `minimal-agentic-workflow`): `discovery-align`, `tech-research`, `sdd-prompt-craft`, `sdd-bug-triage`, `agentic-quality-assessment`.
3. **Removed `.agents/` meta-wizards** (covered by built-in `agy-customizations`, `plugin`, and `llm-authoring`): `sdd-skill-create`, `sdd-rule-create`, `sdd-agent-create`, `sdd-hook-create`, `sdd-mcp-create`.
4. **Removed custom `flash` subagents and hooks:** all 5 `agents/*.md` files, `hooks.json`, `scripts/*.mjs`, legacy `validate-v3.sh`, and the plugin's own historical `openspec/` folder were removed in favor of Antigravity's native `research` subagent, Orchestrator routing, and sandbox policies.

### Compatibility with Existing `openspec/` Projects

Existing `openspec/` directories (`specs/`, `changes/`, `archive/`, `sdd-stack-contract.md`) remain fully compatible:

- All five `sdd-*` skill names (`sdd-init`, `sdd-spec-create`, `sdd-spec-validate`, `sdd-spec-status`, `sdd-spec-archive`) are preserved.
- `sdd-spec-validate` evaluates existing proposals on real engineering/security risks rather than strict template syntax.
- `sdd-spec-archive` continues archiving to `openspec/archive/<UTC>-<id>/` by default while allowing explicit user overrides for deferred tasks and optional Git-first deletion.

---

## Validation

Validate the plugin locally against Antigravity's native loader:

```bash
agy plugin validate . --strict --json
```

Pull requests and pushes to `main` or `dev` also run automated structural, frontmatter, resource-link, and global-collision checks via [`.github/workflows/validate.yml`](./.github/workflows/validate.yml).
