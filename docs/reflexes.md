# Delegated reflexes

Status: draft 0.4. Optional architectural behavior. No particular peer protocol, deployment rule format, timing guarantee or safety certification is defined.

## Goal ownership and local response

A TO owns its capabilities. The IN owns system-level goals and decides whether a particular event should cause a bounded response. The IN may learn from observations and experience that a local response would be beneficial and propose a delegated reflex.

A reflex is an authorized event-to-action relationship that can be executed locally or between participating TO providers without waiting for the IN's reasoning on each event. This permits an IN to establish behavior while leaving capability descriptions and implementation-specific enforcement with the TOs.

For example, the IN may identify a need for a proximity observation to cause a motion controller to enter a defined stop state. In a conforming design, the devices can be authorized to interact within this narrow rule after its applicable conditions and safeguards have been established. A learned rule is not by itself a validated safety function; any safety-related stopping function must meet the independent safety design of the deployment. Validate using simulations or other appropriate low-risk environments before applying physical behavior.

```mermaid
flowchart TD
    IN["IN: goals and learned rule"] -->|propose and authorize| R["Bounded reflex rule"]
    R --> A["TO: observation"]
    R --> B["TO: action"]
    A -->|authorized event| B
    B -.->|outcome evidence| IN
    S["Independent local safety"] --> B
```

## Responsibilities and authority

- IN owns the system goal and the decision to propose, authorize, maintain or withdraw its delegated reflex, subject to applicable policy and approval.
- A TO advertises the capabilities and any supported local or peer-interaction role. It owns its capability implementation and independent checks and may reject a proposed association or invocation.
- A reflex is runtime information rather than a required change to IN firmware or a new definition of a device's capabilities.
- A TO-to-TO message grants no authority merely because another TO transmitted it. An implementation needs an explicit trust and bounded delegation model for participating verified trust units and scoped capability bindings, trigger, permitted action and validity.
- A reflex must not bypass local constraints or grant unrestricted device-to-device control. Conflicting responses, revocation, loss of authority, restart, and loss of IN connectivity need explicit behavior appropriate to the deployment.
- A failed or expired verification of an admitted TO's trust unit, or other failure of trust on which the active system relies, invalidates all active IN-delegated reflexes for that logical IN. The IN withdraws authority immediately and informs participants; TOs enforce revocation and bounded grant expiry independently even when contact is lost. No old rule is automatically reinstated after a successful new challenge. Independent safety interlocks and local safety behavior remain effective. See [goal-oriented system integrity](goal-integrity.md).
- No IN model inference is assumed to be needed on the execution path of an activated local reflex. The actual event and command transport may be MCP or an applicable separate data or control plane; no real-time guarantee is implied by MCP.

## Lifecycle

1. Observe behavior and identify a potential rule.
2. Propose the bounded trigger, response, participants and authority.
3. Evaluate risks and conflicts, validate applicable behavior, and obtain required approval.
4. Activate only within the declared policy, currently admitted participants, verified trust, bounded authority lifetime and independently accepted local conditions.
5. When the trigger occurs, the authorized participants execute the bounded response.
6. Monitor available evidence, record the configured rule and outcomes as appropriate, and revise, expire or withdraw the rule. Failure of continued trust verification for an admitted TO or its composite trust unit triggers withdrawal of all IN-delegated reflexes. Participants apply explicit behavior for unavailable IN or revoked or expired authority. Reauthorization requires fresh validation.

The exact protocol and representation are intentionally open. Deployments without peer interaction or local adaptive reflexes remain in scope of the general architecture. Permanent local hardware safety interlocks and deterministic controllers are distinct from an IN-learned reflex and must remain independent wherever required.
