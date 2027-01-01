# Security and physical safety

Status: draft 0.4. This architecture is not a safety-certified system.

## Threat model

Treat provider discovery, transport traffic, prepared and learned memories, external observations, tool descriptions and model output as untrusted input. A location hint can be incorrect or malicious; it conveys neither authority nor capability ownership. Relevant threats include rogue peripherals, spoofed discovery records, compromised credentials, command replay, prompt injection through resource content, denial of service, unsafe model-generated actions and loss of model or network availability.

## Trust boundaries

- Discovering a device never authorizes it. Commissioning must verify the applicable individual or composite trust unit and TO binding using fresh, replay-resistant evidence against a deployment trust policy. A unique identifier or credential for each TO is not required. A shared identified unit or adequately verified derived composite identity must have explicit boundaries, accepted composition, capability bindings, change handling and an appropriate trusted verification path. Continued verification is governed by the selected security profile.
- MCP endpoints must establish appropriate identity, authorization and transport protection for their deployment. Networked profiles use authenticated encrypted transport where appropriate to the threat model and must respect applicable MCP HTTP requirements. Direct attachment does not itself establish trust. Local provisioning, credentials and device attestation need dedicated profile design.
- Deny actions by default. Allow-list approved trust units, TO bindings and capabilities, restrict parameters, and separate read access from physical actuation.
- Keep secrets out of model context, tool descriptions, DNS TXT records, logs and images.
- The reasoning engine receives only permitted capability metadata, not direct control of raw hardware or credentials.
- Provider identity, attachment locators and operating permissions are separate concerns. Prepared memories must not bypass enrollment, capability verification, goal-oriented evaluation or authorization. Revocation must stop future authorized actions.
- A failed or expired verification of an admitted TO's trust unit requires immediate withdrawal of all dependent providers' authorized use and invalidation of all active IN-delegated reflexes. Invalid credentials of an unadmitted candidate alone do not withdraw existing trust, unless the failure actually invalidates identity or authority used by the active system. Distributed enforcement uses explicit revocation and locally enforced bounded authority; do not assume instantaneous delivery of revocation or disable independent safety controls. See [goal-oriented system integrity](goal-integrity.md).

## Goal-oriented admission and supervision

An IN starts with no admitted TOs. The candidate's trust unit and its binding are verified before capability evaluation; even valid identity or integrity evidence does not establish the candidate's usefulness, truthfulness or compatibility. Evaluate the proposed contribution in a limited, non-authoritative context, resolve goal-critical conflict and grant only the justified operational scope. Continually re-evaluate the active set against the current goals, constraints and evidence. This complements rather than replaces cryptographic integrity, runtime trust policy and independent hazard controls. See [goal-oriented system integrity](goal-integrity.md).

The IN treats successful verification and coherent behavior as scoped evidence rather than absolute certainty. A revisable assessment of the external system may support a bounded, policy-authorized use; it does not weaken mandatory identity or integrity checks, revocation, action validation or independent physical safety. Goal relevance is not evidence that an observation is true.

## Safe execution

The IN validates each proposed action against an explicit policy before sending a request. The TO validates received commands independently and enforces local limits, state checks and watchdogs. Safety-related controls must not rely on successful model inference, MCP, discovery, network timing or cloud access.

For physical hardware, define the safe state per hazard analysis. Loss of communication, invalid requests, unexpected motion, reboot and power faults require appropriate local fault handling. An independent emergency stop and interlocks are necessary where risk warrants them. A safe state is not always equivalent to immediately cutting all power.

Use idempotency keys or explicit operation correlation where required. Never automatically repeat a physical action if its prior outcome is uncertain. Include bounded timeouts and expiry, and reject stale commands according to the agreed semantics.

Physical implementations require a separate hazard assessment, tested limits and fault-injection validation appropriate to their use. Architecture conformance alone is not evidence that a device is safe to operate.

For optional [delegated reflexes](reflexes.md), the fact that an IN learned a rule or another TO emitted an event does not automatically authorize a physical response. Require appropriate approval, bounded delegation, local enforcement, conflict and revocation behavior, and evidence of the separate safety design. Do not equate an adaptive reflex with an independent safety function.

## Audit and implementation lifecycle

- Record trust-unit identity or derived reference, scoped TO/capability binding, policy result, correlation identifier, timing and outcome; redact secrets and sensitive observations.
- Separate implementations must keep build and release permissions minimal. Where project-owned container publishing is needed, use GHCR with narrowly scoped permissions.
- Pin dependencies and third-party CI actions, test artifacts, and add provenance and vulnerability checks before public releases.
- Review repository and package visibility independently before publication, and review commit metadata, history and configuration for personal information or secrets.

A TO may provide trust, memory or credential-use capabilities as well as sensing or actuation. Distinguish access to a value from permission to perform an operation with that value. Do not require a provider to disclose private key material to the IN. The choice of secure hardware, credential protocol, storage format and authorization mechanism belongs to the applicable implementation or interoperability profile.

Security claims and conformance status remain provisional until tested.
