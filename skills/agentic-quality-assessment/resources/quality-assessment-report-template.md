# QA & Performance Assessment Report: <Scope>

> **Date:** YYYY-MM-DD
> **Mode:** post-implementation | general-audit
> **Verdict:** PASS | PASS WITH WARNINGS | FAIL
> **Services Audited:** <list of services>

---

## 1. Executive Summary & Verdict

<!-- Summarize overall health, primary bottleneck themes, and verdict rationale. -->

| Service | Stack | Critical | High | Medium | Low | Verdict |
|---------|-------|----------|------|--------|-----|---------|
| `<service-a>` | `<stack>` | 0 | 0 | 0 | 0 | PASS |

---

## 2. Prioritized Findings Matrix

| ID | Service | Severity | Dimension | Location (`file:line`) | Issue & Evidence | Remediation Hint |
|----|---------|----------|-----------|------------------------|------------------|------------------|
| QA-01 | `<service>` | High | Database/I/O | `src/...:42` | `<verified issue>` | `<concrete fix>` |

---

## 3. Cross-Service Blast Radius & Config/Infra Observations

- **Contract / Consumer Impact:** <!-- Affected downstream/upstream services or "None" -->
- **Config & Infra Limits:** <!-- Pool sizes, timeouts, Dockerfile/K8s CPU & memory limits -->
- **Budget / SLA Compliance:** <!-- Comparison against sdd-stack-contract.md / .qa-budget.json or "No budget configured" -->

---

## 4. Automated Performance & Resource Test Plan

<!-- Recommended when no bottlenecks are found, or to validate remediations. -->

| Test Type | Target Hot Path | Recommended Tool | Assertions / Thresholds |
|-----------|-----------------|------------------|-------------------------|
| Load / Stress | `<endpoint/worker>` | `<k6 / Gatling / Locust>` | `p95 < 200ms`, `error_rate < 1%` |
| Microbenchmark | `<function/algorithm>` | `<JMH / pytest-benchmark / vitest bench>` | `ops/sec`, `alloc/op` |
| Resource / Leak | `<service/integration>` | `<native test runner + profiler>` | `heap growth`, `max SQL queries/req` |
