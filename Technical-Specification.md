# Technical Specification

The normative, stack-independent specification of the ViaFrei API at `https://api.viafrei.de/v1`. It turns the design pages of this wiki into numbered, testable requirements. Where a design page and the specification differ, the specification applies and the design page has been updated to match.

**Status:** draft for review, revision 1. No implementation exists yet; every figure is a **design target or an assumption**, never a measurement. The implementation stack is open (ADR-0001, *proposed*).

## Reading order

1. [[Scope, Conventions and References|Spec-Scope-and-Conventions]], then [[Protocol|Spec-Protocol]] and [[Common Envelope|Spec-Common-Envelope]].
2. [[Resource Model|Spec-Resource-Model]] and the endpoint pages for the domain you need; the [[Data Model|Data-Model]] for the logical entities behind them.
3. [[Errors|Spec-Errors]], [[Authentication and Authorisation|Spec-Authentication-and-Authorisation]], [[Rate Limiting, Quotas and Priority|Spec-Rate-Limiting-and-Quotas]].
4. The quality, delivery and operations pages as your role needs them.

## Document map

### Interface

| Page | Prefix | Content |
|---|---|---|
| [[Scope, Conventions and References|Spec-Scope-and-Conventions]] | CONV | Scope, RFC 2119 language, ID scheme, specification terms, data conventions, normative references |
| [[Protocol|Spec-Protocol]] | PROT | HTTPS, methods, headers, content negotiation, caching and conditional requests, CORS, limits |
| [[Common Envelope|Spec-Common-Envelope]] | ENV | `data`, `meta`, `links`, freshness, attribution, notes, warnings, paging, geometry, deprecation signals |
| [[Resource Model|Spec-Resource-Model]] | FR-LOC, FR-GEN | Operation catalogue, location parameters, general rules |
| [[Endpoints, Places|Spec-Endpoints-Places]] | FR-PLACE | Places, addresses, points of interest, describe location |
| [[Endpoints, Roads|Spec-Endpoints-Roads]] | FR-ROAD | Motorway conditions, situations, roadworks ahead, history |
| [[Endpoints, Energy and Parking|Spec-Endpoints-Energy-and-Parking]] | FR-ENERGY, FR-PARK | Fuel, charging, hydrogen, parking |
| [[Endpoints, Public Transport and Accessibility|Spec-Endpoints-Transit-and-Accessibility]] | FR-TRANSIT, FR-ACCESS | Stops, departures, disruptions, station facilities |
| [[Endpoints, Weather Risk, Driving Rules and Composed Features|Spec-Endpoints-Weather-Rules-and-Composed]] | FR-WEATHER, FR-RULES, FR-BRIEF | Warnings, rules, route briefing |
| [[Service Endpoints|Spec-Endpoints-Service]] | FR-SVC | Health, readiness, meta, sources, OpenAPI document |
| [[Errors|Spec-Errors]] | ERR | RFC 9457 problems, the problem-type catalogue, retry guidance |
| [[Authentication and Authorisation|Spec-Authentication-and-Authorisation]] | SEC | Keys, scopes, use classes, licence gate, key lifecycle |
| [[Rate Limiting, Quotas and Priority|Spec-Rate-Limiting-and-Quotas]] | RATE | Per-IP and per-key limits, quotas, admission tiers, headers |
| [[Data Licensing and Attribution|Spec-Data-Licensing-and-Attribution]] | LIC | Attribution objects, share-alike, conditions, the licence matrix |
| [[Compatibility and Versioning|Spec-Compatibility-and-Versioning]] | VER | Majors, additive change, deprecation, sunset, beta |
| [[OpenAPI Skeleton|Spec-OpenAPI-Skeleton]] | — | An OpenAPI 3.1 excerpt with the shared components |

### Data model

| Page | Prefix | Content |
|---|---|---|
| [[Data Model|Data-Model]] | DM | The logical read model: conventions, retention classes, access paths, overview diagram |
| [[Places|Data-Model-Places]], [[Roads|Data-Model-Roads]], [[Energy|Data-Model-Energy]], [[Parking|Data-Model-Parking]], [[Transit|Data-Model-Transit]], [[Accessibility|Data-Model-Accessibility]], [[Weather|Data-Model-Weather]], [[Provenance|Data-Model-Provenance]] | — | One page per domain: entities, fields, keys, temporal behaviour, access paths, licence linkage |
| [[Mapping|Data-Model-Mapping]] | DM | API field to logical field traceability |
| [[Data Dictionary|Data-Dictionary]] | — | Every logical field and code list |

### Quality

