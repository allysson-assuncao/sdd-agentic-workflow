# Stack-Adapted Performance & Resource Test Plan Guide

Use this guide when `agentic-quality-assessment` finds **no bottlenecks** (`PASS`) or needs regression tests to verify bottleneck remediations. Always match the project's existing stack and request user authorization before adding any new dependency.

---

## 1. Tooling Matrix by Stack

| Stack | HTTP / API Load Test | Microbenchmark / Hot-Path | Memory / Query / Resource Assertions |
|-------|----------------------|---------------------------|--------------------------------------|
| **Java / Spring Boot** | Gatling, k6, JMeter | JMH (`jmh-core`), JUnit 5 (timed/repeated benchmarks) | JUnit 5 + Testcontainers (if containerized), Hibernate `Statistics` query-count assert, Micrometer/JVM heap & GC assertions |
| **Node.js / TypeScript** | k6, Artillery, Autocannon | Vitest `bench` / `tinybench` | Testcontainers (if containerized), `process.memoryUsage()` / `--expose-gc` leak checks, Prisma/ORM query counter |
| **Python (FastAPI/Django)** | Locust, k6 | `pytest-benchmark` | Testcontainers (if containerized), `tracemalloc` allocation bounds, `assertNumQueries` / SQLAlchemy event counter |
| **Go** | k6, vegeta | `go test -bench -benchmem` | `testcontainers-go` (if containerized), `pprof` heap/goroutine leak checks (`goleak`), `B/op` & `allocs/op` budgets |
| **.NET / C#** | k6, NBomber | BenchmarkDotNet | Testcontainers for .NET (if containerized), `GC.GetTotalAllocatedBytes()`, EF Core query interceptor count |

---

## 2. Minimum Recommended Test Scenarios

1. **Baseline Load Test (p95 / p99 & Error Rate):**
   - Ramp up to expected peak RPS + 50% headroom on the inspected hot-path endpoints.
   - Assert `p95` latency, `p99` latency, and `0%` / `< 0.5%` 5xx error rate.
2. **Soak / Resource Leak Test:**
   - Sustained moderate load over a fixed window (or repeated iterations in unit/integration tests) asserting bounded heap/RSS memory, zero unclosed connections/goroutines/threads, and stable response times.
3. **Query & Payload Budget Test:**
   - Assert constant query count $O(1)$ per paginated list request (detecting N+1 regressions) and enforce max payload/page-size rejection (`400`/`413`).
4. **Resilience / Timeout Test:**
   - Simulate slow downstream dependency (using mock/WireMock/nock) and verify configured client timeout and circuit breaker trip within budget.
5. **Containerized Integration & Resource Test (when `Dockerfile` / `docker-compose` is present):**
   - Use **Testcontainers** against ephemeral real dependencies (DB, Redis, Kafka/RabbitMQ) to validate connection-pool behavior, query budgets, serialization/deserialization overhead, and container startup/readiness without mocking away I/O bottlenecks.

---

## 3. Approval-Gated Scaffolding Checklist

Before generating any test files:
1. Confirm whether the target tool is already in `package.json` / `pom.xml` / `pyproject.toml` / `go.mod`.
2. If a new dev/test dependency is needed, ask explicit user authorization first.
3. Present the exact file paths to be created and wait for user confirmation (`yes`).
