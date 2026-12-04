---
name: agentic-quality-assessment
description: >-
  Post-implementation and project-wide code quality, performance bottleneck,
  resource consumption, and microservice resilience assessment skill. Built for
  umbrella microservice repositories: fans out read-only qa-perf-auditor
  subagents per service, checks cross-service blast radius and configs/infra,
  issues a Go-Live verdict, and proposes stack-adapted automated performance
  tests when no bottlenecks are found. Activate when the user asks to 'audit
  performance', 'check bottlenecks', 'run QA assessment', 'review post-implementation
  quality', or 'suggest performance tests'.
---

# agentic-quality-assessment — Microservice Quality & Performance Assessment

## Purpose
Assess code quality, performance bottlenecks, resource usage, and cross-service resilience in single or umbrella microservice repositories—both **post-implementation** (diff-scoped + blast radius) and as a **general audit**—without bloating the main session context. When no bottlenecks are found, propose automated performance and resource-consumption tests tailored to the project stack.

## Prerequisites
- Do NOT scan source files directly in the main session; always delegate code inspection to `qa-perf-auditor`, `tech-profiler`, and `sdd-code-explorer`.
- Resolve templates in `./resources/` relative to this `SKILL.md` directory, never relative to the target workspace root.
- Match the user's conversation language (e.g., `pt-BR` or English) in chat summaries and reports.

---

## Step 1 — Detect Mode, Governance & Target Scope

1. **Governance Mode:** Check whether `openspec/` exists in the workspace root (`Strict SDD` vs. `Adaptive Non-SDD`).
2. **Umbrella Microservice Discovery:** Use `list_dir` at the workspace root (or `git status -s` / `git diff --name-only` via `run_command` for post-implementation scope) to identify services/modules.
   - Validate all target paths resolve inside the workspace root; reject path-traversal attempts.
3. **Select Assessment Mode (Auto-Detect or Confirm):**
   - **Post-Implementation Mode** (default when uncommitted/recent branch changes exist): Scope to modified services and changed files/symbols from `git diff`.
   - **General Audit Mode** (when no diff exists or user requests a full/targeted audit): Ask the user whether to audit **specific target services** or the **entire umbrella repository** if there are more than 3 services.

---

## Step 2 — Stack & SLA/Budget Profiling

1. Invoke `tech-profiler` via `invoke_subagent` (if stack context is not yet known) to identify languages, frameworks, data stores, test runners, and `openspec/specs/sdd-stack-contract.md` constraints.
2. Check if optional performance/resource budgets are declared in `openspec/specs/sdd-stack-contract.md` or `.qa-budget.json` (e.g., p95 latency target, max queries/request, memory limits).

---

## Step 3 — Parallel Assessment Fan-Out & Blast-Radius

1. **Per-Service Quality & Performance Audit:**
   - For **1–3 target services**: launch `qa-perf-auditor` in parallel via `invoke_subagent` (one per service/diff slice).
   - For **4+ target services**: prefer `run_workflow` to fan out `qa-perf-auditor` across services in parallel and aggregate their reports (or batch `invoke_subagent` calls if `run_workflow` is unavailable).
   - Pass each `qa-perf-auditor`: workspace root, target service path, mode (`post-implementation` or `general-audit`), changed files (if diff-scoped), stack profile, and optional SLA/budgets.
2. **Cross-Service Blast-Radius (Post-Implementation Mode):**
   - If the diff modifies an API endpoint, DTO/payload, message topic, or shared library, invoke `sdd-code-explorer` via `invoke_subagent` to locate all consumer/producer services in the umbrella repository and flag cascading fan-out, payload bloat, or contract/timeout risks.

---

## Step 4 — Aggregate Findings & Compute Go-Live Verdict

Aggregate all subagent reports into a prioritized findings matrix grouped by microservice and severity (`Critical`, `High`, `Medium`, `Low`), covering:
- **6 Audit Dimensions:** Database/I/O, Resource & Memory, Inter-Service Resilience, Code Quality & Complexity, Observability & Diagnostics, Hot-Path Security & Validation.
- **Config & Infra Checks:** Pool sizes, timeouts, `Dockerfile` / K8s CPU & memory limits.
- **Budget Compliance** and **Cross-Service Blast-Radius**.

Compute an objective **Go-Live / Merge Verdict**:
- **`FAIL`**: Any `Critical` finding, unmitigated cross-service breaking/cascading risk, or explicit SLA/budget breach.
- **`PASS WITH WARNINGS`**: No `Critical` findings, but one or more `High`/`Medium` findings or missing infra/resource limits.
- **`PASS`**: Zero `Critical`/`High`/`Medium` findings (only `Low` or no bottlenecks).

---

## Step 5 — Action Handoff & Shift-Left Performance Tests

### Case A — Bottlenecks Found (`FAIL` or `PASS WITH WARNINGS`)
- Present the findings matrix, verdict, and prioritized remediation hints in chat.
- **If `openspec/` exists (SDD Mode):** Recommend creating isolated fix proposals via `sdd-spec-create` or `sdd-bug-triage`. Do NOT mutate code before an approved spec.
- **If `openspec/` does not exist (Non-SDD Mode):** Offer to persist the report as `qa-assessment-<scope>.md` using `./resources/quality-assessment-report-template.md` and present a step-by-step Execution Plan for fixes (waiting for explicit user approval before editing files).

### Case B — No Bottlenecks Found (`PASS`, or Post-Fix Verification)
- Consult `./resources/perf-test-plan-guide.md` and the profiled stack from Step 2.
- Propose a **stack-adapted Automated Performance & Resource Test Plan** covering:
  - Load/stress tests for HTTP/gRPC/messaging endpoints (e.g., `k6`, `Gatling`, `Locust`, `Artillery`).
  - Microbenchmarks for CPU/allocation hot paths (e.g., `JMH`, `pytest-benchmark`, `vitest bench`, `go test -bench`).
  - Resource/memory leak & query-count assertions in integration tests.
- **Approval Gate:** Ask for explicit user approval (including authorization before adding any new dev/test dependencies) before scaffolding or running any test files.

---

## Rules
- NEVER read secrets (`.env`, private keys, credentials, tokens).
- NEVER fabricate `file:line` references or bottlenecks; report only verified subagent evidence.
- NEVER modify source files or scaffold tests without explicit user approval (and SDD spec approval when `openspec/` is present).
