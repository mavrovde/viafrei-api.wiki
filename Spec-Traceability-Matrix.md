# Spec: Traceability Matrix

Part of the [[Technical Specification|Technical-Specification]]. **Generated** from the requirement tables of every Spec page; do not edit by hand. Each row links a requirement to its page, its verification method (defined in [[Spec: Conformance and Acceptance|Spec-Conformance-and-Acceptance]]) and the planned evidence. Test names carry the requirement ID (TEST-001), so the CI requirement report (TEST-002) fills in the result column per release.

Architecture decisions (ADR-0001 onward) are records, not requirements, and are listed in [[Spec: Architecture Decisions|Spec-Architecture-Decisions]].

## Summary

| Prefix | Requirements |
|---|---|
| LCY | 8 |
| ADR | 5 |
| SEC | 24 |
| REL | 14 |
| ENV | 29 |
| VER | 9 |
| CFG | 8 |
| TEST | 12 |
| GOV | 8 |
| LIC | 12 |
| DX | 11 |
| DEV | 20 |
| FR-ENERGY | 7 |
| FR-PARK | 4 |
| FR-PLACE | 8 |
| FR-ROAD | 11 |
| FR-SVC | 6 |
| FR-TRANSIT | 7 |
| FR-ACCESS | 3 |
| FR-WEATHER | 4 |
| FR-RULES | 2 |
| FR-BRIEF | 8 |
| ERR | 12 |
| NFR-PERF | 6 |
| NFR-AVAIL | 5 |
| NFR-CAP | 3 |
| NFR-SIZE | 2 |
| NFR-FRESH | 4 |
| NFR-SCALE | 3 |
| NFR-RES | 8 |
| NFR-OBS | 7 |
| NFR-SEC | 6 |
| NFR-PRIV | 6 |
| NFR-A11Y | 2 |
| NFR-I18N | 2 |
| NFR-MAINT | 3 |
| NFR-PORT | 3 |
| NFR-TEST | 2 |
| OPS | 13 |
| PROT | 37 |
| QAS-PERF | 4 |
| QAS-REL | 5 |
| QAS-SEC | 5 |
| QAS-COMP | 2 |
| QAS-FUNC | 2 |
| QAS-INT | 2 |
| QAS-MAINT | 3 |
| QAS-FLEX | 2 |
| QAS-SAFE | 1 |
| QAS | 2 |
| RATE | 17 |
| FR-LOC | 7 |
| FR-GEN | 6 |
| CON | 10 |
| ASM | 8 |
| RISK | 14 |
| CONV | 13 |
| DM | 21 |
| SSC | 18 |
| TST | 9 |
| THR | 20 |
| TM | 3 |
| **Total** | **518** |

| Method | Requirements |
|---|---|
| Review | 100 |
| Handler | 79 |
| Unit | 58 |
| Ops | 50 |
| Contract | 48 |
| Lint | 38 |
| Security | 28 |
| Scenario | 26 |
| Threat | 20 |
| Load | 20 |
| Docs | 17 |
| Config | 15 |
| Mapping | 12 |
| Parity | 7 |

## Matrix


### API Lifecycle and Governance

