# Goal-oriented system integrity and capability admission

Status: draft architecture extension. This describes logical security, capability lifecycle and supervision obligations, not a safety certification, cryptographic protocol or model implementation.

## Two independent questions

The IN owns the system goals and the authority to admit, use and withdraw TO capabilities. The TO owns its capability description and local enforcement. Identity and trust evidence may be provided by the TO itself, an encompassing verified trust unit or an independent verifier.

- **Identity and authority:** Is the supplying trust unit the expected one, is the evidence fresh, is this TO within its verified scope, and is the proposed interaction authorized?
- **Goal-oriented system integrity:** Does admitting or continuing to use this capability preserve the system's ability to pursue its current goals within applicable constraints, and does it provide a justified contribution?

Neither answer substitutes for the other. A cryptographically authenticated provider can still supply incorrect or irrelevant observations. A seemingly useful observation cannot authenticate the provider. Goal-oriented integrity here means the sustained coherence of the active capability set, observations, actions and goals; it is not cryptographic code or data integrity, attestation, a proof of goal achievement or a replacement for independent safety controls.

## Epistemic foundation: provisional trust and truth

*Cogito, ergo sum* is a philosophical inspiration for the IN's perspective. The IN starts from its own act of setting a challenge and evaluating the response, together with the trust policy and verification mechanisms it relies on. This is a working trust assumption, not a proof of the IN's own hardware or software integrity. Everything it learns about external entities and the environment comes through evidence available to it; even valid verification establishes only the assurance supported by its assumptions, scope and evidence, not absolute certainty that the expected physical device is present.

The IN maintains a provisional, revisable assessment of both external observations and system integrity. A reported observation is a claim; relevance to a goal, evidence that the claim is true, and authorization to act on it are separate. A goal determines which observations matter, not which observations are true. Coherence of observations and successful challenges can strengthen an assessment; correlation, shared failure modes, indistinguishable substitutions, missing evidence and deception limit what can be concluded. Earlier accepted claims may be revised when stronger or conflicting evidence becomes available. Do not equate absence of contradiction with proof or absence of evidence with falsity.

Represent claims with provenance or scoped source, time/validity, corroborating and conflicting evidence, uncertainty and applicability as supported by the implementation. For example, an assessment may be unverified, corroborated within a stated scope, contradicted or indeterminate. These are illustrative evidence states, not a mandated schema, numerical probability, or absolute truth labels. Distinguish observations from inferences; a model's confidence statement alone is not independent validation.

A provisional assessment can be sufficient to permit a particular bounded action under an explicit policy, without accepting its underlying claim as universally true. Permission requires currently sufficient evidence for that goal, operation and risk. Epistemic openness does not make authorization or mandatory independent safety constraints negotiable: continue to deny unapproved actions, fail closed for required trust checks, invalidate reflexes when active trust fails and preserve independent safety measures. If evidence becomes insufficient, restrict or withdraw the affected use and re-evaluate.

The IN need not identify individual TOs provided it can evaluate an appropriate trust unit and its capability bindings with sufficient evidence. There is deliberately no universal minimum number of components or cross-observations that establishes adequate assurance. A wholly consistent but fabricated view may be indistinguishable from genuine behavior through the available observation paths; state this limitation and use suitable trusted reference or independent evidence paths when the intended assurance requires them.

## Bootstrap with no active TOs

An IN starts from an empty *admitted* TO set, including when restoring a previous configuration. Physical devices, persisted locators, prior assessments and previously enrolled identities may already exist; these are candidates and evidence, not automatically restored operational authority. The bootstrap path for trust policy, goal constraints, minimal identity and integrity verification and any necessary independent safety protections must be available without relying on an unadmitted TO.

The IN determines which capabilities it needs to pursue the goal and assesses available candidates incrementally. A goal with insufficient capabilities is unsatisfied, not implicitly achievable. Enter or remain in an appropriate limited or safe state rather than attempting an unverified physical action. Mandatory independent hardware protection is never disabled to create an empty baseline.

## Trust units and composite identity

