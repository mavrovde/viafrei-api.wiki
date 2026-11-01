# Go vs Rust

This page has been replaced by **[[Stack Comparison|Stack-Comparison]]**, a three-way comparison of Go, Rust and TypeScript, criterion by criterion, with one endpoint written in all three languages, a weighted scoring table, a sensitivity analysis and the recommendation. It is kept so that existing links keep working.

## In brief

- Go and Rust remain the owner's **preferred candidates**; TypeScript is compared in full as the third candidate.
- **Go is recommended**: it is the only stack whose driver cancels server-side queries natively, and it leads the weighted scoring in every weighting tested.
- **Rust** is the choice if the benchmark shows Go breaching the memory or latency budgets where Rust meets them, or if its agent velocity comes within 15 % of Go's.
- **TypeScript** is chosen only if the choice is widened beyond the preferred candidates and it passes the cancellation, overload and footprint checks.
- The [[Benchmark Plan|Benchmark-Plan]] decides.

Details: [[Architecture: Go|Architecture-Go]] · [[Architecture: Rust|Architecture-Rust]] · [[Architecture: TypeScript|Architecture-TypeScript]].
