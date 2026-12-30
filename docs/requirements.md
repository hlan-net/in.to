# Architecture requirements

Status: draft 0.2. These are shared design requirements and proposed verification objectives, not a particular implementation backlog or validated conformance standard.

The requirements apply to the logical IN–TO boundary regardless of hardware, programming language, operating system or deployment model.

| ID | Requirement | Example verification objective |
| --- | --- | --- |
| IN-01 | The IN supports a replaceable reasoning engine. | Equivalent capability interactions can be exercised without a particular model. |
| IN-02 | The IN discovers or configures TO endpoints and negotiates compatible MCP behavior. | Independent providers can expose usable capabilities. |
| IN-03 | The IN tracks available capabilities and their usability. | A disconnected or revoked TO becomes unavailable. |
| IN-04 | The IN maintains relevant observations with provenance, time, quality and freshness where appropriate. | Stale information cannot satisfy a freshness-dependent action precondition. |
| IN-05 | Proposed controlled actions pass policy and input validation before invocation. | A forbidden capability or invalid parameter is denied. |
| IN-06 | The IN can account for action requests, outcomes and policy decisions. | An interaction can be reconstructed without disclosing secrets. |
| IN-07 | Failure of reasoning produces controlled degradation. | An unavailable reasoning engine cannot issue new model-driven commands. |
| IN-08 | The architecture permits operation without a mandatory remote service. | An appropriately configured local deployment works without WAN access. |
| TO-01 | Native TO providers expose capabilities via the agreed MCP/IPv6 profile. | An independently developed client can use the exposed capability. |
| TO-02 | Capabilities describe typed inputs, outputs and applicable bounds. | The provider rejects invalid requests. |
| TO-03 | Provider identity is independent of its network address. | Address change does not change established identity. |
| TO-04 | Operations have defined success, failure and uncertainty semantics. | An uncertain action is not blindly repeated. |
| TO-05 | TO providers independently enforce applicable access, operating and safety constraints. | A disallowed operation cannot bypass local enforcement. |
| NET-01 | Native IN–TO interoperability must not depend on IPv4; IPv6 is the common baseline. IPv4 support, including dual-stack deployments, is permitted. | End-to-end baseline interactions work with IPv4 unavailable; optional IPv4 support does not violate conformance. |
| NET-02 | Capabilities can be discovered without public DNS. | A new provider can be discovered within a configured deployment. |
| NET-03 | A deployment's selected link and physical network satisfy its applicable performance and reliability needs. | The implementation supplies workload-specific evidence. |
| SEC-01 | Untrusted, unauthenticated or unauthorized providers and requests cannot obtain controlled access. | Negative trust and authorization cases are rejected. |
| SEC-02 | Identity, authorization, credentials and revocation have explicit lifecycle boundaries. | A revoked identity cannot continue authorized use beyond stated policy limits. |
| INT-01 | An implementation declares the architecture and interoperability profile versions it supports. | Conformance evidence identifies the implemented scope and exceptions. |

## Constraints

- No hard real-time guarantees are assigned to model inference, MCP or ordinary IP transport.
- Hardware- and workload-specific timing, power, availability and capacity targets belong to deployment or implementation specifications.
- Safety engineering, certification and hardware hazard assessment remain implementation obligations.
- Native capability interaction has no mandatory public DNS, public cloud or public network exposure requirement.
- Access to external memory, credentials or other sensitive material remains subject to each provider's policy.
- Favor explicit semantics and independently verifiable interfaces over vendor-specific assumptions.

The verification objectives illustrate evidence expected from separate implementations. They do not mandate a particular test tool or product.