A globally unique identifier, fixed serial number or individual cryptographic credential is not mandatory for each TO. The unit of trust is the entity or composite whose identity and integrity can be sufficiently verified for the requested capability and deployment risk. A TO is a logical capability provider; this trust boundary need not coincide with a single physical component, process, network address or MCP endpoint. Multiple TOs may be evaluated within one trust unit without merging their capability ownership.

| Trust arrangement | Evidence and scope |
| --- | --- |
| Individually identifiable TO | The TO is its own trust unit and supplies verifiable identity evidence, for example proof of an enrolled credential. |
| Non-individually identifiable TO within an identified unit | The TO is evaluated as part of a larger verified assembly or logical unit. A trusted boundary or verifier demonstrates that the capability and applicable attachment belong to the unit and that the unit's approved composition and behavior remain within policy. The IN cannot claim a unique identity for an individual component. |
| Derived composite identity | A sufficiently discriminating, stable set of independently verifiable properties of a composite may define a deployment-scoped identity and baseline against which its integrity is checked. Composition, topology, configuration, physical characteristics and reproducible challenge observations are possible sources of evidence. A profile must justify stability, discrimination, freshness, resistance to spoofing and acceptable substitution for its threat model. A separate serial number or per-component key is not required. |

A composite identity is not automatically a cryptographic identity, and complexity alone does not establish uniqueness, authenticity or tamper resistance. A digest of self-reported values is not proof of their authenticity. Where a derived identity is used, distinguish the stable identity reference from the measured state or integrity baseline; require a trusted observation/verification path and adequate binding to the expected enrolled or otherwise authorized unit. Cryptographic measurement and attestation may be useful where available; neither is mandated per component. If evidence cannot distinguish an unauthorized substitution that matters to the requested use, restrict or deny that use. Identical interchangeable parts may be accepted as equivalent only within the explicitly approved baseline and policy; do not claim that such substitutions can always be detected.

The trust profile declares the unit boundaries, identities or derived references, approved membership or equivalence criteria, relevant capability-to-unit binding and verification method. Scoped attachment/role references may distinguish channels or capabilities without identifying individual hardware. Provider descriptions are still owned by the TO; the trust unit is not a license for the IN to encode device-specific knowledge or invent capability semantics. A composite controller may expose a TO for raw subcomponents or attest on behalf of separate logical TOs.

For example, an anonymous I²C sensor can be evaluated as part of an identified measurement assembly. The IN may accept the assembly's evidence about its approved sensor attachment and operation without asserting that the sensor has a unique hardware identity. Alternatively, an assembly with a sufficiently discriminating verified configuration and challenge response can be assigned a derived identity. A bus address alone identifies neither case.

### Cross-TO functional verification: light and camera

A composite trust unit can obtain evidence from the observable relationship between two independently checkable TOs. One TO implements an action and another observes its external effect. The relationship, rather than a unique identifier on each component, is part of the evidence of the unit's functioning and integrity.

For example, consider a light TO with no unique hardware identifier and a camera TO. Each capability can be checked separately within its applicable trust boundary: the light exposes a controllable illumination capability and the camera exposes an observation capability with a verified observation path. In an isolated, low-risk evaluation, the IN can choose a fresh, safe test pattern, request the light to change state and compare the camera's observations of the relevant scene region and intervals with the requested changes. The resulting evidence covers the actuation path, the observation path and the expected physical relationship between them. The combination can support verification of the composite without requiring an individual identity on the light.

```mermaid
flowchart LR
    IN["IN: fresh bounded challenge"] --> L["TO: light"]
    L -->|Observable light changes| E["Physical environment"]
    E --> C["TO: camera"]
    C -->|Independent observations| IN
```

This is a functional challenge, not necessarily cryptographic authentication. Correlation with a fresh challenge can provide evidence of current operation and the expected relationship; it does not by itself prove a unique physical identity, exclude an equivalent replacement, guarantee uncompromised firmware, or defeat fabricated or colluding observations. A security profile must account for the independence, provenance, freshness and integrity of the verification paths, expected behavior, tolerances and threat model; the IN must not treat a TO's own success response as sufficient independent confirmation. An appropriately verified unit can accept an equivalent replacement when its identity/equivalence policy permits it. The challenge can be a part of composite integrity evidence without falsely claiming individual authentication. Where the required trust cannot be established, restrict or deny use.

