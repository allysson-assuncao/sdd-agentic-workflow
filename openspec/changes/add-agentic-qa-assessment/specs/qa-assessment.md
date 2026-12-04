---
id: "qa-assessment"
title: "Agentic Quality & Performance Assessment"
version: "1.0.0"
status: "draft"
owners:
  - "@jaca"
scope:
  paths:
    - "skills/agentic-quality-assessment/**"
    - "agents/qa-perf-auditor.md"
resources:
  - "skills/agentic-quality-assessment/resources/qa-assessment-report-template.md"
  - "skills/agentic-quality-assessment/resources/perf-test-plan-guide.md"
---

# Agentic Quality & Performance Assessment — Living Specification

> This is the authoritative source of truth for this module's current functional state.
> Update this file only after merging a completed change from `openspec/changes/`.

---

## Context & Objectives

The `agentic-quality-assessment` subsystem provides post-implementation and project-wide code quality, performance, resource-consumption, and cross-service resilience auditing—especially tailored for umbrella microservice repositories. It delegates per-service static inspection to a read-only `qa-perf-auditor` subagent, prevents main-session context bloat, and drives shift-left automated performance testing when no bottlenecks are found.

## Functional Requirements

- **[RF-01]** Dual-Mode Scope Detection: Automatically distinguish **Post-Implementation** mode (scoped to `git diff` / active change + cross-service blast radius) and **General Audit** mode (user-selected microservices or full umbrella scan).
- **[RF-02]** Parallel Per-Service Delegation: Delegate microservice inspection to `qa-perf-auditor` via parallel `invoke_subagent` calls (or `run_workflow` for large microservice counts), never scanning source files directly in the main session.
- **[RF-03]** Six-Dimension Audit Coverage: Evaluate Database/I/O, Resource & Memory, Inter-service Resilience, Code Quality & Complexity, Observability & Diagnostics, and Hot-Path Security & Validation.
- **[RF-04]** Umbrella Config, Infra & Budget Checks: Inspect non-secret service configs and container/orchestration manifests (`Dockerfile`, `docker-compose`, K8s/Helm, connection pools/timeouts) and compare against optional SLA/budget thresholds in `sdd-stack-contract.md` or a budget file.
- **[RF-05]** Objective Verdict & Dual-Mode Governance: Output a prioritized findings matrix with an explicit `PASS` / `PASS WITH WARNINGS` / `FAIL` verdict, handing off to `sdd-spec-create`/`sdd-bug-triage` in `openspec/` workspaces or `qa-assessment-<scope>.md` + Execution Plan in non-SDD workspaces.
- **[RF-06]** Shift-Left Performance Test Recommendation: When no bottlenecks are found (or to validate fixes), propose a stack-adapted automated performance & resource-consumption test plan and scaffold test files only after explicit user approval.

## Non-Functional Requirements

- **[RNF-01]** `skills/agentic-quality-assessment/SKILL.md` must remain under 500 lines and resolve `./resources/` templates relative to the `SKILL.md` directory.
- **[RNF-02]** `agents/qa-perf-auditor.md` must use `subagent: true`, `mainAgent: false`, `model: flash`, `commandExecutionPolicy: sandbox`, read-only tools only, and strict secret-isolation rules.
- **[RNF-03]** Main session must never perform direct codebase scans or mutate source/test files without explicit user approval.

## Out of Scope

- Automated execution of destructive or live production load tests.
- Unapproved code modifications or unapproved dependency installations.

## Revision History

| Version | Date | Author | Summary |
|---------|------|--------|---------|
| 1.0.0 | 2026-12-04 | @jaca | Initial draft from add-agentic-qa-assessment |
