# Spec: Test Strategy

Part of the [[Technical Specification|Technical-Specification]]. Requirement prefix: **TST**. Extends [[Testing and Quality|Testing-and-Quality]]; acceptance and conformance are on [[Spec: Conformance and Acceptance|Spec-Conformance-and-Acceptance]].

A firm rule: **tests never call a live data provider and never run against production.** All tests use fixtures, throwaway databases and generated keys.

## 1. The pyramid

```mermaid
flowchart TB
  E2E[End to end: container against a fixture database<br/>few, slow, release gate]
  CON[Contract: OpenAPI conformance, MCP parity, executed examples]
  INT[Integration: storage mapping, roles, cancellation, query plans]
  UNIT[Unit and property: domain, gate, limits, parsers<br/>many, fast]
  E2E --- CON --- INT --- UNIT
```

| Layer | Share of tests (guideline) | Runs |
|---|---|---|
| Unit and property-based | about 70 % | every push |
| Integration (throwaway PostGIS from the contract stub) | about 20 % | every push |
| Contract and parity | about 8 % | every push |
| End to end, load, soak, chaos | about 2 % | pull request smoke, nightly full |

## 2. Techniques

| Technique | Applied to | Target |
|---|---|---|
| Example-based unit tests | every domain rule | each rule has positive and negative cases |
| Property-based tests | kilometre arithmetic, area bounds, price ordering, cursor round-trip, Berlin rendering across daylight-saving changes, the licence gate over plan × family × acceptance | generators cover boundaries; shrinking enabled |
| Contract tests | every recorded response validated against the OpenAPI document; schema-driven generated requests against the running container | zero failures |
| MCP parity | each feature with a counterpart, on shared fixtures | 100 % fact equality |
| Fuzzing | cursor, key, polyline, location, `fields`, `lang` parsers and the configuration loader | no crash; tamper refusal; a short run per pull request, a long run nightly |
| Load | the latency budgets per endpoint class and the overload scenario | NFR-PERF-003, RATE-017 |
| Soak | design load for 1 hour on a test stack | no memory growth beyond 10 % after warm-up, no leaked connections, latency stable |
| Chaos | storage killed, storage slowed, access store down, permits exhausted, clock skew, instance killed mid-request | behaviour per NFR-RES; no request past 2 s |
| Security tests | authentication matrix, gate matrix, log secrets sweep, header checks, TLS configuration scan, schema-driven negative testing | SEC, NFR-SEC |
| Mutation testing | domain, access and admission code | mutation score ≥ 80 % on changed code |
| Accessibility | documentation portal | WCAG 2.2 AA automated checks, plus a manual check per minor |

## Requirements

| ID | Requirement | Verification |
|---|---|---|
| TST-001 | Line coverage MUST be at least 85 % overall and 95 % for domain, access and admission code; generated code is excluded. | Lint |
| TST-002 | Mutation score MUST be at least 80 % on changed domain, access and admission code per pull request, and at least 70 % overall per minor release. | Lint |
| TST-003 | Every bug fix MUST add a test that fails without the fix. | Review |
| TST-004 | Tests MUST be deterministic: no wall-clock dependency (an injectable clock), no network, no shared mutable state between tests, a fixed random seed printed on failure. | Review |
| TST-005 | Tests MUST cover the date boundaries: UTC midnight, Berlin midnight, both daylight-saving transitions, month and year ends. | Unit |
| TST-006 | The test pipeline MUST itself be tested: planted faults (a lint error, a failing test, a removed response member, a leaked key in a log) MUST each turn the pipeline red. | Ops |
| TST-007 | Soak and chaos runs MUST run nightly on a test stack and report into the release evidence. | Ops |
| TST-008 | Flaky tests MUST be quarantined within one day and fixed or deleted within one week; a quarantined test does not count toward coverage. | Ops |
| TST-009 | Fixtures MUST be production-shaped but synthetic or licence-clean, and MUST contain no personal data and no secret. | Review |
