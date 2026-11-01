# Glossary

Terms used consistently across this wiki.

| Term | Meaning |
|---|---|
| **Access store** | The API's own small store of keys, plans, terms acceptance, audit records and hourly usage. Owned by the API repository. |
| **Admission controller** | The component that decides, before a database connection is used, whether a request is served now, queued by priority, or refused with `429`. |
| **Aggregate** | A cluster of domain objects treated as one unit, with a root (for example a `ChargingSite` and its charge points). |
| **Anti-corruption layer** | The storage adapter that translates between the read contract and the domain model, so storage names never reach the public API. |
| **Attribution** | The publisher and licence text a source requires to be shown with its data. Carried in `meta.attribution` on every data response. |
| **Bounded context** | A part of the domain with its own consistent language, such as Road conditions or Energy stops. |
| **Composed feature** | An endpoint that combines several stores in one answer, such as the route briefing. |
| **Condition note / purpose note** | A sentence a licence requires to accompany its data, passed on verbatim in `meta.notes`. |
| **Contract file** | The machine-readable description of the read contract (views, columns, types, code lists, version) that the platform delivers to the API repository. Contains no internal names. |
| **Corridor** | A stretch of road for "along" questions: a motorway section with direction, or a client route with a buffer. |
| **Deadline** | The hard 2 second budget of every request, enforced in the service and in the database. |
| **Design target** | A goal the implementation must meet and that tests check. Not a measurement. |
| **ETag / 304** | An HTTP validator derived from source freshness; a matching `If-None-Match` returns `304 Not Modified` without database work. |
| **Freshness version** | A cheap per-source-family version number that changes when the family's data changes. |
| **Keyset pagination** | Paging by an opaque cursor that encodes the last position, instead of an offset. |
| **Lamp** | A green, amber or red summary of conditions for a corridor, area or place. |
| **Licence gate** | The rule that decides which source families a request may read, from the key's plan, its use class, accepted terms and configuration. |
| **MCP server** | ViaFrei's Model Context Protocol server, through which AI assistants use the same data. |
| **Metering** | Counting requests, shed requests, `304` answers and database time per key, hour and feature. |
| **Parity** | The guarantee, tested on fixtures, that an endpoint answers the same facts as its MCP counterpart for the same input. |
| **Plan** | A set of limits, a tier, a use class and the source families a key may use. |
| **Port** | An interface declared in the domain that a use case calls; implemented by an adapter. |
| **Problem details** | The RFC 9457 error format, `application/problem+json`. |
| **Read contract** | The published, versioned set of read-only views through which the API reads ViaFrei's data. The only part of the platform the API can see. |
| **Scope** | A feature family a key may call: places, roads, energy, parking, transit, accessibility, weather, rules, history. |
| **Shedding** | Refusing lower-priority work early, with `Retry-After`, so higher-priority work stays fast. |
| **Single-flight** | Collapsing many identical concurrent requests into one database read. |
| **Source family** | A group of sources with the same licence treatment, used by the licence gate and in attribution. |
| **Tier** | A priority class: critical, standard or bulk. |
| **Use class** | The kind of use a plan represents: consumer, non-commercial or commercial. Matched against each source's licence. |
| **Value object** | An immutable domain value defined by its content, such as a `Price` or a `TimeWindow`. |
