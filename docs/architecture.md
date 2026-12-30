# Logical reference architecture

Status: draft 0.4. The architecture describes logical responsibilities and interaction boundaries, not a prescribed implementation or validated product.

## System boundary

An in.to system contains one logical Intelligent Nucleus (IN) and an extensible set of Tools & Observations (TO) capability providers. A logical IN can span processes or hosts; the architecture does not prescribe where each responsibility is deployed. Federation between independent IN systems is outside the initial profile.

The IN owns the system-level goals and decides which available capabilities to use in pursuit of them. Goals may be provided by an operator or other authorized source; ownership here is responsibility for their interpretation, prioritization and pursuit, not a requirement that the IN invent its own mission. TO providers own and describe the capabilities they offer and independently enforce their own operating constraints. A TO can be a physical peripheral or another independent service. The IN communicates through generic, supported MCP transport profiles. Networked and directly attached providers are both possible; IP is not required for every attachment. For IP networking, IPv6 is the common baseline without requiring IPv4, and IPv4 may coexist.

## Logical responsibilities

| Domain | Responsibility |
| --- | --- |
| Intent and goals | Own, maintain, interpret and prioritize the system-level goals and constraints |
| Reasoning | Evaluate context, observations and potential actions with an interchangeable reasoning engine |
| Context and world state | Maintain relevant, attributable and sufficiently current information |
| Memory | Retain learned knowledge and prepared memories, including attachment hints, as persistent data independent of executable firmware |
| Planning and orchestration | Select, sequence, observe and reassess actions |
| Capability management | Use generic transport and discovery, obtain self-described TO capabilities, evaluate candidates before admission, and supervise their availability and contribution to goals |
| Policy enforcement | Validate and authorize proposed actions within defined limits |
| Trust management | Establish, challenge, reverify and revoke individual or composite trust units and capability bindings; invalidate delegated reflexes on failure of active trust |
| Runtime supervision | Observe health, manage failures, audit actions and enter an appropriate degraded state |
| TO capability | Own, describe and implement capabilities; expose them through MCP and independently enforce local conditions |
| Local control | Handle timing-sensitive behavior, hardware limits and safe-state transitions independently where applicable |

A responsibility is a logical obligation rather than a mandatory software module. For example, an IN is responsible for making trustworthy context available to reasoning, but persistent storage may be provided by a separate TO. Similarly, a key can remain in an external trust provider; using an authorized capability does not imply obtaining the key itself.

```mermaid
flowchart TB
    H["Operator / mission"] --> O["IN: goal ownership and orchestration"]
    O <--> MEM["Persistent memory"]
    O <--> R["Reasoning"]
    O <--> W["Context and world state"]
    O --> P["Policy enforcement"]
    P --> B["Capability management"]
    D["Trust and discovery"] --> B
    MEM -->|Prepared or learned locator hints| D
    B <-->|MCP via generic transport| N["TO-owned, self-described capabilities"]
    N <--> S["Sensing and actuation"]
    N <--> C["Memory and information"]
    N <--> T["Identity and trust"]
    L["Independent local enforcement"] --- S
    L --- T
```

## Goal ownership and capability ownership

The IN and TO have intentionally asymmetric responsibilities:

- The IN owns system-level goals and selects capabilities in accordance with goals, context and policy. It begins with an empty admitted TO set; discovery and trust verification precede goal-oriented evaluation and admission. See [goal-oriented system integrity](goal-integrity.md).
- Each TO owns the definition, implementation and local enforcement of its capabilities. It may have internal control objectives but does not need to own or interpret the IN's mission.
- TO boundaries and trust boundaries are distinct. A TO need not have an individually unique identifier; it may be evaluated as part of a verifiable identified or adequately verified derived composite trust unit. Trust is established for the declared unit and capability binding, not assumed for every member individually.
- A conforming TO on a transport profile already supported by the IN is usable without changing IN firmware, adding a device-specific driver, or installing an executable, device-specific capability adapter in the IN. A newly learned description is runtime data, not firmware.
- The transport layer conveys MCP messages and locates endpoints. It must not synthesize TO-specific tools, translate raw device registers into invented semantics, or otherwise take ownership of capability definitions. A legacy component that does not implement MCP may be wrapped by a separate TO implementation, which owns its description and local device driver.

## Interaction planes

- **Reasoning plane:** interprets goals, context and capability descriptions and proposes actions.
- **Capability plane:** performs authorized semantic operations through MCP. A capability exposes bounded operations rather than unrestricted access to its implementation.
- **Observation plane:** provides attributable, timestamped observations and information. High-rate media and continuous telemetry may use separate data transports associated with capability metadata.
- **Local control and enforcement plane:** provides time-sensitive control, independent authorization, hardware limits or fault handling as applicable. It does not depend on inference or network responsiveness.

## Delegated reflexes (optional)

The IN may learn that an observed event warrants a bounded local response and authorize a reflex rule. Participating TO providers can execute that response locally or through direct TO-to-TO communication without waiting for IN reasoning on each event. The IN retains system-goal ownership and delegated-rule authority; TOs retain capability ownership and independent local enforcement. Peer communication is optional and does not imply unrestricted authority, a specific peer protocol, or a validated safety function. See [Delegated reflexes](reflexes.md).

## Lifecycle

1. Receive or establish a task and applicable policy.
2. Find candidate providers through a supported discovery mechanism or a prepared or learned memory containing an attachment hint.
3. Challenge or otherwise verify the candidate's applicable trust unit and capability binding, establish trust and compatible protocol behavior, then obtain the provider's own capability descriptions through MCP.
4. Assess the candidate's justified contribution, constraints and possible conflicts against existing goal-critical capabilities in an isolated evaluation. Admit only the approved scope to the operational catalog; retain evidence and locator information as runtime memory.
5. Collect relevant observations and evaluate their provenance and freshness.
6. Propose a bounded action and validate its authorization.
7. Invoke the capability; observe and evaluate its result.
8. Supervise continued identity validity, availability, goal coherence and evidence; re-evaluate or withdraw capabilities on change. Invalidate active IN-delegated reflexes on failed verification of trust used by an admitted TO and recover or degrade safely.

These steps describe responsibilities, not a required execution loop or transport session model. Interaction details are defined by the relevant MCP version and interoperability profile.

## Architectural invariants

- Goal ownership belongs to the IN; capability ownership and description belong to each TO.
- No device-specific executable knowledge is required in the IN for previously unknown, conforming TO providers on a supported generic transport.
- A GenAI model is a replaceable reasoning component, not the sole decision authority.
- Discovery, identity verification, evaluation and operational admission are distinct. A tool proposal does not grant authority to execute it.
- Trust verification cannot be inferred from goal alignment; goal alignment cannot be inferred from cryptographic authentication. A newly evaluated provider must not override established goal-critical behavior without evidence and authorized admission.
- A TO may refuse a request independently of the IN.
- A disconnected or revoked capability is not available for further authorized invocation.
- A failed or uncertain operation is not assumed to be safe to repeat.
- Independent safety controls remain independent of model, MCP and network availability.
- Integration with other ecosystems can be implemented through explicit adapters; no compatibility is implied without evidence.

See [requirements](requirements.md), [networking](networking.md), [memory](memory.md), [security](security.md) and [ecosystem](ecosystem.md).
