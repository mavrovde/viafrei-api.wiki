# Project Status

An honest summary of where the project stands. This page is updated whenever the state changes.

## Today

| Area | State |
|---|---|
| Vision, principles, scope | **Written** (these pages) |
| Domain model and endpoint plan | **Drafted**; to be reviewed before implementation |
| Architecture (language-neutral) | **Drafted** |
| Technology evaluation | **Done**: every group evaluated, with verdicts |
| Go, Rust and TypeScript architectures | **Drafted**, at the same depth, compared on [[Stack Comparison|Stack-Comparison]] |
| Stack decision | **Taken: Go** ([[ADR-0001|Spec-Architecture-Decisions]], accepted 2026-11-01). The benchmark remains its validation |
| Benchmark | **Not run yet** |
| Technical specification | **Drafted** (revision 1): [[Technical Specification|Technical-Specification]], with open questions for the owner |
| Logical data model | **Drafted**: [[Data Model|Data-Model]] with a page per domain, the [[Data Dictionary|Data-Dictionary]] and the [[API to data mapping|Data-Model-Mapping]]; logical names only, never a copy of storage |
| Testing strategy and test plans | **Drafted**: [[Testing Strategy|Testing-Strategy]] and a [[Test Plan|Test-Plan]] section per milestone. In 0.2.0: unit, handler and integration tests run in CI, statement coverage is gated at 100 % per package, and a requirement report maps tests to requirement IDs; the rest of the test infrastructure follows in #15 to #20 |
| Licence matrix for the API | **Pending review**; until it is signed off, the licence gate denies by default |
| Code | **Milestone 0.2.0 in review** (pull requests #23 to #28, not merged): service skeleton and configuration layer, synthetic fixture generator, container image and local stack, CI and release process, security checks, requirement report. See [[Container and Deployment|Container-and-Deployment]] and [[Release Process|Release-Process]] |
| Public endpoint | **None yet** |

There is **no running ViaFrei API** at this time. Nothing on these pages is a measurement of one. ViaFrei's data is available today through its MCP server for AI assistants and on [viafrei.de](https://viafrei.de).

## Open decisions

1. **Where the access store lives:** a separate store in the same database cluster, owned by the API repository (the working assumption), or a separate small database.
2. **Plans and defaults:** whether there is a free public tier, and the default limits of each plan.
3. **Deployment timing:** start on the current shared host with a tight memory limit, or wait for a dedicated host.
4. **The licence matrix:** for each source family, whether it may be served over the API, to which use classes, and with which conditions.
5. **The public host name**: `api.viafrei.de` is recommended, with the version in the path. See [[API Address|API-Address]].

## What happens next

Phase 1 on the [[Roadmap|Roadmap]]: review and merge milestone 0.2.0, run the benchmark as the validation of ADR-0001, review the licence matrix. Then phase 2, the contract and version sync.
