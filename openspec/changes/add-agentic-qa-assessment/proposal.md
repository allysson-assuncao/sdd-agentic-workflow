# Proposal: Add Agentic Quality Assessment Skill

> **Change ID:** `add-agentic-qa-assessment`
> **Status:** draft
> **Author:** @jaca
> **Created:** 2026-12-04
> **Last Updated:** 2026-12-04

---

## Summary

Add a new `agentic-quality-assessment` skill and a dedicated read-only `qa-perf-auditor` subagent to the `agentic-dev-workflow` plugin to perform post-implementation and project-wide code quality and performance bottleneck assessments—especially tailored for umbrella microservice repositories. When no bottlenecks are found (or to validate remediations), the skill proposes stack-adapted automated performance and resource-consumption test plans and scaffolds them only after explicit user approval.

## Motivation

In umbrella microservice repositories, post-implementation reviews and periodic health checks often miss subtle performance, resource, and cross-service resilience issues (such as N+1 queries, blocking calls in reactive/async flows, unbounded caches/allocations, missing timeouts/circuit breakers, or missing container/pool limits). Scanning large multi-service repositories directly in the main session bloats the context window, and teams lack a standardized, SDD-integrated workflow that both diagnoses bottlenecks and drives shift-left automated performance testing when code looks clean.

## Scope

### In Scope
- New skill `skills/agentic-quality-assessment/SKILL.md` with supporting `resources/` templates (report template and performance test plan/scaffold guide).
- New read-only subagent `agents/qa-perf-auditor.md` for per-service static quality, performance, config/infra, and cross-service blast-radius auditing.
- Dual-mode scope detection:
  - **Post-implementation mode:** inspects `git diff` / active change scope and traces cross-service contract/consumer blast radius across the umbrella repo.
  - **General audit mode:** allows selecting target microservices or scanning the entire umbrella repository via parallel fan-out (`invoke_subagent` or `run_workflow` for many services).
- Six audit dimensions: Database/I/O, Resource & Memory, Inter-service Resilience, Code Quality & Complexity, Observability & Diagnostics, and Hot-Path Security & Validation.
- Umbrella-specific checks: Config & Infra inspection (`Dockerfile`, `docker-compose`, K8s/Helm, connection pools/timeouts), optional SLA/Budget thresholds (`sdd-stack-contract.md` or budget config), and an objective Go-Live/Merge verdict (`PASS`, `PASS WITH WARNINGS`, `FAIL`).
- Automated performance & resource-consumption test recommendation and approval-gated scaffolding when no bottlenecks are found (or post-fix).
- Dual-mode governance output: SDD handoff (`sdd-spec-create` / `sdd-bug-triage`) when `openspec/` exists, or `qa-assessment-<scope>.md` + Execution Plan in non-SDD workspaces.
- Updates to plugin documentation/manifests/validation scripts where applicable.

### Out of Scope
- Executing live production load tests or mutating runtime infrastructure automatically without user approval.
- Auto-fixing source code or auto-generating test files without an explicit user-approved Execution Plan / SDD spec.
- Adding external third-party runtime dependencies to target projects without user authorization.

## Proposed Solution

### Approach
1. **Dedicated Read-Only Auditor (`agents/qa-perf-auditor.md`):**
   - Configured with `subagent: true`, `mainAgent: false`, `model: flash`, `commandExecutionPolicy: sandbox`, and read-only tools (`read_file`, `grep_search`, `find_by_name`, `list_dir`, `send_message`).
   - Enforces secret-isolation rules (never reading `.env` secrets or credentials; only inspecting `.env.example`, `application.yml`, `Dockerfile`, K8s manifests, and source code).
   - Evaluates a single microservice (or diff slice) across all 6 dimensions + config/infra checks, returning a structured findings payload with severity (`Critical`, `High`, `Medium`, `Low`), exact `file:line` references, and remediation hints.
