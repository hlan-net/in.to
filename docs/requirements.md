# Architecture requirements

Status: draft 0.4. These are shared design requirements and proposed verification objectives, not a particular implementation backlog or validated conformance standard.

The requirements apply to the logical IN–TO boundary regardless of hardware, programming language, operating system or deployment model.

| ID | Requirement | Example verification objective |
| --- | --- | --- |
| IN-01 | The IN supports a replaceable reasoning engine. | Equivalent capability interactions can be exercised without a particular model. |
| IN-02 | The IN discovers or locates TO endpoints through generic transport profiles, including prepared or learned attachment hints, and negotiates compatible MCP behavior. | Independent providers can expose usable capabilities without adding device-specific executable knowledge. |
| IN-03 | The IN tracks available capabilities and their usability. | A disconnected or revoked TO becomes unavailable. |
| IN-04 | The IN maintains relevant observations with provenance, time, quality and freshness where appropriate. | Stale information cannot satisfy a freshness-dependent action precondition. |
| IN-05 | Proposed controlled actions pass policy and input validation before invocation. | A forbidden capability or invalid parameter is denied. |
| IN-06 | The IN can account for action requests, outcomes and policy decisions. | An interaction can be reconstructed without disclosing secrets. |
| IN-07 | Failure of reasoning produces controlled degradation. | An unavailable reasoning engine cannot issue new model-driven commands. |
| IN-08 | The architecture permits operation without a mandatory remote service. | An appropriately configured local deployment works without WAN access. |
| IN-09 | The IN owns and maintains system-level goals, and determines which capabilities to use subject to authorization and policy. | Changing a goal changes the IN's decisions without redefining any TO capability. |
| IN-10 | The IN uses previously unknown conforming TO providers through supported transport profiles without device-specific firmware, software updates or driver installations. | Add an independently implemented TO after the IN has been built; the IN learns its MCP description and uses it after authorization without modifying the executable. |
| IN-11 | The IN can retain persistent runtime memory, including knowledge learned through experience and prepared memories supplied in advance. | A previously learned or prepared locator and its provenance remain available after restart, and stale information is rechecked. |
| IN-12 | The IN starts with no admitted TOs and admits a candidate only after verification of its trust unit and binding to it, evaluation of a justified contribution to the goal, compatibility with existing goal-critical capabilities and approved operational scope. | Start empty, evaluate a candidate in isolation, hold a candidate with unresolved conflict and admit a justified candidate without changing IN executable code. |
| IN-13 | The IN supervises goal-oriented integrity and maintains provisional, revisable assessments of observations and the active capability set using attributable evidence, uncertainty, goal constraints and explicit re-evaluation. Goal relevance, evidence assessment and action authority are distinct. | Introduce conflicting, missing or increasingly credible observations, demonstrate that the IN distinguishes uncertainty from falsity, re-evaluates previously accepted conclusions without unvalidated override and withdraws or restricts capabilities when evidence or authority is insufficient. |
| TO-01 | TO providers own and self-describe their capabilities over the agreed MCP interface on a supported generic transport profile. | An independently developed IN retrieves the provider's own definitions and uses the capability without a TO-specific IN adapter. |
| TO-02 | Capabilities describe typed inputs, outputs and applicable bounds. | The provider rejects invalid requests. |
| TO-03 | A TO is associated with a verifiable trust unit (individual, identified composite or adequately verified derived composite). Individual TO identifiers and credentials are not mandatory; locator and identity or trust scope remain distinct. | Change a locator without silently changing trust. Demonstrate individual or group-level verification and capability-to-unit binding within the declared profile. |
| TO-04 | Operations have defined success, failure and uncertainty semantics. | An uncertain action is not blindly repeated. |
| TO-05 | TO providers independently enforce applicable access, operating and safety constraints. | A disallowed operation cannot bypass local enforcement. |
| NET-01 | MCP interaction is independent of IP where a direct transport profile is supported. For networked profiles, interoperability must not depend on IPv4; IPv6 is the common network baseline. IPv4 and dual-stack operation are permitted. | Demonstrate a supported direct profile without IP, or the applicable IP network profile without IPv4. Optional IPv4 support does not violate conformance. |
| NET-02 | TO endpoints can be found without public DNS, either by discovery provided by the attachment profile or by an explicit locator hint. | Find an automatically discoverable provider and, for an applicable non-self-discoverable profile, use a prepared memory to locate a provider without a firmware change. |
| NET-04 | Generic transport adapters preserve MCP semantics and do not define device capabilities. | Different TO providers on the same transport use the same IN adapter without TO-specific code. |
| NET-03 | A deployment's selected link and physical network satisfy its applicable performance and reliability needs. | The implementation supplies workload-specific evidence. |
| SEC-01 | Untrusted, unauthenticated or unauthorized providers and requests cannot obtain controlled access. | Negative trust and authorization cases are rejected. |
| SEC-02 | Identity, authorization, credentials and revocation have explicit lifecycle boundaries. | A revoked identity cannot continue authorized use beyond stated policy limits. |
| SEC-03 | Verify the relevant trust unit and TO binding using a fresh, replay-resistant challenge or equivalent verified mechanism appropriate to the profile. Reverify trust including applicable composite integrity; withdraw dependent operational authority on failed or expired verification. | Demonstrate valid proof, replay rejection, mismatch or timeout, exclusion of affected providers and fresh verification before readmission. A rejected unadmitted candidate alone does not invalidate established trust. |
| SEC-04 | Where multiple TOs or anonymous components share a trust unit, explicitly define the trusted boundary, membership or accepted equivalence, capability bindings, evidence baseline and change handling. A derived identity must have justified stability and discrimination within the declared scope, based on trusted verification rather than a self-asserted hash. | Evaluate an unnamed component within a verified unit, challenge the unit, simulate an unauthorized membership or baseline change and verify withdrawal of dependent authority. Record what substitutions cannot be distinguished and restrict use accordingly. |
| INT-01 | An implementation declares the architecture and interoperability profile versions it supports. | Conformance evidence identifies the implemented scope and exceptions. |

