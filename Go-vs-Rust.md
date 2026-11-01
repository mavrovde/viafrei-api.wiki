# Go vs Rust

The implementation language is the one open decision. Both designs share the same domain model, read contract, security model, orchestration, caching, configuration and API design; they differ only in stack, code layout, cancellation mechanics, tooling and effort. This page compares them and states the recommendation. The [[Benchmark Plan|Benchmark-Plan]] decides.

## Side by side

| Concern | Go | Rust |
|---|---|---|
| HTTP and OpenAPI 3.1 | `net/http` + chi + **huma v2**: code-first from types, RFC 9457 built in | axum + tower-http + **utoipa**: code-first from derives and attributes |
| PostgreSQL driver | **pgx v5**: sends a cancel request automatically when the context ends; batch pipeline | **tokio-postgres** + deadpool: explicit cancel token, racy by design, so a cancel guard plus discarding the connection |
| Typed queries against the contract | sqlc (mature, widely used) | clorinde (fork of cornucopia; smaller community) |
| Configuration | koanf + validator, YAML, docs by reflection | figment + a declaration table, TOML |
| Limits and admission | `x/time/rate` + own controller | governor (GCRA) + own controller; permit released on drop (leak-proof by construction) |
| Cache | otter | moka |
| **Server-side cancellation** | **native and simple** | works; needs the guard and a stress test |
| Memory (estimate) | 25–45 MB resident; 128 MiB limit | 10–30 MB resident; 64–96 MiB limit |
| Image | distroless static, ≤ 20 MB | scratch + musl + mimalloc, ≤ 15 MB |
| Throughput headroom | far beyond the expected need | far beyond the expected need |
| Cold CI build (estimate) | about a minute | several minutes with LTO |
| AI-agent fluency (judgement) | high: simple language, fast compile-and-fix loop, uniform idioms | good, but slower convergence on async, `Send`, trait objects and tower generics |
| Fuzzing | native `go test -fuzz` on the stable toolchain | cargo-fuzz (nightly toolchain); strong property testing with proptest |
| Type-level safety | good; nil and data races are caught by tests with the race detector | best: no nil, no data races at compile time; exhaustive enums suit total mapping tables |
| Relative effort (estimate) | baseline | roughly a fifth more |
| Main risks | huma's small maintainer team; garbage collection under a tight limit | racy cancel; maturity of clorinde and figment; agent velocity |

## Recommendation: Go

Both candidates meet every requirement. Under the design's load assumptions neither runtime is the bottleneck; **PostgreSQL is**. Within the owner's choice of Go or Rust, Go wins on the things that decide outcomes here:

1. **Native server-side cancellation** (pgx), which matters most given the 2 second rule and the shared database.
2. **The most mature code-first OpenAPI 3.1 and RFC 9457 stack** (huma) and contract-checked SQL (sqlc).
3. **Faster iteration** for the AI agents doing much of the work, and faster builds.
4. A footprint already small enough for a shared host.

Rust's additional savings (a few tens of MB of memory at most, a few MB of image) do not pay for its extra effort and the cancellation workaround.

**Choose Rust instead if** the benchmark shows Go breaching the memory or latency budgets where Rust meets them, or if compile-time guarantees are judged more valuable than delivery time.

## Decision rule

Pick Go **unless**:

- Go fails the cancellation, latency or memory checks of the benchmark where Rust passes, **or**
- the agent-productivity trial shows Rust's velocity within 15 % of Go's.

See [[Benchmark Plan|Benchmark-Plan]] for the checks and thresholds.

## What does not change with the choice

- The public API: paths, payloads, errors, headers, versioning.
- The domain model and the read contract.
- The licence gate, key format and security model.
- Tiers, admission, deadline and metering behaviour.
- Configuration key paths (only the file format and the environment nesting separator differ).
- The development process, CI checks and release flow.

Details: [[Architecture: Go|Architecture-Go]] · [[Architecture: Rust|Architecture-Rust]].
