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
| Stack decision | **Pending** among Go, Rust and TypeScript. Go and Rust are the owner's preferred candidates; the comparison recommends Go; the [[Benchmark Plan|Benchmark-Plan]] decides |
| Benchmark | **Not run yet** |
| Technical specification | **Drafted** (revision 1): [[Technical Specification|Technical-Specification]], with open questions for the owner |
| Logical data model | **Drafted**: [[Data Model|Data-Model]] with a page per domain, the [[Data Dictionary|Data-Dictionary]] and the [[API to data mapping|Data-Model-Mapping]]; logical names only, never a copy of storage |
| Testing strategy and test plans | **Drafted**: [[Testing Strategy|Testing-Strategy]] and a [[Test Plan|Test-Plan]] section per milestone; the test infrastructure is planned in issues #13 to #20; no test has run yet |
| Licence matrix for the API | **Pending review**; until it is signed off, the licence gate denies by default |
| Code | **None yet** |
| Public endpoint | **None yet** |

There is **no running ViaFrei API** at this time. Nothing on these pages is a measurement of one. ViaFrei's data is available today through its MCP server for AI assistants and on [viafrei.de](https://viafrei.de).

## Open decisions

1. **Language:** Go, Rust or TypeScript. Go and Rust are the preferred candidates; TypeScript is evaluated in full as the third (see [[Stack Comparison|Stack-Comparison]]).
2. **Where the access store lives:** a separate store in the same database cluster, owned by the API repository (the working assumption), or a separate small database.
3. **Plans and defaults:** whether there is a free public tier, and the default limits of each plan.
4. **Deployment timing:** start on the current shared host with a tight memory limit, or wait for a dedicated host.
5. **The licence matrix:** for each source family, whether it may be served over the API, to which use classes, and with which conditions.
6. **The public host name**: `api.viafrei.de` is recommended, with the version in the path. See [[API Address|API-Address]].

## What happens next

Phase 0 on the [[Roadmap|Roadmap]]: run the benchmark, publish the decision record, review the licence matrix. Then the skeleton.
