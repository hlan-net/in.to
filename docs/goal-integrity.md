# Goal-oriented system integrity and capability admission

Status: draft architecture extension. This describes logical security, capability lifecycle and supervision obligations, not a safety certification, cryptographic protocol or model implementation.

## Two independent questions

The IN owns the system goals and the authority to admit, use and withdraw TO capabilities. The TO owns its identity proof, capability description and local enforcement.

- **Identity and authority:** Is this the enrolled TO, is its proof fresh, and is the proposed interaction authorized?
- **Goal-oriented system integrity:** Does admitting or continuing to use this capability preserve the system's ability to pursue its current goals within applicable constraints, and does it provide a justified contribution?

Neither answer substitutes for the other. A cryptographically authenticated provider can still supply incorrect or irrelevant observations. A seemingly useful observation cannot authenticate the provider. Goal-oriented integrity here means the sustained coherence of the active capability set, observations, actions and goals; it is not cryptographic code or data integrity, attestation, a proof of goal achievement or a replacement for independent safety controls.

## Bootstrap with no active TOs

An IN starts from an empty *admitted* TO set, including when restoring a previous configuration. Physical devices, persisted locators, prior assessments and previously enrolled identities may already exist; these are candidates and evidence, not automatically restored operational authority. The bootstrap path for trust policy, goal constraints, minimal credential verification and any necessary independent safety protections must be available without relying on an unadmitted TO.

The IN determines which capabilities it needs to pursue the goal and assesses available candidates incrementally. A goal with insufficient capabilities is unsatisfied, not implicitly achievable. Enter or remain in an appropriate limited or safe state rather than attempting an unverified physical action. Mandatory independent hardware protection is never disabled to create an empty baseline.

## Identity challenge and continued trust

Before admitting a TO, the IN (or its trusted verifier acting on its behalf) challenges the provider to prove control of its enrolled device credential. A supported security profile must define a replay-resistant, fresh proof bound to the expected identity and applicable session or attachment context. For example, a fresh unpredictable challenge can be answered using a credential-backed signature verified against a trusted enrollment record. The TO need not and must not disclose private keys. An equivalent established authenticated transport handshake may satisfy this requirement if it provides the required proof and binding. Do not invent application cryptography or assume MCP discovery, stdio attachment or a self-reported name is authentication.

Re-establish proof on reconnect, relevant identity or security context changes, expiry and restart, and at intervals or other risk-based events defined by the trust profile. A known expected identity and an authenticated interaction are distinct from an authorized action. A proof of credential possession is also distinct from device or firmware attestation; a deployment may separately require evidence of platform integrity.

A failed challenge during isolated candidate evaluation prevents that candidate from being admitted. It must not, merely by presenting invalid credentials, force the already trusted system to dismantle its reflexes. If verification fails or expires for an admitted TO, or evidence invalidates trust used by the active system, treat it as an active-system trust failure. The following applies:

1. Immediately mark the provider untrusted or unavailable in the IN, deny its operational use and suspend reliance on its observations. Record the cause and affected context without declaring every failure malicious.
2. Withdraw **all active IN-delegated reflexes** as the conservative default for that logical IN. Invalidate their authority at the IN and notify participants; do not generate or renew dependent grants or issue affected new actions.
3. Participating TOs cease accepting withdrawn authority when notified and independently stop accepting expired or unverifiable grants within the profile-defined validity bounds, including on loss of contact. The IN cannot promise instantaneous remote withdrawal across a partition. Reflex authority therefore requires a bounded lifetime and locally enforced revocation or expiry behavior.
4. Reassess the goal, the remaining verified capability set and dependent observations. Degrade or enter the defined safe state where coherent authorized operation cannot be established. Independent physical safety protections must continue.
5. The provider may be reconsidered through fresh verification and admission. Previously withdrawn reflexes are not automatically reinstated; they need fresh validation and authorization.

## Capability lifecycle

```mermaid
flowchart TD
    G["Goal and applicable constraints"] --> N["Identify a capability need"]
    N --> D["Discover candidate / use locator hint"]
    D --> V["Challenge and verify identity"]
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

- The microphone's identity and reported capability are verified first. Its potential contribution is evaluated in relation to the upright goal.
- Compare observations with appropriate time alignment, provenance, quality and uncertainty. If the established orientation and motion observations show no loss of balance, wind noise alone does not establish a fall. Continue the previously validated behavior, subject to existing safeguards.
- Sound may nevertheless be useful as an environmental or anticipatory observation if independent evidence establishes a useful relationship. New evidence may reveal a fault or blind spot in existing providers; do not assume earlier sensors are infallible or discard disagreement automatically.
- If a candidate introduces an unresolved contradiction that could affect a goal-critical action, keep that use outside the admitted set, investigate and choose a conservative response. Do not give the new source unvalidated authority over the stabilization behavior.
- Admit only the justified scope after evaluation. If support for the goal is not established, do not admit the microphone merely because it offers another capability.

This example is an evidence-fusion and admission constraint, not an algorithm for balancing a physical system. Safety-critical stabilization, fault detection and emergency responses that must act without corroboration remain independently engineered and validated. No requirement to wait for multiple sensors supersedes a mandatory safety response.

## Continuous goal-oriented supervision

Track the active set and the goals, constraints, evidence and dependencies that justify it. Re-evaluate on capability or goal changes, trust failures, degraded observations, conflicts and other policy-defined events. Withdraw or restrict capabilities when the evidence or authorization supporting their use no longer holds. Favor a minimal justified set, not a fixed hardware configuration or an assumption that more data is always better.

Reasoning may identify hypotheses or conflicts and propose admission or withdrawal. Trust verification, authorization, reflex invalidation, bounded authority and local safety enforcement must not depend solely on successful GenAI inference. Retain evaluation decisions as persistent memory with provenance and validity; memory does not convey new authority or silently reactivate old reflexes.

## Informative references

- [NIST SP 800-63B-4, Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html), replay resistance: illustrative authentication principle, not a device-conformance profile.
- [RFC 9334, Remote ATtestation procedureS Architecture](https://www.rfc-editor.org/rfc/rfc9334.html), separation of attestation evidence, appraisal and freshness: relevant where a deployment requires attestation beyond credential possession.

See [security](security.md), [delegated reflexes](reflexes.md), [requirements](requirements.md) and [validation scenarios](../review/validation.md). Concrete credential formats, challenge mechanisms, validity windows, evaluation methods and evidence thresholds belong to applicable profiles and implementations.
