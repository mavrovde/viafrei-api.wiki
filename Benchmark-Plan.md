# Benchmark Plan

The stack decision between Go and Rust is made on evidence. This page describes the benchmark that provides it. **It has not been run yet**; results will be published here and committed to the repository when it has.

## Principles

- **Never against production.** A throwaway PostGIS database with production-shaped **fixtures**: one time partition of road situations, plus the charging and place views.
- **Equal constraints.** Each candidate runs in a container limited to one CPU and 128 MiB of memory, with a database pool of four connections.
- **Separate load generator.** k6 in its own container.
- **Repeatable.** One script runs everything and writes a dated JSON result file; anyone can rerun it.

## The two queries

1. **Charging stations within a radius**, nearest first (spatial index), returned as GeoJSON.
2. **Situations on one motorway in a six-hour window**, on time-partitioned data, with a cursor.

## Checks and thresholds

| # | Question | Pass threshold | What it decides |
|---|---|---|---|
| 1 | **Cancellation:** a stub that sleeps for five seconds must answer within 2 s + 50 ms, and the database backend must be idle within 200 ms, on the timeout path **and** the client-disconnect path; 1 000 iterations without ever reusing a poisoned connection | 100 % | Go's native cancel vs Rust's cancel guard; Rust fails if any iteration leaks |
| 2 | **Latency:** p50, p95 and p99 for both queries at three load steps, from light to well above the expected early load | p95 within the budgets on [[Performance and Caching|Performance-and-Caching]]; 0 % errors | both are expected to pass; a gap matters only if a budget is breached |
| 3 | **Overload:** a small steady critical stream plus a bulk flood far above capacity, with the pool reduced to two | critical p95 within budget; bulk answered with `429` and `Retry-After`; nothing past 2 s | the admission controller in each language |
| 4 | **Footprint:** resident memory idle and under the highest load step; cold start; image size | Go ≤ 64 MB, Rust ≤ 48 MB under load; start under 1 s | whether Go's garbage collector is comfortable under a 128 MiB limit |
| 5 | **Round trips:** one batched round trip with the timeout setting vs an explicit transaction | ≤ 0.3 ms difference at p50 | the design of the query-execution helper |
| 6 | **Caching:** `304` rate on repeated polls; single-flight under 50 concurrent identical requests | `304` ≥ 95 %; exactly one database query | the caching design |
| 7 | **Agent productivity:** one AI agent implements a third feature (refuel near a point) end to end in each skeleton: adapter, mapping, use case, DTO, OpenAPI, tests | wall time, compile-and-fix iterations, review findings | the effort estimates and the fluency risk |
| 8 | **CI time to green**, cold and warm cache | recorded | operating cost |

All thresholds are **design targets** chosen before the run.

## Decision rule

Pick **Go** unless it fails check 1, 2 or 4 where Rust passes, or check 7 shows Rust's agent velocity within 15 % of Go's. See [[Go vs Rust|Go-vs-Rust]].

## TypeScript baseline

When the evaluation still included TypeScript, the plan also ran Fastify and Hono, with PostgREST as a no-code baseline. Those runs are optional now; they may be included for context, but they do not affect the Go-or-Rust decision.

## After the decision

The benchmark scripts stay in the repository. The latency budgets become a CI leg that asserts them on fixtures, and the overload scenario becomes the acceptance test for priority admission. See [[Testing and Quality|Testing-and-Quality]].