Perform assessment under independently enforced limits; an admitted unit's failed required integrity check triggers the active-system trust failure behavior below. A failed trial of an unadmitted candidate alone does not invalidate existing unrelated trust. The IN owns the objective and evaluation decision; each TO owns the capability description and implementation.

## Identity challenge and continued trust

Before admitting a TO, the IN (or its trusted verifier acting on its behalf) verifies the relevant trust unit using a fresh, replay-resistant challenge or equivalent verified mechanism, bound to the expected identity or baseline, applicable session or attachment context, and the TO's relationship to that unit. An individual credential may be challenged directly; a composite may provide fresh evidence bound to its trusted boundary, or its properties may be assessed through an independently trusted measurement path. For example, a fresh unpredictable challenge can be answered with an enrolled credential-backed signature. An equivalent established authenticated transport handshake may satisfy identity proof if it provides the required binding, but does not by itself establish the composition or integrity of an anonymous member. Private keys are not disclosed. Do not invent application cryptography or assume MCP discovery, stdio attachment, a self-reported name or an unverified fingerprint proves identity.

Re-establish evidence on reconnect, relevant changes to the composition, expected baseline, identity or security context, expiry and restart, and at intervals or other risk-based events defined by the trust profile. A known expected identity and an authenticated interaction are distinct from an authorized action. A proof of credential possession is also distinct from device or firmware attestation; a deployment may separately require evidence of platform integrity. A member change outside the approved equivalence criteria invalidates the relevant composite trust until reassessed; an approved equivalent replacement still undergoes the applicable verification and its goal-oriented contribution is re-evaluated. No identity baseline is silently relearned just because a changed unit declares itself valid.

A failed challenge during isolated candidate evaluation prevents that candidate from being admitted. It must not, merely by presenting invalid credentials, force the already trusted system to dismantle its reflexes. If verification fails or expires for an admitted TO or its trust unit, or evidence invalidates trust used by the active system, treat it as an active-system trust failure. The following applies:

1. Immediately mark all providers whose operation depends on the invalidated trust unit untrusted or unavailable in the IN, deny their operational use and suspend reliance on their observations. Record the cause and affected context without declaring every failure malicious.
2. Withdraw **all active IN-delegated reflexes** as the conservative default for that logical IN. Invalidate their authority at the IN and notify participants; do not generate or renew dependent grants or issue affected new actions.
3. Participating TOs cease accepting withdrawn authority when notified and independently stop accepting expired or unverifiable grants within the profile-defined validity bounds, including on loss of contact. The IN cannot promise instantaneous remote withdrawal across a partition. Reflex authority therefore requires a bounded lifetime and locally enforced revocation or expiry behavior.
4. Reassess the goal, the remaining verified capability set and dependent observations. Degrade or enter the defined safe state where coherent authorized operation cannot be established. Independent physical safety protections must continue.
5. The provider may be reconsidered through fresh verification and admission. Previously withdrawn reflexes are not automatically reinstated; they need fresh validation and authorization.

## Capability lifecycle

```mermaid
flowchart TD
    G["Goal and applicable constraints"] --> N["Identify a capability need"]
    N --> D["Discover candidate / use locator hint"]
    D --> V["Verify trust unit and TO binding"]
    V -->|Verified| Q["Isolated evaluation"]
    V -->|Failed candidate| H["Keep out of active capability set"]
    Q --> E{"Necessary or justified contribution without unresolved conflict?"}
    E -->|No or uncertain| H
    E -->|Yes, authorized| A["Admit within explicit scope"]
    A --> M["Monitor goal coherence and continued trust"]
    M -->|Active identity failure| F["Withdraw delegated reflexes and reassess"]
    M -->|Conflict or goal change| Q
    F --> N
```

