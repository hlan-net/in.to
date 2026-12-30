# in.to interoperability profile

Draft 0.1, experimental. This directory will define machine-testable contracts and conformance scenarios for independent IN and TO implementations. It is not a modification of the underlying MCP standard.

## Proposed contract areas

| Area | Definition to develop |
| --- | --- |
| Discovery | DNS-SD service type, endpoint metadata, compatibility and removal |
| Enrollment | Device identity, trust establishment, credential renewal and revocation |
| Transport | Supported MCP protocol versions and network binding |
| Capability | Stable capability identifiers, units, schemas, risk classification and permissions |
| Observation | Timestamp, provenance, unit, quality, expiry and error semantics |
| Action | Correlation, parameters, preconditions, deadline, repeatability and completion |
| Lifecycle | Readiness, degraded state, loss of connection, reconnect and safe shutdown |
| Conformance | Positive and negative tests for each agreed requirement |

## First profile target

An IN can discover and authenticate two independently running simulated TO services, read an observation from one, and call an explicitly permitted action on the other. It rejects an untrusted service and an invalid action. It operates over IPv6 without a public DNS dependency.

The first version uses standard MCP initialization, capability negotiation and tool discovery. The exact profile conventions, including any tool annotations or additional application-level schemas, will be specified after validating the protocol and reference implementation. The project will pin an MCP specification version before declaring compatibility.

See [networking](../docs/networking.md) and [requirements](../docs/requirements.md).
