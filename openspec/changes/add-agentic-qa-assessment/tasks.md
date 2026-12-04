# Tasks: Add Agentic Quality Assessment Skill

> **Change ID:** `add-agentic-qa-assessment`
> **Linked Proposal:** [proposal.md](./proposal.md)
> **Status:** in-progress
>
> All tasks must be `[x]` before this change can be archived via `sdd-spec-archive`.

---

## Implementation Tasks

- [x] Create read-only subagent `agents/qa-perf-auditor.md` with 6-dimension audit rubric, config/infra checks, and secret-isolation rules
- [x] Create skill `skills/agentic-quality-assessment/SKILL.md` with dual-mode scope detection, parallel fan-out, verdict logic, SDD/non-SDD handoff, and shift-left perf test recommendation
- [x] Create skill templates under `skills/agentic-quality-assessment/resources/` (assessment report template and stack-adapted performance test plan guide)
- [x] Update `plugin.json`, `README.md`, and any affected plugin manifests/docs to register `agentic-quality-assessment` and `qa-perf-auditor`

## Test Tasks

- [x] Update/run plugin validation checks (`validate-v3.sh` or equivalent) to verify the new skill and subagent frontmatter and resource links
- [x] Verify security guardrails (`TE-01`): confirm `agents/qa-perf-auditor.md` uses a strictly read-only toolset (`read_file`, `grep_search`, `find_by_name`, `list_dir`, `send_message`) and enforces secret-isolation and scope path-validation rules
- [x] Verify proposal and specs pass `sdd-spec-validate` before implementation

## Documentation Tasks

- [x] Document `agentic-quality-assessment` and `qa-perf-auditor` in `README.md`
- [x] Populate canonical spec stub `openspec/changes/add-agentic-qa-assessment/specs/qa-assessment.md` (without `-delta.md` suffix)

## Review Gate

- [x] All implementation tasks complete
- [x] All tests passing
- [x] Proposal acceptance criteria verified
- [x] Ready for `sdd-spec-archive`
