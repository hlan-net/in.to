# in.to

**Intelligent Nucleus · Tools & Observations**

An open, AI-native reference architecture for modular intelligent systems operating in physical or digital environments.

> Status: draft architecture. This repository defines roles, principles, boundaries and shared interoperability requirements. It is not a product repository or a reference runtime.

## Concept

An intelligent system should own its goals, reason about its environment, and choose independently provided capabilities without hard-coding the devices and services that provide them.

- **IN — Intelligent Nucleus:** the logical owner of the system's goals and the decisions about which available capabilities to use. It maintains memory and context, plans and coordinates authorized actions using an interchangeable reasoning engine.
- **TO — Tools & Observations:** independent owners and self-describers of their capabilities. They may expose sensing, actuation, information, storage, identity, trust or other services through the Model Context Protocol (MCP). A TO may enforce local conditions but need not know the IN's system-level goals.

```mermaid
flowchart TD
    U["Operator / mission"] --> IN["IN — Goals and reasoning"]
    IN <--> MEM["Memory: prepared hints and learned experience"]
    IN <--> R["Reasoning engine"]
    IN --> P["Policy and capability broker"]
    P <-->|MCP over supported transports| N["Self-describing TO providers"]
    N <--> S["Sensing and actuation"]
    N <--> M["Memory and information"]
    N <--> T["Identity and trust"]
    L["Independent enforcement / local control"] --- S
    L --- T
```

## Principles

- Model-independent reasoning; local inference is a first-class option.
- MCP is independent of the physical attachment. IP networking is one possible transport family; IPv6 is its common baseline without dependency on IPv4. IPv4 and dual-stack operation are permitted.
- MCP as a semantic capability interface, not a hard real-time control protocol.
- Self-describing, independently replaceable and authenticated capability providers. No TO-specific firmware, drivers or executable knowledge is required on the IN for a conforming TO over a supported transport.
- Goal-oriented system integrity: begin with no admitted TOs, verify an individual or composite trust unit and each TO's binding to it, evaluate each candidate's justified contribution and conflicts before admission, and reassess the active set as goals, evidence or trust change. Individual TO identifiers are not mandatory. Loss of verified trust for an admitted TO invalidates IN-delegated reflexes.
- Persistent memory may be learned or provisioned in advance, including attachment hints for providers that cannot announce themselves.
- Local policy enforcement and safety independent of model inference. Optional IN-authorized reflexes may execute locally or between TOs within bounded authority.
- Evidence-oriented reasoning: observations and integrity assessments are provisional, scoped and revisable; goal relevance, truth assessment and authority to act are distinct. Required trust checks and independent safety constraints remain enforceable.
- No mandatory cloud, public DNS or particular hardware platform.
- Logical architecture separated from deployment topology and implementation.

The architecture specifies what an IN or TO must provide and how they interact, not a particular processor, operating system, programming language, physical field bus or inference product.

## Repository

| Document | Purpose |
| --- | --- |
| [Architecture](docs/architecture.md) | Logical roles, components and system boundaries |
| [Requirements](docs/requirements.md) | Architecture-level requirements and verification objectives |
| [Networking](docs/networking.md) | Generic transport profiles, IP networking and discovery |
| [Memory](docs/memory.md) | Persistent memory, prepared hints and learned knowledge |
| [Delegated reflexes](docs/reflexes.md) | Optional IN-authorized local or peer responses |
| [Security](docs/security.md) | Trust, independent enforcement and physical safety |
| [Goal-oriented system integrity](docs/goal-integrity.md) | Identity challenges, incremental capability admission, conflict evaluation and reflex invalidation |
| [Ecosystem architecture](docs/ecosystem.md) | Separation of architecture and implementation repositories |
| [Haamu reference implementation](docs/haamu.md) | Proposed virtual reference system and validation environment (non-normative) |
| [Ecosystem catalogue](ecosystem/) | Independent implementations and assessments of existing solutions |
| [Architecture Review](review/) | Agent-guided role classification, assessment and reusable validation |
| [Scenarios](docs/scenarios.md) | Technology-independent interaction scenarios |
| [Specifications](specifications/) | Shared interoperability contract areas |
| [Roadmap](ROADMAP.md) | Architecture and specification development |

## Implementations

Concrete IN runtimes, TO services, devices, firmware, drivers, deployment packages and reference hardware belong in separate repositories. They may independently claim conformance to a published version of the architecture and relevant profiles; this repository does not imply conformance for any particular product.

For an illustrative hardware-platform assessment, see [Flipper One as a prospective IN host](ecosystem/assessments/flipper-one.md). This is a hypothetical integration, not an existing in.to implementation or required hardware.

Project-owned implementation container images will use GitHub Container Registry (GHCR). This architecture repository has no container image.

## Contributing

Architecture proposals, documentation improvements, use cases and evidence from independent implementations are welcome. Contributors can also add their own implementations or independently evaluate existing solutions in the [ecosystem catalogue](ecosystem/), including partial alignment and untested gaps. Use the [agent review task](review/AGENT_REVIEW.md) to evaluate a project with an agent in that project's context. Start with an issue for substantive proposals or submit a pull request for a focused documentation fix. See [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution process.

## Scope and license

in.to is not a foundation model, operating system, fieldbus standard, certified safety controller or claim of compatibility with another ecosystem such as Matter.

This project is licensed under the [Apache License, Version 2.0](LICENSE) (SPDX: `Apache-2.0`). Publication remains subject to maintainer approval.