| Page | Prefix | Content |
|---|---|---|
| [[Non-Functional Requirements|Spec-Non-Functional-Requirements]] | NFR-* | Performance, availability, capacity, size, freshness, scaling, resilience, observability, security, privacy, accessibility, i18n, maintainability, portability |
| [[Quality Scenarios|Spec-Quality-Scenarios]] | QAS-* | ISO/IEC 25010 quality attribute scenarios |
| [[Threat Model|Spec-Threat-Model]] | THR, TM | C4 context and container views, trust boundaries, STRIDE |
| [[Configuration Cross-Reference|Spec-Configuration-Cross-Reference]] | CFG | Configuration requirements and every limit mapped to its key |

### Delivery and operations

| Page | Prefix | Content |
|---|---|---|
| [[Architecture Decision Records|Spec-Architecture-Decisions]] | ADR | Template, index, ADR-0001 to ADR-0005 |
| [[Secure SDLC and Supply Chain|Spec-Secure-SDLC-and-Supply-Chain]] | SSC | NIST SSDF mapping, SLSA, SBOM, dependency and secret policy |
| [[Development Workflow|Spec-Development-Workflow]] | DEV | Branches, commits, reviews, Definition of Ready and Done |
| [[Test Strategy|Spec-Test-Strategy]] | TST | Test pyramid, techniques, quality bars; the normative summary of the testing document set |
| [[Conformance and Acceptance|Spec-Conformance-and-Acceptance]] | TEST | Conformance, verification methods, the endpoint Definition of Done |
| [[CI/CD and Release|Spec-CI-CD-and-Release]] | REL | Pipeline, environments, release and rollback, DORA targets |
| [[Operations|Spec-Operations]] | OPS | SLOs, error budget, alerting, runbooks, incidents, postmortems |
| [[Data Governance|Spec-Data-Governance]] | GOV | Classification, inventory, retention, GDPR records |
| [[API Lifecycle and Governance|Spec-API-Lifecycle-and-Governance]] | LCY | Lifecycle, style guide, OpenAPI lint ruleset |
| [[Developer Experience|Spec-Developer-Experience]] | DX | Documentation portal, sandbox, SDK policy, status page, support |
| [[Risks, Assumptions and Constraints|Spec-Risks-Assumptions-Constraints]] | CON, ASM, RISK | Constraints, assumptions, risk register |
| [[Traceability Matrix|Spec-Traceability-Matrix]] | — | Every requirement with its page, method, test level, test type and planned evidence (generated) |

### Testing (informative, elaborates TST and TEST)

The testing document set follows ISO/IEC/IEEE 29119-3 and uses ISTQB terms. It elaborates the TST and TEST rows above and never overrides them.

| Page | Content |
|---|---|
| [[Testing Strategy|Testing-Strategy]] | Goals, risk-based approach, principles, test levels and types, targets, flaky-test policy, gates, metrics, roles |
| [[Test Plan|Test-Plan]] | One section per milestone from 0.1.0 to the first public release: scope, requirement IDs, entry, exit, suspension and resumption criteria |
| [[Test Data Management|Test-Data-Management]] | The seeded synthetic fixture generator, profiles, edge cases, licences of sample data |
| [[Contract and Schema Testing|Contract-and-Schema-Testing]] | Two-way OpenAPI conformance, fuzzing, breaking-change detection, MCP parity |
| [[Performance Test Plan|Performance-Test-Plan]] | Load, stress, spike, soak and chaos after the stack decision; refines the [[Benchmark Plan|Benchmark-Plan]] |
| [[Security Test Plan|Security-Test-Plan]] | Authentication and licence gate matrices, leak tests, OWASP API Top 10 and THR mapping, scans |
| [[Test Environments and Quality Gates|Test-Environments-and-Quality-Gates]] | Environments and the gate per stage |
| [[Test Documentation Templates|Test-Documentation-Templates]] | Test case specification and test completion report templates |
| [[Defect Management|Defect-Management]] | Severity, priority, labels, lifecycle, regression rule |

Terms are defined in the [[Glossary|Glossary]] and, for specification terms, in [[Scope, Conventions and References|Spec-Scope-and-Conventions]] section 4.

## arc42 mapping

