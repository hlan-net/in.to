# in.to/haamu — Virtual reference implementation

Status: proposed, non-normative reference implementation. No implementation or conformance claim is implied by this document.

Haamu is Finnish for ghost or phantom. The project provides a reproducible environment in which the principles of [in.to](../README.md) can be exercised, challenged and validated before introducing physical devices. Its purpose is architectural evidence, not a comprehensive robotics simulator.

## Naming and responsibilities

| Component | Responsibility |
| --- | --- |
| `in.to/haamu` | Name of the complete reference system. |
| `in.haamu` | IN implementation that owns goals, reasoning, memory, authorization and capability selection. |
| `to.haamu-sens` | Independent, self-describing MCP provider of simulated observations. |
| `to.haamu-limb` | Independent, self-describing MCP provider of simulated actuation. |
| `haamu-sandbox` | Supporting simulation and validation infrastructure; not itself an IN or TO. |

## An extensible environment

Haamu does not live inside a sandbox; the sandbox is one environment in which Haamu can operate.

The sandbox maintains simulated environmental state and coordinates the simulated effects of observations and actions. Its internal interfaces are implementation details, not in.to interoperability contracts. The IN learns about the environment through the available TO capabilities rather than by directly inspecting simulator state. Test tooling may inspect that state independently to verify outcomes.

Physical and virtual TOs may coexist. The reference IN must not need device-specific code to adopt a self-describing TO over a supported transport. Prepared attachment hints may be supplied for providers that cannot announce themselves. The IN may still distinguish simulated and physical providers for provenance, authorization, policy and safety.

```mermaid
flowchart TD
    G["Operator / goal"] --> IN["in.haamu"]
    IN <--> M["Reasoning engine and persistent memory"]
    IN <-->|MCP| S["to.haamu-sens"]
    IN <-->|MCP| L["to.haamu-limb"]
    S <--> SB["haamu-sandbox"]
    L <--> SB
    IN <-->|MCP| P["Additional physical or virtual TOs"]
    T["Independent validation tooling"] -.-> SB
```

## Initial implementation boundaries

- Run the IN as a containerized MCP client, rather than as an MCP server for its capabilities. Its initial operator interface may be a command line.
- Keep the reasoning engine replaceable. Prefer a lightweight, local, tool-capable model for a representative constrained deployment, with optional cloud model endpoints for rapid experimentation.
- Keep the two simulated TOs independently discoverable and replaceable. Their capabilities and constraints are described by the providers, not embedded in IN-specific device definitions.
- Keep sandbox state, test fixtures and deterministic scenarios separate from IN memory. The sandbox may start with a simple simulated position, movement and obstacle-distance model.
- Use supported transport profiles. Do not rely on IPv4; IPv4 and dual-stack operation remain permitted. Future physical attachment must not require every TO to use IP.
- Treat MCP as a semantic capability interface, not a hard real-time safety mechanism. Any physical integration requires appropriate independent safeguards.

## Proposed validation sequence

| Stage | Objective | Expected evidence |
| --- | --- | --- |
| Discovery | Connect to simulated TOs without device-specific IN code. | Observed capability discovery and successful invocation of advertised tools. |
| Identity and goal-oriented admission | Start with no admitted TOs; verify a fresh individual or composite trust unit and TO binding and assess a candidate's contribution and conflicts with existing goal-critical observations before operational admission. | Challenge replay/failure tests, staged admission, a conflicting simulated observation held outside the active set, evidence for a justified admission. |
| Goal-directed behavior | Use observations and available actions to complete a simple goal. | Reproducible scenario with independent verification of the resulting state. |
| Persistent memory | Retain and reuse learned knowledge or prepared attachment hints. | Demonstrated behavior across an IN restart. |
| Composite trust | Exercise a simulated anonymous TO member within a verified group and a derived composite identity/baseline. | Evidence of scoped group verification, permitted equivalence, rejection of unauthorized composition or binding changes and dependent capability exclusion; no claim of member-level unique identity. |
| Cross-TO functional verification | Simulate a light and camera (or analogous action/observation TOs) as a composite functional challenge. | Fresh requested state changes observed through a separately checkable TO; mismatch rejection, evidence limitations and applicable trust withdrawal in simulation. |
| Provisional evidence assessment | Exercise incomplete, corroborated, conflicting and stale observations and revise the IN's working conclusions without weakening authorization. | Provenance, scope and uncertainty retained; new evidence can revise prior conclusions; unapproved actions and failed required trust checks remain denied. |
| Delegated reflex | Establish an authorized, bounded sensor-to-actuator response and exercise it without per-event model inference. | Validated trigger, action, scope, local expiry, and withdrawal of all active delegated reflexes on failed verification of an admitted TO's individual or composite trust unit; independent enforcement in the sandbox. |
| Physical integration | Add a physical TO alongside the simulated TOs. | Evidence of adoption over a supported transport without TO-specific changes to the IN. |

The initial stages should remain deliberately small. An open research question is the smallest goal-sufficient, verifiable composite where no TO has an individual identifier: compare independently checkable relationships and identification limits, not just component count. Do not treat successful simulation as proof of cryptographic identity or physical safety. The [goal-oriented integrity](goal-integrity.md) extension defines additional prospective validation work, not a claim that the initial Haamu 0.1 prototype already implements these controls. Reflexes are optional and subject to the [delegated reflex](reflexes.md) and [security](security.md) boundaries; a simulated result does not establish physical safety.

Record the architecture revision, implementation versions, configuration, expected outcomes, results and known limitations. Use the [agent-guided Architecture Review](../review/) to assess each implementation and publish reusable, scoped evidence through the [ecosystem catalogue](../ecosystem/).

## Repository and distribution

The reference implementation repository is `hlan-net/in.to-haamu`, separate from the canonical architecture repository `hlan-net/in.to`. Begin with separately runnable components in one reference project; the physical and logical boundaries need not match repository boundaries. Project-owned container images will be published through GitHub Container Registry (GHCR). Apache-2.0 is the intended license.

Implementation source, container build definitions, concrete model choices, test tooling and deployment configuration belong in the reference implementation repository. The architecture remains independent of Haamu, and architecture publication is not conditional on Haamu being complete. No particular physical product is required for the initial reference system.