Discovery, verification, evaluation and admission are separate transitions. Admission is incremental: a new candidate does not become an operational tool or authoritative observation source merely because it was discovered, described or authenticated. Prior to admission, interaction is restricted to identification, self-description and explicitly approved low-risk evaluation. Candidate actuation must not affect live operation; evaluate in simulation, shadow mode or an independently controlled test environment. Evaluation permissions and operational permissions are distinct.

Before admitting a capability, the IN must establish evidence for its necessity or justified contribution (including justified redundancy), authorized scope, compatibility with existing goal-critical capabilities and constraints, and defined behavior when evidence is uncertain. Assess its effects against an established baseline, not just the model's assertion of usefulness. Goals and applicable constraints are set by authorized sources; the reasoning model must not weaken them to justify a candidate. Record the decision, goal, evidence, uncertainty, dependencies and applicable policy. A held or rejected candidate may be reassessed when needs or evidence change.

## Example: staying upright

Suppose an IN has a goal to remain upright. It has already admitted relevant orientation and motion observations and a stabilization capability. A newly discovered microphone may report wind-like sound. During its evaluation, sound is recorded as candidate evidence, not an authoritative fall indication or a trigger for a corrective movement.

- The microphone's trust unit, its binding to that unit and its reported capability are verified first. Its potential contribution is evaluated in relation to the upright goal.
- Compare observations with appropriate time alignment, provenance, quality and uncertainty. If the established orientation and motion observations show no loss of balance, wind noise alone does not establish a fall. Continue the previously validated behavior, subject to existing safeguards.
- Sound may nevertheless be useful as an environmental or anticipatory observation if independent evidence establishes a useful relationship. New evidence may reveal a fault or blind spot in existing providers; do not assume earlier sensors are infallible or discard disagreement automatically.
- If a candidate introduces an unresolved contradiction that could affect a goal-critical action, keep that use outside the admitted set, investigate and choose a conservative response. Do not give the new source unvalidated authority over the stabilization behavior.
- Admit only the justified scope after evaluation. If support for the goal is not established, do not admit the microphone merely because it offers another capability.

This example is an evidence-fusion and admission constraint, not an algorithm for balancing a physical system. Safety-critical stabilization, fault detection and emergency responses that must act without corroboration remain independently engineered and validated. No requirement to wait for multiple sensors supersedes a mandatory safety response.

## Continuous goal-oriented supervision

Track the active set and the goals, constraints, evidence, trust-unit membership and dependencies that justify it. Treat accepted observations, trust assessments and the coherence of the active set as revisable working conclusions, not permanent assertions of truth. Re-evaluate on capability or goal changes, trust failures, degraded observations, conflicts and other policy-defined events. Withdraw or restrict capabilities when the evidence or authorization supporting their use no longer holds. Favor a minimal justified set, not a fixed hardware configuration or an assumption that more data is always better.

Reasoning may identify hypotheses or conflicts and propose admission or withdrawal. Trust verification, authorization, reflex invalidation, bounded authority and local safety enforcement must not depend solely on successful GenAI inference. Retain evaluation decisions as persistent memory with provenance and validity; memory does not convey new authority or silently reactivate old reflexes.

## Informative references

- [NIST SP 800-63B-4, Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html), replay resistance: illustrative authentication principle, not a device-conformance profile.
- [RFC 9334, Remote ATtestation procedureS Architecture](https://www.rfc-editor.org/rfc/rfc9334.html), composite devices (section 3.3), attestation evidence, appraisal and freshness: informative patterns for a verified composite boundary.
- [RFC 9711, Entity Attestation Token](https://www.rfc-editor.org/rfc/rfc9711.html), submodule claims (section 4.2.18), including submodules without distinct attesting keys: an example of grouped evidence, not a required in.to format.

See [security](security.md), [delegated reflexes](reflexes.md), [requirements](requirements.md) and [validation scenarios](../review/validation.md). Concrete credential formats, challenge mechanisms, validity windows, evaluation methods and evidence thresholds belong to applicable profiles and implementations.