## Optional delegated-reflex requirements

These requirements apply only when the evaluated implementation supports IN-authorized local or peer reflexes.

| ID | Requirement | Example verification objective |
| --- | --- | --- |
| REF-01 | IN may authorize a bounded reflex while preserving goal ownership and TO capability ownership; execution does not require IN model inference on each trigger. | In a simulated supported scenario, the authorized response executes locally or between TOs without waiting for reasoning. |
| REF-02 | Reflex authority, participants, bounds, activation, validity, conflict handling and revocation are explicit; local enforcement and independent safety remain intact. | Unauthorized or revoked triggers are rejected, loss of IN is handled according to declared policy, and applicable independent safeguards remain effective. |
| REF-03 | A failed or expired verification of an admitted TO's trust unit (or invalidation of other trust used by the active system) invalidates all active reflexes delegated by that logical IN; participants independently enforce revocation and bounded grant expiry, and withdrawn reflexes require fresh validation and authority before reactivation. | Simulate challenge failure during an active reflex, confirm withdrawal at the IN, verify effective cessation on notification or within the declared expiry bound if disconnected, and show that independent safeguards remain enabled. |

## Constraints

- No hard real-time guarantees are assigned to model inference, MCP or ordinary IP transport.
- Hardware- and workload-specific timing, power, availability and capacity targets belong to deployment or implementation specifications.
- Safety engineering, certification and hardware hazard assessment remain implementation obligations.
- Native capability interaction has no mandatory public DNS, public cloud or public network exposure requirement.
- Access to external memory, credentials or other sensitive material remains subject to each provider's policy.
- Favor explicit semantics and independently verifiable interfaces over vendor-specific assumptions.

See [goal-oriented system integrity](goal-integrity.md) for admission, challenge and supervision semantics. Goals and memories are runtime data, not device-specific executable extensions. A prepared hint may describe how to contact a provider, but never substitutes for the provider's own capability description or authorization. A particular IN is not required to support every physical transport profile.

The verification objectives illustrate evidence expected from separate implementations. They do not mandate a particular test tool or product.
