# Architecture

Status: draft 0.1. This is a proposed architecture, not a normative standard or a validated implementation.

## System boundary

in.to defines the software and communication architecture of a modular embodied intelligent system. The native robot network connects independently replaceable TO nodes to one logical IN core. The first implementation assumes one coordinating IN instance; redundant cores and distributed coordination are future work.

The core may execute on an SBC, an embedded Linux computer, or a more capable edge system. A model may run on the same host, another local host, or an explicitly configured remote service. Native peripheral communication remains IPv6-only, independently of the model provider.

## Logical components

| Component | Responsibility |
| --- | --- |
| Reasoning adapter | Interchangeable model API, structured outputs and capability selection |
| Context and world state | Timestamped observations, provenance, freshness and mission context |
| Orchestrator | Plan, execute, observe, recover and report |
| Capability broker | MCP client sessions, normalized capability catalog, validation and routing |
| Policy enforcement | Per-device and per-capability authorization, operational bounds and approval rules |
| Discovery and trust | Discover candidates, enroll identities, verify endpoints and revoke access |
| Runtime supervisor | Health monitoring, lifecycle, timeouts, audit events and degraded operation |
| TO service | Device-specific MCP interface and translation into local hardware commands |
| Local control and interlocks | Deterministic control, watchdogs, physical limits and safe-state transitions |

```mermaid
flowchart TB
    H["Operator / mission"] --> O["IN orchestrator"]
    O <--> R["Reasoning adapter"]
    O <--> W["Context and world state"]
    O --> P["Policy enforcement"]
    P --> B["Capability broker / MCP clients"]
    D["Discovery and trust"] --> B
    B <--> T["TO MCP service"]
    T <--> C["Local controller"]
    C <--> PHY["Physical device"]
    S["Independent interlocks / watchdog"] --> C
```

## Control and data planes

1. **Reasoning plane:** interprets goals, observations and capability descriptions and proposes actions.
2. **Capability plane:** performs authorized semantic operations through MCP. An actuator exposes bounded operations, not unrestricted register writes or arbitrary execution.
3. **Local control plane:** provides timing-sensitive feedback loops, hardware limits and stopping behavior without depending on model inference or network responsiveness.
4. **Observation plane:** supplies timestamped observations. Low-rate reads are suitable for the MVP; high-rate media, continuous telemetry and event distribution may require separate transports, referenced by the capability interface.

This separation prevents model latency and variable network behavior from becoming part of a physical control loop. Discovery is not authorization. An MCP tool proposal is not permission to move hardware.

## Runtime lifecycle

1. Initialize local configuration, policy, trust store and model adapter.
2. Discover TO candidates or load enrolled endpoints.
3. Verify device identity and negotiate supported MCP versions and capabilities.
4. Make a filtered, authorized catalog available to the reasoning engine.
5. Collect observations with time and quality metadata.
6. Generate and validate a bounded action plan.
7. Invoke the selected capabilities and evaluate results; require additional authorization where configured.
8. Supervise execution, expire stale state, and enter an appropriate degraded or safe state when necessary.

A disconnected or revoked TO disappears from the usable catalog. A failed operation is not assumed to be safe to repeat: retry behavior depends on operation semantics.

## Design choices

- GenAI is a replaceable reasoning component, not the sole decision authority.
- MCP is reused at its existing semantic layer. in.to will define a peripheral profile rather than fork MCP.
- The first prototype uses ordinary Ethernet and simulated devices. 10BASE-T1S is the wired field-network candidate; its suitability must be measured.
- Hardware, operating system, implementation language, persistence and event-bus technology are not yet fixed.
- ROS 2, conventional industrial automation and Matter may be integrated through adapters. Compatibility with any of them is not implied by the architecture.

See [requirements](requirements.md), [networking](networking.md) and [security](security.md).