Source: [[Spec: API Lifecycle and Governance|Spec-API-Lifecycle-and-Governance]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| LCY-001 | 2. Design-first | Review | recorded review | pending |
| LCY-002 | 2. Design-first | Lint | CI lint rule | pending |
| LCY-003 | 2. Design-first | Review | recorded review | pending |
| LCY-010 | 5. Governance | Lint | CI lint rule | pending |
| LCY-011 | 5. Governance | Review | recorded review | pending |
| LCY-012 | 5. Governance | Ops | operational evidence in the release | pending |
| LCY-013 | 5. Governance | Docs | documentation check in the release | pending |
| LCY-014 | 5. Governance | Contract | contract test tagged with the ID | pending |

### Architecture Decision Records

Source: [[Spec: Architecture Decision Records|Spec-Architecture-Decisions]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| ADR-001 | 1. Process | Review | recorded review | pending |
| ADR-002 | 1. Process | Lint | CI lint rule | pending |
| ADR-003 | 1. Process | Review | recorded review | pending |
| ADR-004 | 1. Process | Review | recorded review | pending |
| ADR-005 | 1. Process | Review | recorded review | pending |

### Authentication and Authorisation

Source: [[Spec: Authentication and Authorisation|Spec-Authentication-and-Authorisation]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| SEC-001 | 2. Presenting a key | Handler | handler test tagged with the ID | pending |
| SEC-002 | 2. Presenting a key | Security | security test tagged with the ID | pending |
| SEC-003 | 2. Presenting a key | Security | security test tagged with the ID | pending |
| SEC-004 | 2. Presenting a key | Handler | handler test tagged with the ID | pending |
| SEC-010 | 3. Storage of keys | Security | security test tagged with the ID | pending |
| SEC-011 | 3. Storage of keys | Unit | unit test tagged with the ID | pending |
| SEC-012 | 3. Storage of keys | Review | recorded review | pending |
| SEC-020 | 4. Plans, scopes, tiers and use classes | Contract | contract test tagged with the ID | pending |
| SEC-021 | 4. Plans, scopes, tiers and use classes | Review | recorded review | pending |
| SEC-022 | 4. Plans, scopes, tiers and use classes | Unit | unit test tagged with the ID | pending |
| SEC-030 | 5. The licence gate | Unit | unit test tagged with the ID | pending |
| SEC-031 | 5. The licence gate | Mapping | mapping golden test tagged with the ID | pending |
| SEC-032 | 5. The licence gate | Security | security test tagged with the ID | pending |
| SEC-033 | 5. The licence gate | Handler | handler test tagged with the ID | pending |
| SEC-034 | 5. The licence gate | Unit | unit test tagged with the ID | pending |
| SEC-040 | 6. Key lifecycle | Unit | unit test tagged with the ID | pending |
| SEC-041 | 6. Key lifecycle | Unit | unit test tagged with the ID | pending |
| SEC-042 | 6. Key lifecycle | Load | nightly load scenario tagged with the ID | pending |
| SEC-043 | 6. Key lifecycle | Handler | handler test tagged with the ID | pending |
| SEC-044 | 6. Key lifecycle | Unit | unit test tagged with the ID | pending |
| SEC-045 | 6. Key lifecycle | Security | security test tagged with the ID | pending |
| SEC-050 | 7. Abuse resistance | Unit | unit test tagged with the ID | pending |
| SEC-051 | 7. Abuse resistance | Load | nightly load scenario tagged with the ID | pending |
| SEC-052 | 7. Abuse resistance | Load | nightly load scenario tagged with the ID | pending |

### CI/CD and Release

Source: [[Spec: CI/CD and Release|Spec-CI-CD-and-Release]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| REL-001 | 3. Versions, notes and changelog | Lint | CI lint rule | pending |
| REL-002 | 3. Versions, notes and changelog | Lint | CI lint rule | pending |
| REL-003 | 3. Versions, notes and changelog | Ops | operational evidence in the release | pending |
| REL-004 | 3. Versions, notes and changelog | Ops | operational evidence in the release | pending |
| REL-005 | 4. Progressive delivery and rollback | Ops | operational evidence in the release | pending |
| REL-006 | 4. Progressive delivery and rollback | Ops | operational evidence in the release | pending |
| REL-007 | 4. Progressive delivery and rollback | Ops | operational evidence in the release | pending |
| REL-008 | 4. Progressive delivery and rollback | Review | recorded review | pending |
| REL-009 | 4. Progressive delivery and rollback | Ops | operational evidence in the release | pending |
| REL-010 | 5. Feature flags | Review | recorded review | pending |
| REL-011 | 5. Feature flags | Lint | CI lint rule | pending |
| REL-012 | 5. Feature flags | Handler | handler test tagged with the ID | pending |
| REL-013 | 6. Delivery metrics (DORA) | Ops | operational evidence in the release | pending |
| REL-014 | 6. Delivery metrics (DORA) | Ops | operational evidence in the release | pending |

### Common Envelope

Source: [[Spec: Common Envelope|Spec-Common-Envelope]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| ENV-001 | 1.4 Complete example | Contract | contract test tagged with the ID | pending |
| ENV-002 | 1.4 Complete example | Contract | contract test tagged with the ID | pending |
| ENV-003 | 1.4 Complete example | Contract | contract test tagged with the ID | pending |
| ENV-004 | 1.4 Complete example | Unit | unit test tagged with the ID | pending |
| ENV-005 | 1.4 Complete example | Handler | handler test tagged with the ID | pending |
| ENV-006 | 1.4 Complete example | Contract | contract test tagged with the ID | pending |
| ENV-010 | 2. GeoJSON variant | Contract | contract test tagged with the ID | pending |
| ENV-011 | 2. GeoJSON variant | Contract | contract test tagged with the ID | pending |
| ENV-012 | 2. GeoJSON variant | Handler | handler test tagged with the ID | pending |
| ENV-013 | 2. GeoJSON variant | Handler | handler test tagged with the ID | pending |
| ENV-020 | 3. Pagination | Contract | contract test tagged with the ID | pending |
| ENV-021 | 3. Pagination | Config | configuration coverage case | pending |
| ENV-022 | 3. Pagination | Unit | unit test tagged with the ID | pending |
| ENV-023 | 3. Pagination | Security | security test tagged with the ID | pending |
| ENV-024 | 3. Pagination | Handler | handler test tagged with the ID | pending |
| ENV-025 | 3. Pagination | Docs | documentation check in the release | pending |
| ENV-026 | 3. Pagination | Review | recorded review | pending |
| ENV-030 | 4. Filtering, sorting and field selection | Review | recorded review | pending |
| ENV-031 | 4. Filtering, sorting and field selection | Contract | contract test tagged with the ID | pending |
| ENV-032 | 4. Filtering, sorting and field selection | Handler | handler test tagged with the ID | pending |
| ENV-033 | 4. Filtering, sorting and field selection | Unit | unit test tagged with the ID | pending |
| ENV-040 | 5. Null, absent and empty | Contract | contract test tagged with the ID | pending |
| ENV-041 | 5. Null, absent and empty | Mapping | mapping golden test tagged with the ID | pending |
| ENV-042 | 5. Null, absent and empty | Contract | contract test tagged with the ID | pending |
| ENV-050 | 6. Enumerations and extensibility | Contract | contract test tagged with the ID | pending |
| ENV-051 | 6. Enumerations and extensibility | Mapping | mapping golden test tagged with the ID | pending |
| ENV-052 | 6. Enumerations and extensibility | Docs | documentation check in the release | pending |
| ENV-060 | 7. Deprecation signals | Handler | handler test tagged with the ID | pending |
| ENV-061 | 7. Deprecation signals | Contract | contract test tagged with the ID | pending |

### Compatibility and Versioning

Source: [[Spec: Compatibility and Versioning|Spec-Compatibility-and-Versioning]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| VER-001 | Requirements | Contract | contract test tagged with the ID | pending |
| VER-002 | Requirements | Lint | CI lint rule | pending |
| VER-003 | Requirements | Handler | handler test tagged with the ID | pending |
| VER-004 | Requirements | Handler | handler test tagged with the ID | pending |
| VER-005 | Requirements | Lint | CI lint rule | pending |
| VER-006 | Requirements | Contract | contract test tagged with the ID | pending |
| VER-007 | Requirements | Contract | contract test tagged with the ID | pending |
| VER-008 | Requirements | Docs | documentation check in the release | pending |
| VER-009 | Requirements | Handler | handler test tagged with the ID | pending |

### Configuration Cross-Reference

Source: [[Spec: Configuration Cross-Reference|Spec-Configuration-Cross-Reference]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| CFG-001 | Requirements | Lint | CI lint rule | pending |
| CFG-002 | Requirements | Config | configuration coverage case | pending |
| CFG-003 | Requirements | Config | configuration coverage case | pending |
| CFG-004 | Requirements | Config | configuration coverage case | pending |
| CFG-005 | Requirements | Docs | documentation check in the release | pending |
| CFG-006 | Requirements | Config | configuration coverage case | pending |
| CFG-007 | Requirements | Security | security test tagged with the ID | pending |
| CFG-008 | Requirements | Config | configuration coverage case | pending |

### Conformance and Acceptance

Source: [[Spec: Conformance and Acceptance|Spec-Conformance-and-Acceptance]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| TEST-001 | 3. Requirements | Lint | CI lint rule | pending |
| TEST-002 | 3. Requirements | Lint | CI lint rule | pending |
| TEST-003 | 3. Requirements | Contract | contract test tagged with the ID | pending |
| TEST-004 | 3. Requirements | Contract | contract test tagged with the ID | pending |
| TEST-005 | 3. Requirements | Unit | unit test tagged with the ID | pending |
| TEST-006 | 3. Requirements | Security | security test tagged with the ID | pending |
| TEST-007 | 3. Requirements | Load | nightly load scenario tagged with the ID | pending |
| TEST-008 | 3. Requirements | Security | security test tagged with the ID | pending |
| TEST-009 | 3. Requirements | Parity | parity case tagged with the ID | pending |
| TEST-010 | 3. Requirements | Review | recorded review | pending |
| TEST-011 | 3. Requirements | Review | recorded review | pending |
| TEST-012 | 3. Requirements | Review | recorded review | pending |

### Data Governance

Source: [[Spec: Data Governance|Spec-Data-Governance]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| GOV-001 | Requirements | Review | recorded review | pending |
| GOV-002 | Requirements | Ops | operational evidence in the release | pending |
| GOV-003 | Requirements | Review | recorded review | pending |
| GOV-004 | Requirements | Review | recorded review | pending |
| GOV-005 | Requirements | Ops | operational evidence in the release | pending |
| GOV-006 | Requirements | Ops | operational evidence in the release | pending |
| GOV-007 | Requirements | Unit | unit test tagged with the ID | pending |
| GOV-008 | Requirements | Review | recorded review | pending |

### Data Licensing and Attribution

Source: [[Spec: Data Licensing and Attribution|Spec-Data-Licensing-and-Attribution]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| LIC-001 | Requirements | Contract | contract test tagged with the ID | pending |
| LIC-002 | Requirements | Handler | handler test tagged with the ID | pending |
| LIC-003 | Requirements | Unit | unit test tagged with the ID | pending |
| LIC-004 | Requirements | Handler | handler test tagged with the ID | pending |
| LIC-005 | Requirements | Docs | documentation check in the release | pending |
| LIC-006 | Requirements | Security | security test tagged with the ID | pending |
| LIC-007 | Requirements | Docs | documentation check in the release | pending |
| LIC-008 | Requirements | Unit | unit test tagged with the ID | pending |
| LIC-009 | Requirements | Review | recorded review | pending |
| LIC-010 | Requirements | Lint | CI lint rule | pending |
| LIC-011 | Requirements | Review | recorded review | pending |
| LIC-012 | Requirements | Mapping | mapping golden test tagged with the ID | pending |

### Data Model

Source: [[Data Model|Data-Model]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| DM-001 | 7. Requirements | Review | recorded review | pending |
| DM-002 | 7. Requirements | Contract | contract test tagged with the ID | pending |
| DM-003 | 7. Requirements | Contract | contract test tagged with the ID | pending |
| DM-004 | 7. Requirements | Lint | CI lint rule | pending |
| DM-005 | 7. Requirements | Unit | unit test tagged with the ID | pending |
| DM-006 | 7. Requirements | Mapping | mapping golden test tagged with the ID | pending |
| DM-007 | 7. Requirements | Mapping | mapping golden test tagged with the ID | pending |
| DM-008 | 7. Requirements | Unit | unit test tagged with the ID | pending |
| DM-009 | 7. Requirements | Review | recorded review | pending |
| DM-010 | 7. Requirements | Handler | handler test tagged with the ID | pending |
| DM-011 | 7. Requirements | Contract | contract test tagged with the ID | pending |
| DM-012 | 7. Requirements | Mapping | mapping golden test tagged with the ID | pending |
| DM-013 | 7. Requirements | Mapping | mapping golden test tagged with the ID | pending |
| DM-014 | 7. Requirements | Review | recorded review | pending |
| DM-015 | 7. Requirements | Load | nightly load scenario tagged with the ID | pending |
| DM-016 | 7. Requirements | Contract | contract test tagged with the ID | pending |
| DM-017 | 7. Requirements | Contract | contract test tagged with the ID | pending |

### Data Model: Mapping

Source: [[Data Model: Mapping|Data-Model-Mapping]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| DM-018 | 9. Requirements | Lint | CI lint rule | pending |
| DM-019 | 9. Requirements | Review | recorded review | pending |
| DM-020 | 9. Requirements | Unit | unit test tagged with the ID | pending |
| DM-021 | 9. Requirements | Review | recorded review | pending |

### Developer Experience

Source: [[Spec: Developer Experience|Spec-Developer-Experience]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| DX-001 | 2. Sandbox and test keys | Ops | operational evidence in the release | pending |
| DX-002 | 2. Sandbox and test keys | Contract | contract test tagged with the ID | pending |
| DX-003 | 2. Sandbox and test keys | Docs | documentation check in the release | pending |
| DX-010 | 3. SDK policy | Docs | documentation check in the release | pending |
| DX-011 | 3. SDK policy | Lint | CI lint rule | pending |
| DX-012 | 3. SDK policy | Review | recorded review | pending |
| DX-020 | 4. Status page | Ops | operational evidence in the release | pending |
| DX-021 | 4. Status page | Ops | operational evidence in the release | pending |
| DX-030 | 5. Support and service levels per tier | Docs | documentation check in the release | pending |
| DX-031 | 5. Support and service levels per tier | Docs | documentation check in the release | pending |
| DX-032 | 5. Support and service levels per tier | Ops | operational evidence in the release | pending |

### Development Workflow

Source: [[Spec: Development Workflow|Spec-Development-Workflow]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| DEV-001 | 1. Branching | Review | recorded review | pending |
| DEV-002 | 1. Branching | Ops | operational evidence in the release | pending |
| DEV-003 | 1. Branching | Lint | CI lint rule | pending |
| DEV-004 | 1. Branching | Review | recorded review | pending |
| DEV-010 | 2. Review | Ops | operational evidence in the release | pending |
| DEV-011 | 2. Review | Review | recorded review | pending |
| DEV-012 | 2. Review | Review | recorded review | pending |
| DEV-013 | 2. Review | Ops | operational evidence in the release | pending |
| DEV-020 | 3. Required checks | Ops | operational evidence in the release | pending |
| DEV-021 | 3. Required checks | Lint | CI lint rule | pending |
| DEV-030 | 5. Definition of Done | Review | recorded review | pending |
| DEV-040 | 6. Coding standards (stack-neutral) | Lint | CI lint rule | pending |
| DEV-041 | 6. Coding standards (stack-neutral) | Lint | CI lint rule | pending |
| DEV-042 | 6. Coding standards (stack-neutral) | Review | recorded review | pending |
| DEV-043 | 6. Coding standards (stack-neutral) | Lint | CI lint rule | pending |
| DEV-044 | 6. Coding standards (stack-neutral) | Lint | CI lint rule | pending |
| DEV-045 | 6. Coding standards (stack-neutral) | Review | recorded review | pending |
| DEV-046 | 6. Coding standards (stack-neutral) | Lint | CI lint rule | pending |
| DEV-047 | 6. Coding standards (stack-neutral) | Review | recorded review | pending |
| DEV-048 | 6. Coding standards (stack-neutral) | Lint | CI lint rule | pending |

### Endpoints, Energy and Parking

Source: [[Spec: Endpoints, Energy and Parking|Spec-Endpoints-Energy-and-Parking]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| FR-ENERGY-001 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-ENERGY-002 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-ENERGY-003 | Requirements | Parity | parity case tagged with the ID | pending |
| FR-ENERGY-004 | Requirements | Contract | contract test tagged with the ID | pending |
| FR-ENERGY-005 | Requirements | Security | security test tagged with the ID | pending |
| FR-ENERGY-006 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-ENERGY-007 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-PARK-001 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-PARK-002 | Requirements | Mapping | mapping golden test tagged with the ID | pending |
| FR-PARK-003 | Requirements | Security | security test tagged with the ID | pending |
| FR-PARK-004 | Requirements | Contract | contract test tagged with the ID | pending |

### Endpoints, Places

Source: [[Spec: Endpoints, Places|Spec-Endpoints-Places]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| FR-PLACE-001 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-PLACE-002 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-PLACE-003 | Requirements | Parity | parity case tagged with the ID | pending |
| FR-PLACE-004 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-PLACE-005 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-PLACE-006 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-PLACE-007 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-PLACE-008 | Requirements | Review | recorded review | pending |

### Endpoints, Roads

Source: [[Spec: Endpoints, Roads|Spec-Endpoints-Roads]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| FR-ROAD-001 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-ROAD-002 | Requirements | Mapping | mapping golden test tagged with the ID | pending |
| FR-ROAD-003 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-ROAD-004 | Requirements | Parity | parity case tagged with the ID | pending |
| FR-ROAD-005 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-ROAD-006 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-ROAD-007 | Requirements | Mapping | mapping golden test tagged with the ID | pending |
| FR-ROAD-008 | Requirements | Load | nightly load scenario tagged with the ID | pending |
| FR-ROAD-009 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-ROAD-010 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-ROAD-011 | Requirements | Unit | unit test tagged with the ID | pending |

### Service Endpoints

Source: [[Spec: Service Endpoints|Spec-Endpoints-Service]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| FR-SVC-001 | Requirements | Contract | contract test tagged with the ID | pending |
| FR-SVC-002 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-SVC-003 | Requirements | Security | security test tagged with the ID | pending |
| FR-SVC-004 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-SVC-005 | Requirements | Contract | contract test tagged with the ID | pending |
| FR-SVC-006 | Requirements | Docs | documentation check in the release | pending |

### Endpoints, Public Transport and Accessibility

Source: [[Spec: Endpoints, Public Transport and Accessibility|Spec-Endpoints-Transit-and-Accessibility]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| FR-TRANSIT-001 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-TRANSIT-002 | Requirements | Contract | contract test tagged with the ID | pending |
| FR-TRANSIT-003 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-TRANSIT-004 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-TRANSIT-005 | Requirements | Config | configuration coverage case | pending |
| FR-TRANSIT-006 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-TRANSIT-007 | Requirements | Review | recorded review | pending |
| FR-ACCESS-001 | Requirements | Contract | contract test tagged with the ID | pending |
| FR-ACCESS-002 | Requirements | Parity | parity case tagged with the ID | pending |
| FR-ACCESS-003 | Requirements | Unit | unit test tagged with the ID | pending |

### Endpoints, Weather Risk, Driving Rules and Composed Features

Source: [[Spec: Endpoints, Weather Risk, Driving Rules and Composed Features|Spec-Endpoints-Weather-Rules-and-Composed]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| FR-WEATHER-001 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-WEATHER-002 | Requirements | Mapping | mapping golden test tagged with the ID | pending |
| FR-WEATHER-003 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-WEATHER-004 | Requirements | Contract | contract test tagged with the ID | pending |
| FR-RULES-001 | Requirements | Contract | contract test tagged with the ID | pending |
| FR-RULES-002 | Requirements | Parity | parity case tagged with the ID | pending |
| FR-BRIEF-001 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-BRIEF-002 | Requirements | Security | security test tagged with the ID | pending |
| FR-BRIEF-003 | Requirements | Load | nightly load scenario tagged with the ID | pending |
| FR-BRIEF-004 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-BRIEF-005 | Requirements | Handler | handler test tagged with the ID | pending |
| FR-BRIEF-006 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-BRIEF-007 | Requirements | Unit | unit test tagged with the ID | pending |
| FR-BRIEF-008 | Requirements | Handler | handler test tagged with the ID | pending |

### Errors

Source: [[Spec: Errors|Spec-Errors]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| ERR-001 | Requirements | Contract | contract test tagged with the ID | pending |
| ERR-002 | Requirements | Docs | documentation check in the release | pending |
| ERR-003 | Requirements | Contract | contract test tagged with the ID | pending |
| ERR-004 | Requirements | Security | security test tagged with the ID | pending |
| ERR-005 | Requirements | Handler | handler test tagged with the ID | pending |
| ERR-006 | Requirements | Security | security test tagged with the ID | pending |
| ERR-007 | Requirements | Handler | handler test tagged with the ID | pending |
| ERR-008 | Requirements | Handler | handler test tagged with the ID | pending |
| ERR-009 | Requirements | Contract | contract test tagged with the ID | pending |
| ERR-010 | Requirements | Handler | handler test tagged with the ID | pending |
| ERR-011 | Requirements | Handler | handler test tagged with the ID | pending |
| ERR-012 | Requirements | Handler | handler test tagged with the ID | pending |

### Non-Functional Requirements

Source: [[Spec: Non-Functional Requirements|Spec-Non-Functional-Requirements]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| NFR-PERF-001 | 1. Performance (latency) | Load | nightly load scenario tagged with the ID | pending |
| NFR-PERF-002 | 1. Performance (latency) | Load | nightly load scenario tagged with the ID | pending |
| NFR-PERF-003 | 1. Performance (latency) | Load | nightly load scenario tagged with the ID | pending |
| NFR-PERF-004 | 1. Performance (latency) | Load | nightly load scenario tagged with the ID | pending |
| NFR-PERF-005 | 1. Performance (latency) | Load | nightly load scenario tagged with the ID | pending |
| NFR-PERF-006 | 1. Performance (latency) | Load | nightly load scenario tagged with the ID | pending |
| NFR-AVAIL-001 | 2. Availability and error budget | Ops | operational evidence in the release | pending |
| NFR-AVAIL-002 | 2. Availability and error budget | Ops | operational evidence in the release | pending |
| NFR-AVAIL-003 | 2. Availability and error budget | Ops | operational evidence in the release | pending |
| NFR-AVAIL-004 | 2. Availability and error budget | Ops | operational evidence in the release | pending |
| NFR-AVAIL-005 | 2. Availability and error budget | Review | recorded review | pending |
| NFR-CAP-001 | 3. Capacity assumptions | Load | nightly load scenario tagged with the ID | pending |
| NFR-CAP-002 | 3. Capacity assumptions | Load | nightly load scenario tagged with the ID | pending |
| NFR-CAP-003 | 3. Capacity assumptions | Load | nightly load scenario tagged with the ID | pending |
| NFR-SIZE-001 | 4. Payload and size limits | Config | configuration coverage case | pending |
| NFR-SIZE-002 | 4. Payload and size limits | Handler | handler test tagged with the ID | pending |
| NFR-FRESH-001 | 5. Freshness and staleness | Contract | contract test tagged with the ID | pending |
| NFR-FRESH-002 | 5. Freshness and staleness | Handler | handler test tagged with the ID | pending |
| NFR-FRESH-003 | 5. Freshness and staleness | Config | configuration coverage case | pending |
| NFR-FRESH-004 | 5. Freshness and staleness | Unit | unit test tagged with the ID | pending |
| NFR-SCALE-001 | 6. Scalability | Review | recorded review | pending |
| NFR-SCALE-002 | 6. Scalability | Review | recorded review | pending |
| NFR-SCALE-003 | 6. Scalability | Config | configuration coverage case | pending |
| NFR-RES-001 | 7. Resilience | Lint | CI lint rule | pending |
| NFR-RES-002 | 7. Resilience | Unit | unit test tagged with the ID | pending |
| NFR-RES-003 | 7. Resilience | Handler | handler test tagged with the ID | pending |
| NFR-RES-004 | 7. Resilience | Handler | handler test tagged with the ID | pending |
| NFR-RES-005 | 7. Resilience | Unit | unit test tagged with the ID | pending |
| NFR-RES-006 | 7. Resilience | Handler | handler test tagged with the ID | pending |
| NFR-RES-007 | 7. Resilience | Load | nightly load scenario tagged with the ID | pending |
| NFR-RES-008 | 7. Resilience | Review | recorded review | pending |
| NFR-OBS-001 | 8. Observability | Handler | handler test tagged with the ID | pending |
| NFR-OBS-002 | 8. Observability | Security | security test tagged with the ID | pending |
| NFR-OBS-003 | 8. Observability | Unit | unit test tagged with the ID | pending |
| NFR-OBS-004 | 8. Observability | Security | security test tagged with the ID | pending |
| NFR-OBS-005 | 8. Observability | Unit | unit test tagged with the ID | pending |
| NFR-OBS-006 | 8. Observability | Handler | handler test tagged with the ID | pending |
| NFR-OBS-007 | 8. Observability | Review | recorded review | pending |
| NFR-SEC-001 | 9. Security | Handler | handler test tagged with the ID | pending |
| NFR-SEC-002 | 9. Security | Contract | contract test tagged with the ID | pending |
| NFR-SEC-003 | 9. Security | Lint | CI lint rule | pending |
| NFR-SEC-004 | 9. Security | Security | security test tagged with the ID | pending |
| NFR-SEC-005 | 9. Security | Security | security test tagged with the ID | pending |
| NFR-SEC-006 | 9. Security | Review | recorded review | pending |
| NFR-PRIV-001 | 10. Privacy | Review | recorded review | pending |
| NFR-PRIV-002 | 10. Privacy | Security | security test tagged with the ID | pending |
| NFR-PRIV-003 | 10. Privacy | Ops | operational evidence in the release | pending |
| NFR-PRIV-004 | 10. Privacy | Security | security test tagged with the ID | pending |
| NFR-PRIV-005 | 10. Privacy | Review | recorded review | pending |
| NFR-PRIV-006 | 10. Privacy | Review | recorded review | pending |
| NFR-A11Y-001 | 11. Accessibility, internationalisation, maintainability, portability, testability | Docs | documentation check in the release | pending |
| NFR-A11Y-002 | 11. Accessibility, internationalisation, maintainability, portability, testability | Docs | documentation check in the release | pending |
| NFR-I18N-001 | 11. Accessibility, internationalisation, maintainability, portability, testability | Lint | CI lint rule | pending |
| NFR-I18N-002 | 11. Accessibility, internationalisation, maintainability, portability, testability | Contract | contract test tagged with the ID | pending |
| NFR-MAINT-001 | 11. Accessibility, internationalisation, maintainability, portability, testability | Lint | CI lint rule | pending |
| NFR-MAINT-002 | 11. Accessibility, internationalisation, maintainability, portability, testability | Config | configuration coverage case | pending |
| NFR-MAINT-003 | 11. Accessibility, internationalisation, maintainability, portability, testability | Lint | CI lint rule | pending |
| NFR-PORT-001 | 11. Accessibility, internationalisation, maintainability, portability, testability | Ops | operational evidence in the release | pending |
| NFR-PORT-002 | 11. Accessibility, internationalisation, maintainability, portability, testability | Ops | operational evidence in the release | pending |
| NFR-PORT-003 | 11. Accessibility, internationalisation, maintainability, portability, testability | Review | recorded review | pending |
| NFR-TEST-001 | 11. Accessibility, internationalisation, maintainability, portability, testability | Review | recorded review | pending |
| NFR-TEST-002 | 11. Accessibility, internationalisation, maintainability, portability, testability | Ops | operational evidence in the release | pending |

### Operations

Source: [[Spec: Operations|Spec-Operations]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| OPS-001 | Requirements | Ops | operational evidence in the release | pending |
| OPS-002 | Requirements | Review | recorded review | pending |
| OPS-003 | Requirements | Review | recorded review | pending |
| OPS-004 | Requirements | Review | recorded review | pending |
| OPS-005 | Requirements | Ops | operational evidence in the release | pending |
| OPS-006 | Requirements | Ops | operational evidence in the release | pending |
| OPS-007 | Requirements | Ops | operational evidence in the release | pending |
| OPS-008 | Requirements | Ops | operational evidence in the release | pending |
| OPS-009 | Requirements | Review | recorded review | pending |
| OPS-010 | Requirements | Config | configuration coverage case | pending |
| OPS-011 | Requirements | Ops | operational evidence in the release | pending |
| OPS-012 | Requirements | Ops | operational evidence in the release | pending |
| OPS-013 | Requirements | Ops | operational evidence in the release | pending |

### Protocol

Source: [[Spec: Protocol|Spec-Protocol]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| PROT-001 | 1. Transport and address | Security | security test tagged with the ID | pending |
| PROT-002 | 1. Transport and address | Security | security test tagged with the ID | pending |
| PROT-003 | 1. Transport and address | Ops | operational evidence in the release | pending |
| PROT-004 | 1. Transport and address | Contract | contract test tagged with the ID | pending |
| PROT-005 | 1. Transport and address | Handler | handler test tagged with the ID | pending |
| PROT-006 | 1. Transport and address | Config | configuration coverage case | pending |
| PROT-010 | 2. Methods | Handler | handler test tagged with the ID | pending |
| PROT-011 | 2. Methods | Handler | handler test tagged with the ID | pending |
| PROT-012 | 2. Methods | Handler | handler test tagged with the ID | pending |
| PROT-013 | 2. Methods | Handler | handler test tagged with the ID | pending |
| PROT-014 | 2. Methods | Review | recorded review | pending |
| PROT-020 | 3. Content negotiation, encoding, charset | Contract | contract test tagged with the ID | pending |
| PROT-021 | 3. Content negotiation, encoding, charset | Handler | handler test tagged with the ID | pending |
| PROT-022 | 3. Content negotiation, encoding, charset | Handler | handler test tagged with the ID | pending |
| PROT-023 | 3. Content negotiation, encoding, charset | Handler | handler test tagged with the ID | pending |
| PROT-024 | 3. Content negotiation, encoding, charset | Handler | handler test tagged with the ID | pending |
| PROT-025 | 3. Content negotiation, encoding, charset | Handler | handler test tagged with the ID | pending |
| PROT-026 | 3. Content negotiation, encoding, charset | Unit | unit test tagged with the ID | pending |
| PROT-030 | 4.2 Response headers | Handler | handler test tagged with the ID | pending |
| PROT-031 | 4.2 Response headers | Unit | unit test tagged with the ID | pending |
| PROT-032 | 4.2 Response headers | Security | security test tagged with the ID | pending |
| PROT-033 | 4.2 Response headers | Handler | handler test tagged with the ID | pending |
| PROT-034 | 4.2 Response headers | Handler | handler test tagged with the ID | pending |
| PROT-040 | 5. Conditional requests and caching | Unit | unit test tagged with the ID | pending |
| PROT-041 | 5. Conditional requests and caching | Handler | handler test tagged with the ID | pending |
| PROT-042 | 5. Conditional requests and caching | Handler | handler test tagged with the ID | pending |
| PROT-043 | 5. Conditional requests and caching | Handler | handler test tagged with the ID | pending |
| PROT-044 | 5. Conditional requests and caching | Handler | handler test tagged with the ID | pending |
| PROT-045 | 5. Conditional requests and caching | Handler | handler test tagged with the ID | pending |
| PROT-046 | 5. Conditional requests and caching | Handler | handler test tagged with the ID | pending |
| PROT-047 | 5. Conditional requests and caching | Handler | handler test tagged with the ID | pending |
| PROT-050 | 6. CORS | Security | security test tagged with the ID | pending |
| PROT-051 | 6. CORS | Handler | handler test tagged with the ID | pending |
| PROT-052 | 6. CORS | Handler | handler test tagged with the ID | pending |
| PROT-053 | 6. CORS | Docs | documentation check in the release | pending |
| PROT-060 | 7. Request lifecycle (normative order) | Handler | handler test tagged with the ID | pending |
| PROT-061 | 7. Request lifecycle (normative order) | Handler | handler test tagged with the ID | pending |

### Quality Scenarios

Source: [[Spec: Quality Scenarios|Spec-Quality-Scenarios]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| QAS-PERF-01 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-PERF-02 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-PERF-03 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-PERF-04 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-REL-01 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-REL-02 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-REL-03 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-REL-04 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-REL-05 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-SEC-01 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-SEC-02 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-SEC-03 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-SEC-04 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-SEC-05 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-COMP-01 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-COMP-02 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-FUNC-01 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-FUNC-02 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-INT-01 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-INT-02 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-MAINT-01 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-MAINT-02 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-MAINT-03 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-FLEX-01 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-FLEX-02 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-SAFE-01 | 2. Scenarios | Scenario | scenario run (response measure) | pending |
| QAS-001 | Requirements | Review | recorded review | pending |
| QAS-002 | Requirements | Review | recorded review | pending |

### Rate Limiting, Quotas and Priority

Source: [[Spec: Rate Limiting, Quotas and Priority|Spec-Rate-Limiting-and-Quotas]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| RATE-001 | Requirements | Load | nightly load scenario tagged with the ID | pending |
| RATE-002 | Requirements | Unit | unit test tagged with the ID | pending |
| RATE-003 | Requirements | Unit | unit test tagged with the ID | pending |
| RATE-004 | Requirements | Unit | unit test tagged with the ID | pending |
| RATE-005 | Requirements | Handler | handler test tagged with the ID | pending |
| RATE-006 | Requirements | Handler | handler test tagged with the ID | pending |
| RATE-007 | Requirements | Handler | handler test tagged with the ID | pending |
| RATE-008 | Requirements | Review | recorded review | pending |
| RATE-009 | Requirements | Unit | unit test tagged with the ID | pending |
| RATE-010 | Requirements | Unit | unit test tagged with the ID | pending |
| RATE-011 | Requirements | Unit | unit test tagged with the ID | pending |
| RATE-012 | Requirements | Load | nightly load scenario tagged with the ID | pending |
| RATE-013 | Requirements | Unit | unit test tagged with the ID | pending |
| RATE-014 | Requirements | Unit | unit test tagged with the ID | pending |
| RATE-015 | Requirements | Security | security test tagged with the ID | pending |
| RATE-016 | Requirements | Unit | unit test tagged with the ID | pending |
| RATE-017 | Requirements | Load | nightly load scenario tagged with the ID | pending |

### Resource Model

Source: [[Spec: Resource Model|Spec-Resource-Model]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| FR-LOC-001 | 2. Shared location inputs | Handler | handler test tagged with the ID | pending |
| FR-LOC-002 | 2. Shared location inputs | Handler | handler test tagged with the ID | pending |
| FR-LOC-003 | 2. Shared location inputs | Unit | unit test tagged with the ID | pending |
| FR-LOC-004 | 2. Shared location inputs | Handler | handler test tagged with the ID | pending |
| FR-LOC-005 | 2. Shared location inputs | Unit | unit test tagged with the ID | pending |
| FR-LOC-006 | 2. Shared location inputs | Config | configuration coverage case | pending |
| FR-LOC-007 | 2. Shared location inputs | Review | recorded review | pending |
| FR-GEN-001 | 4. Rules for every operation | Lint | CI lint rule | pending |
| FR-GEN-002 | 4. Rules for every operation | Parity | parity case tagged with the ID | pending |
| FR-GEN-003 | 4. Rules for every operation | Lint | CI lint rule | pending |
| FR-GEN-004 | 4. Rules for every operation | Contract | contract test tagged with the ID | pending |
| FR-GEN-005 | 4. Rules for every operation | Unit | unit test tagged with the ID | pending |
| FR-GEN-006 | 4. Rules for every operation | Config | configuration coverage case | pending |

### Risks, Assumptions and Constraints

Source: [[Spec: Risks, Assumptions and Constraints|Spec-Risks-Assumptions-Constraints]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| CON-001 | 1. Constraints | Review | recorded review | pending |
| CON-002 | 1. Constraints | Review | recorded review | pending |
| CON-003 | 1. Constraints | Review | recorded review | pending |
| CON-004 | 1. Constraints | Review | recorded review | pending |
| CON-005 | 1. Constraints | Review | recorded review | pending |
| CON-006 | 1. Constraints | Review | recorded review | pending |
| CON-007 | 1. Constraints | Review | recorded review | pending |
| CON-008 | 1. Constraints | Review | recorded review | pending |
| CON-009 | 1. Constraints | Review | recorded review | pending |
| CON-010 | 1. Constraints | Review | recorded review | pending |
| ASM-001 | 2. Assumptions | Review | recorded review | pending |
| ASM-002 | 2. Assumptions | Review | recorded review | pending |
| ASM-003 | 2. Assumptions | Review | recorded review | pending |
| ASM-004 | 2. Assumptions | Review | recorded review | pending |
| ASM-005 | 2. Assumptions | Review | recorded review | pending |
| ASM-006 | 2. Assumptions | Review | recorded review | pending |
| ASM-007 | 2. Assumptions | Review | recorded review | pending |
| ASM-008 | 2. Assumptions | Review | recorded review | pending |
| RISK-001 | 3. Risk register | Review | recorded review | pending |
| RISK-002 | 3. Risk register | Review | recorded review | pending |
| RISK-003 | 3. Risk register | Review | recorded review | pending |
| RISK-004 | 3. Risk register | Review | recorded review | pending |
| RISK-005 | 3. Risk register | Review | recorded review | pending |
| RISK-006 | 3. Risk register | Review | recorded review | pending |
| RISK-007 | 3. Risk register | Review | recorded review | pending |
| RISK-008 | 3. Risk register | Review | recorded review | pending |
| RISK-009 | 3. Risk register | Review | recorded review | pending |
| RISK-010 | 3. Risk register | Review | recorded review | pending |
| RISK-011 | 3. Risk register | Review | recorded review | pending |
| RISK-012 | 3. Risk register | Review | recorded review | pending |
| RISK-100 | Requirements | Review | recorded review | pending |
| RISK-101 | Requirements | Review | recorded review | pending |

### Scope, Conventions and References

Source: [[Spec: Scope, Conventions and References|Spec-Scope-and-Conventions]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| CONV-001 | 5. Data conventions | Contract | contract test tagged with the ID | pending |
| CONV-002 | 5. Data conventions | Lint | CI lint rule | pending |
| CONV-003 | 5. Data conventions | Contract | contract test tagged with the ID | pending |
| CONV-004 | 5. Data conventions | Unit | unit test tagged with the ID | pending |
| CONV-005 | 5. Data conventions | Contract | contract test tagged with the ID | pending |
| CONV-006 | 5. Data conventions | Lint | CI lint rule | pending |
| CONV-007 | 5. Data conventions | Unit | unit test tagged with the ID | pending |
| CONV-008 | 5. Data conventions | Contract | contract test tagged with the ID | pending |
| CONV-009 | 5. Data conventions | Handler | handler test tagged with the ID | pending |
| CONV-010 | 5. Data conventions | Lint | CI lint rule | pending |
| CONV-011 | 5. Data conventions | Unit | unit test tagged with the ID | pending |
| CONV-012 | 5. Data conventions | Review | recorded review | pending |
| CONV-013 | 5. Data conventions | Contract | contract test tagged with the ID | pending |

### Secure SDLC and Supply Chain

Source: [[Spec: Secure SDLC and Supply Chain|Spec-Secure-SDLC-and-Supply-Chain]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| SSC-001 | 2. Dependencies | Lint | CI lint rule | pending |
| SSC-002 | 2. Dependencies | Review | recorded review | pending |
| SSC-003 | 2. Dependencies | Lint | CI lint rule | pending |
| SSC-004 | 2. Dependencies | Ops | operational evidence in the release | pending |
| SSC-005 | 3. Build, artefacts and provenance | Lint | CI lint rule | pending |
| SSC-006 | 3. Build, artefacts and provenance | Ops | operational evidence in the release | pending |
| SSC-007 | 3. Build, artefacts and provenance | Ops | operational evidence in the release | pending |
| SSC-008 | 3. Build, artefacts and provenance | Ops | operational evidence in the release | pending |
| SSC-009 | 3. Build, artefacts and provenance | Ops | operational evidence in the release | pending |
| SSC-010 | 3. Build, artefacts and provenance | Review | recorded review | pending |
| SSC-011 | 3. Build, artefacts and provenance | Ops | operational evidence in the release | pending |
| SSC-012 | 3. Build, artefacts and provenance | Ops | operational evidence in the release | pending |
| SSC-013 | 4. Secrets and vulnerabilities | Ops | operational evidence in the release | pending |
| SSC-014 | 4. Secrets and vulnerabilities | Ops | operational evidence in the release | pending |
| SSC-015 | 4. Secrets and vulnerabilities | Ops | operational evidence in the release | pending |
| SSC-016 | 4. Secrets and vulnerabilities | Docs | documentation check in the release | pending |
| SSC-017 | 4. Secrets and vulnerabilities | Security | security test tagged with the ID | pending |
| SSC-018 | 4. Secrets and vulnerabilities | Review | recorded review | pending |

### Test Strategy

Source: [[Spec: Test Strategy|Spec-Test-Strategy]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| TST-001 | Requirements | Lint | CI lint rule | pending |
| TST-002 | Requirements | Lint | CI lint rule | pending |
| TST-003 | Requirements | Review | recorded review | pending |
| TST-004 | Requirements | Review | recorded review | pending |
| TST-005 | Requirements | Unit | unit test tagged with the ID | pending |
| TST-006 | Requirements | Ops | operational evidence in the release | pending |
| TST-007 | Requirements | Ops | operational evidence in the release | pending |
| TST-008 | Requirements | Ops | operational evidence in the release | pending |
| TST-009 | Requirements | Review | recorded review | pending |

### Threat Model

Source: [[Spec: Threat Model|Spec-Threat-Model]]

| ID | Section | Method | Planned evidence | Result |
|---|---|---|---|---|
| THR-001 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-002 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-003 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-004 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-005 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-006 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-007 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-008 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-009 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-010 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-011 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-012 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-013 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-014 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-015 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-016 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-017 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-018 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-019 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| THR-020 | 3. STRIDE per element | Threat | mitigations listed in the row | pending |
| TM-001 | Requirements | Review | recorded review | pending |
| TM-002 | Requirements | Review | recorded review | pending |
| TM-003 | Requirements | Review | recorded review | pending |