| arc42 section | Where |
|---|---|
| 1 Introduction and goals | [[Vision and Goals|Vision-and-Goals]], [[Quality Scenarios|Spec-Quality-Scenarios]] |
| 2 Constraints | [[Risks, Assumptions and Constraints|Spec-Risks-Assumptions-Constraints]] |
| 3 Context and scope | [[Scope, Conventions and References|Spec-Scope-and-Conventions]], [[Threat Model|Spec-Threat-Model]] (C4 context) |
| 4 Solution strategy | [[Principles|Principles]], [[Architecture Overview|Architecture-Overview]] |
| 5 Building block view | [[Architecture Overview|Architecture-Overview]], [[Threat Model|Spec-Threat-Model]] (C4 container), [[Data Model|Data-Model]] (information view) |
| 6 Runtime view | [[Protocol|Spec-Protocol]] (request sequence), [[Endpoints, Weather Risk, Driving Rules and Composed Features|Spec-Endpoints-Weather-Rules-and-Composed]] (composition) |
| 7 Deployment view | [[CI/CD and Release|Spec-CI-CD-and-Release]] (environments) |
| 8 Crosscutting concepts | [[Common Envelope|Spec-Common-Envelope]], [[Errors|Spec-Errors]], [[Authentication and Authorisation|Spec-Authentication-and-Authorisation]], [[Configuration Cross-Reference|Spec-Configuration-Cross-Reference]], [[Data Governance|Spec-Data-Governance]] |
| 9 Architecture decisions | [[Architecture Decision Records|Spec-Architecture-Decisions]] |
| 10 Quality requirements | [[Non-Functional Requirements|Spec-Non-Functional-Requirements]], [[Quality Scenarios|Spec-Quality-Scenarios]] |
| 11 Risks and technical debt | [[Risks, Assumptions and Constraints|Spec-Risks-Assumptions-Constraints]] |
| 12 Glossary | [[Glossary|Glossary]] |

## Context (C4 level 1)

```mermaid
flowchart LR
  C[API client: app, fleet system, research] -->|HTTPS with key| A[ViaFrei API]
  A -->|read-only role, read contract| S[(Platform storage, owned by the platform)]
  M[MCP server, same facts] --> S
  O[Operator] -->|admin on loopback| A
```

The API reads storage it does not own, through a published read contract; it writes only to its own access store (keys, plans, usage, audit). Container view and trust boundaries: [[Threat Model|Spec-Threat-Model]].

## Informative guides

The specification draws on, without claiming certification against: arc42 (structure), ISO/IEC 25010 (quality model), the C4 model (views), the Twelve-Factor App (configuration and processes), the Google SRE books (SLOs, error budgets, alerting, postmortems), OWASP ASVS and the OWASP API Security Top 10 (security requirements and tests), NIST SP 800-218 SSDF (secure development), SLSA (build provenance), OpenSSF Scorecard (repository hygiene), the Microsoft REST API Guidelines, Google AIPs and the Zalando RESTful API Guidelines (API style), Semantic Versioning, Conventional Commits, Keep a Changelog, and the DORA metrics (delivery performance). Normative references (RFCs and standards) are listed in [[Scope, Conventions and References|Spec-Scope-and-Conventions]] section 6.

## Requirement ID scheme

`<PREFIX>-<NNN>`, never reused; quality scenarios use `QAS-<ATTRIBUTE>-<NN>`; decision records use `ADR-<NNNN>`. Every requirement row names a verification method; the [[Traceability Matrix|Spec-Traceability-Matrix]] is generated from the rows. Details: [[Scope, Conventions and References|Spec-Scope-and-Conventions]] section 3.

## Changes to earlier design pages

The specification settled points the design pages had left open or stated differently. The design pages now match:

| Topic | Before | Now | Decision |
|---|---|---|---|
| Ambiguous place | `409 ambiguous-place` | `422 ambiguous-place`; `409` is not used | ADR-0003 |
| Instants | rendered in Europe/Berlin with an offset | UTC with `Z`, plus a `…Local` field in Europe/Berlin where people read it | ADR-0004 |
| Methods | `GET`, `HEAD`, `OPTIONS` | plus a safe query `POST` on long-route operations only | ADR-0005 |
| Page link | `meta.page.next` | `meta.page.nextCursor` and `links.next` | ENV-020 to ENV-026 |
| Language | `Accept-Language` | `lang` parameter overriding `Accept-Language` | PROT-025 |

## Open questions for the owner

1. Approve the safe query `POST` for long routes (ADR-0005), or keep `GET` only and cap route length lower.
2. Approve `422` instead of `409` for ambiguous places (ADR-0003).
3. Approve UTC instants with `…Local` companions (ADR-0004).
4. Route briefing by origin and destination without a road would need a routing engine, which is a non-goal; confirm.
5. The address of the sandbox instance and the status page.
6. Plan names, quotas and per-tier support targets; the SLO of 99.5 % on a single host first.
7. The signed-off licence matrix per source family and use class (LIC-009).
