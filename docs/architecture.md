# Logical reference architecture

Status: draft 0.2. The architecture describes logical responsibilities and interaction boundaries, not a prescribed implementation or validated product.

## System boundary

An in.to system contains one logical Intelligent Nucleus (IN) and an extensible set of Tools & Observations (TO) capability providers. A logical IN can span processes or hosts; the architecture does not prescribe where each responsibility is deployed. Federation between independent IN systems is outside the initial profile.

The IN consumes observations and coordinates actions in pursuit of a task or goal. TO providers supply capabilities and independently enforce their own operating constraints. A TO can be a physical peripheral or another independent service. Capabilities are discovered and invoked through the native MCP interface over IP. IPv6 provides the common network baseline without requiring IPv4; implementations may also support IPv4.

## Logical responsibilities

| Domain | Responsibility |
| --- | --- |
| Intent and goals | Accept and interpret the task, objectives and constraints |
| Reasoning | Evaluate context, observations and potential actions with an interchangeable reasoning engine |
| Context and world state | Maintain relevant, attributable and sufficiently current information |
| Planning and orchestration | Select, sequence, observe and reassess actions |
| Capability management | Discover, identify, negotiate, register and supervise available TO capabilities |
| Policy enforcement | Validate and authorize proposed actions within defined limits |
| Trust management | Establish, verify and revoke identities and authority |
| Runtime supervision | Observe health, manage failures, audit actions and enter an appropriate degraded state |
| TO capability | Expose a discoverable semantic interface and enforce its local conditions |
| Local control | Handle timing-sensitive behavior, hardware limits and safe-state transitions independently where applicable |

A responsibility is a logical obligation rather than a mandatory software module. For example, an IN is responsible for making trustworthy context available to reasoning, but persistent storage may be provided by a separate TO. Similarly, a key can remain in an external trust provider; using an authorized capability does not imply obtaining the key itself.

```mermaid
flowchart TB
    H["Operator / mission"] --> O["IN: intent and orchestration"]
    O <--> R["Reasoning"]
    O <--> W["Context and world state"]
    O --> P["Policy enforcement"]
    P --> B["Capability management"]
    D["Trust management and discovery"] --> B
    B <-->|MCP / IPv6| N["TO capabilities"]
    N <--> S["Sensing and actuation"]
    N <--> C["Memory and information"]
    N <--> T["Identity and trust"]
    L["Independent local enforcement"] --- S
    L --- T
```

## Interaction planes

- **Reasoning plane:** interprets goals, context and capability descriptions and proposes actions.
- **Capability plane:** performs authorized semantic operations through MCP. A capability exposes bounded operations rather than unrestricted access to its implementation.
- **Observation plane:** provides attributable, timestamped observations and information. High-rate media and continuous telemetry may use separate data transports associated with capability metadata.
- **Local control and enforcement plane:** provides time-sensitive control, independent authorization, hardware limits or fault handling as applicable. It does not depend on inference or network responsiveness.

## Lifecycle

1. Receive or establish a task and applicable policy.
2. Discover capability providers or load enrolled endpoints.
3. Establish trust and compatible protocol behavior.
4. Present the authorized capability catalog to reasoning.
5. Collect relevant observations and evaluate their provenance and freshness.
6. Propose a bounded action and validate its authorization.
7. Invoke the capability; observe and evaluate its result.
8. Supervise continued availability, reassess state and recover or degrade safely.

These steps describe responsibilities, not a required execution loop or transport session model. Interaction details are defined by the relevant MCP version and interoperability profile.

## Architectural invariants

- A GenAI model is a replaceable reasoning component, not the sole decision authority.
- Discovery is not authorization. A tool proposal does not grant authority to execute it.
- A TO may refuse a request independently of the IN.
- A disconnected or revoked capability is not available for further authorized invocation.
- A failed or uncertain operation is not assumed to be safe to repeat.
- Independent safety controls remain independent of model, MCP and network availability.
- Integration with other ecosystems can be implemented through explicit adapters; no compatibility is implied without evidence.

See [requirements](requirements.md), [networking](networking.md), [security](security.md) and [ecosystem](ecosystem.md).
