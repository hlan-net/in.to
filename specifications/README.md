# Shared interoperability profiles

Draft 0.4. This directory establishes the areas in which independent IN and TO implementations will need shared contracts. It does not define a new transport protocol or device-specific API.

| Contract area | Scope |
| --- | --- |
| Discovery and attachment | Service identity, compatibility, automatic discovery and explicit locator hints for supported non-discoverable attachments |
| Enrollment and trust | Individual or composite trust units, derived identity/baseline, scope and membership or equivalence, TO binding, fresh replay-resistant challenge or equivalent proof, continuing verification, credential lifecycle and revocation |
| Transport | Compatible MCP versions, generic network or direct binding, transparent framing and security profile |
| Capability | Provider-owned self-description, identifiers, typed schemas, units, permissions and constraints |
| Memory | Provenance, validity and locator-hint semantics; no mandated storage implementation |
| Observation | Provenance, time, freshness, quality and failure semantics |
| Action | Preconditions, correlation, deadlines, repeatability and outcomes |
| Lifecycle | Candidate vs admitted capability, goal-oriented evaluation, conflict handling, usability, degraded state, recovery and safe shutdown |
| Optional delegated reflex | Bounded peer or local behavior, authority, event/action semantics, local expiry and invalidation on failure of active identity verification; no binding selected |
| Conformance | Versioned claims and independently verifiable evidence |

The architecture-level specification should distinguish required shared behavior from optional profiles. IP-independent direct bindings are candidates, not existing interoperability specifications. Concrete examples, protocol bindings, hardware implementations and automated conformance tools can be maintained separately when they become substantial.

No MCP revision, service type, credential format or custom schema has yet been declared a normative interoperability profile. Any such choice must be checked against the selected MCP version before a compatibility claim is made.

See [architecture](../docs/architecture.md), [networking](../docs/networking.md), [requirements](../docs/requirements.md) and [ecosystem](../docs/ecosystem.md).