2. **Orchestration Skill (`skills/agentic-quality-assessment/SKILL.md`):**
   - **Step 1 — Scope & Mode Detection:** Detects `openspec/` presence (SDD vs. non-SDD), identifies microservices in the umbrella repo, and determines **Post-Implementation** (via git diff / active change) vs. **General Audit** (user-selected services or full umbrella).
   - **Step 2 — Stack & Budget Profiling:** Invokes `tech-profiler` (if needed) and checks `sdd-stack-contract.md` or optional budget thresholds (e.g., target p95, max queries/req, memory limits).
   - **Step 3 — Parallel Assessment Fan-Out:** Delegates per-service analysis to `qa-perf-auditor` via parallel `invoke_subagent` calls (or `run_workflow` when scaling across many microservices), plus cross-service blast-radius checks via `sdd-code-explorer` when contracts/endpoints change.
   - **Step 4 — Aggregation & Verdict:** Aggregates findings into a prioritized matrix per microservice and computes the Go-Live/Merge verdict (`PASS`, `PASS WITH WARNINGS`, `FAIL`).
   - **Step 5 — Remediation or Shift-Left Performance Test Plan:**
     - If bottlenecks are found: in SDD mode, offers handoff to `sdd-spec-create` / `sdd-bug-triage`; in non-SDD mode, offers writing `qa-assessment-<scope>.md` and/or an Execution Plan.
     - If no bottlenecks are found (or alongside fixes): proposes a stack-adapted automated performance & resource test suite (e.g., k6/Gatling, JMH/`pytest-benchmark`/`vitest bench`, memory/leak assertions) and scaffolds test files only after explicit user approval.

### Impacted Files
<!-- Populated by sdd-code-explorer subagent. -->
| File | Change Type | Notes |
|------|-------------|-------|
| `agents/qa-perf-auditor.md` | Create | Read-only `flash` + `sandbox` subagent covering the 6 quality/performance dimensions, Config/Infra checks, and secret-isolation constraints. |
| `skills/agentic-quality-assessment/SKILL.md` | Create | Orchestration skill (< 500 lines) with dual-mode scope detection, stack/budget profiling, parallel fan-out, Go-Live verdict, SDD/non-SDD handoff, and approval-gated perf test scaffolding. |
| `skills/agentic-quality-assessment/resources/qa-assessment-report-template.md` | Create | Report template for non-SDD persistence (`qa-assessment-<scope>.md`). |
| `skills/agentic-quality-assessment/resources/perf-test-plan-guide.md` | Create | Stack-adapted automated performance & resource-consumption test plan and scaffolding guide. |
| `plugin.json` | Modify | Update `description` to include `agentic-quality-assessment` / `qa-perf-auditor` (keep `"version": "4.0.0"` aligned with `validate-v3.sh`). |
| `README.md` | Modify | Document `agentic-quality-assessment` and `qa-perf-auditor` under `## Bundled Customizations`. |
| `validate-v3.sh` | Modify | Add `agentic-quality-assessment`, `qa-perf-auditor`, and `resources/` checks to frontmatter, line-count, subagent, and resource assertions. |
| `openspec/changes/add-agentic-qa-assessment/specs/qa-assessment.md` | Create | New canonical living spec stub for the QA & performance assessment subsystem. |

### Data Model Changes (if applicable)
N/A — this change adds markdown-based skill/agent definitions, templates, and documentation/spec updates without database or runtime API schema changes.

## Acceptance Criteria

