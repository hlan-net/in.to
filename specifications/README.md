# Shared interoperability profiles

Draft 0.2. This directory establishes the areas in which independent IN and TO implementations will need shared contracts. It does not define a new transport protocol or device-specific API.

| Contract area | Scope |
| --- | --- |
| Discovery | Service identity, compatibility and endpoint metadata |
| Enrollment and trust | Identity, authority, credential lifecycle and revocation |
| Transport | Compatible MCP versions, network binding and security profile |
| Capability | Identifiers, typed schemas, units, permissions and constraints |
| Observation | Provenance, time, freshness, quality and failure semantics |
| Action | Preconditions, correlation, deadlines, repeatability and outcomes |
| Lifecycle | Usability, degraded state, recovery and safe shutdown |
| Conformance | Versioned claims and independently verifiable evidence |

The architecture-level specification should distinguish required shared behavior from optional profiles. Concrete examples, protocol bindings, hardware implementations and automated conformance tools can be maintained separately when they become substantial.

No MCP revision, service type, credential format or custom schema has yet been declared a normative interoperability profile. Any such choice must be checked against the selected MCP version before a compatibility claim is made.

See [architecture](../docs/architecture.md), [networking](../docs/networking.md), [requirements](../docs/requirements.md) and [ecosystem](../docs/ecosystem.md).