- [ ] **Given** an umbrella microservice repository with recent `git diff` changes **When** `agentic-quality-assessment` is invoked in post-implementation mode **Then** it delegates diff-scoped and cross-service blast-radius analysis to `qa-perf-auditor` and `sdd-code-explorer` without scanning source files directly in the main session.
- [ ] **Given** an umbrella microservice repository with multiple services **When** `agentic-quality-assessment` is invoked for a general audit **Then** it fans out per-service audits in parallel, covers all 6 quality/performance dimensions plus config/infra checks, and outputs a prioritized matrix with an objective `PASS` / `PASS WITH WARNINGS` / `FAIL` verdict.
- [ ] **Given** an audited scope where no performance bottlenecks are detected **When** the assessment finishes **Then** the skill proposes a stack-adapted automated performance and resource-consumption test plan and waits for explicit user confirmation before creating any test files.
- [ ] **Given** a workspace with `openspec/` vs. without `openspec/` **When** bottlenecks or test plans are approved for action **Then** the skill follows Dual-Mode Governance (handing off to `sdd-spec-create`/`sdd-bug-triage` in SDD mode, or generating `qa-assessment-<scope>.md` / Execution Plan in non-SDD mode).

## Defensive Security & Validation Considerations

### Input Validation
- Scope arguments (service names, paths, diff refs) must be validated against existing workspace directories; reject path-traversal attempts outside workspace root.

### Secret Isolation
- `qa-perf-auditor` and `agentic-quality-assessment` MUST NOT read or echo secrets from `.env`, private keys, credentials, or token files. Config inspection is restricted to non-secret templates/manifests (`.env.example`, `application.yml`, `Dockerfile`, `k8s/*.yaml`).

### Authorization & Authentication Impact
N/A — this change does not expose endpoints or modify auth logic.

### Other Security Risks
- Hot-path security checks (payload size limits, ReDoS, heavy/unsafe deserialization) are explicitly included as one of the 6 audit dimensions.
- No automatic execution of untrusted scripts or installation of external benchmarking tools without explicit user authorization.

## Testing Strategy & Shift-Left Plan

### Happy Path Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TP-01 | Validate plugin structure, frontmatter, and resource paths via `validate-v3.sh` (or updated validation checks) | Validation Script | All skill and agent checks pass with 0 errors |
| TP-02 | Verify `openspec/changes/add-agentic-qa-assessment/` passes `sdd-spec-validate` | SDD Audit | Verdict `Approved` |

### Edge Case & Failure Mode Tests
| Test ID | Scenario | Test Type | Expected Result |
|---------|----------|-----------|-----------------|
| TE-01 | Invoke `qa-perf-auditor` definition check for read-only toolset and secret-isolation rules | Static / Spec Check | No write/shell mutation tools granted; secret-isolation instructions present |
| TE-02 | Verify no `*-delta.md` or invalid spec structure in `openspec/specs/` | Validation Script | Canonical spec invariants preserved |

### Test Commands
- **Run tests:** `bash validate-v3.sh` (or PowerShell equivalent verification)
- **Coverage check:** N/A (markdown skill/agent plugin)

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| High token/time cost when auditing very large umbrella repos | Med | Med | Default to post-implementation diff scope; allow targeting specific services; fan out via `flash`-model `qa-perf-auditor` subagents |
| False positives in static performance heuristics | Med | Low | Require exact `file:line` evidence, confidence/severity grading, and user confirmation before any code/spec changes |
| Suggesting performance test tools incompatible with project stack | Low | Med | Always profile stack via `tech-profiler` / `sdd-stack-contract.md` first and ask user authorization before adding dependencies |

## Specification Changes & Delta Stubs

### `specs/qa-assessment.md`
- **Target Canonical Spec:** `openspec/specs/qa-assessment.md` (New Specification)
- **Summary of Updates:** Defines functional and non-functional requirements for `agentic-quality-assessment` and `qa-perf-auditor`, including dual-mode scope detection, 6-dimension audit coverage, umbrella microservice fan-out, Config/Infra & SLA/Budget checks, Go-Live verdict rules, and approval-gated shift-left performance test generation.

## References

- `rules/AGENTS.md` — Dual-Mode Governance & Mandatory Subagent Delegation
- `skills/sdd-skill-create/SKILL.md` — Skill scaffolding conventions
- `skills/sdd-agent-create/SKILL.md` — Subagent scaffolding conventions
