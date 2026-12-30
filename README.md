# in.to

**Intelligent Nucleus · Tools & Observations**

An open, AI-native reference architecture for modular intelligent systems operating in physical or digital environments.

> Status: draft architecture. This repository defines roles, principles, boundaries and shared interoperability requirements. It is not a product repository or a reference runtime.

## Concept

An intelligent system should reason about its environment and use discoverable capabilities without hard-coding the devices and services that provide them.

- **IN — Intelligent Nucleus:** the logical decision-making core. It interprets goals and observations, maintains context, plans and coordinates authorized actions using an interchangeable reasoning engine.
- **TO — Tools & Observations:** independent capability providers. These may expose sensing, actuation, information, storage, identity, trust or other services through the Model Context Protocol (MCP).

```mermaid
flowchart TD
    U["Operator / mission"] --> IN["IN — Intelligent Nucleus"]
    IN <--> R["Reasoning engine"]
    IN --> P["Policy and capability broker"]
    P <-->|MCP over IPv6| N["TO capability network"]
    N <--> S["Sensing and actuation"]
    N <--> M["Memory and information"]
    N <--> T["Identity and trust"]
    L["Independent enforcement / local control"] --- S
    L --- T
```

## Principles

- Model-independent reasoning; local inference is a first-class option.
- IPv6 as a common network baseline, without dependency on IPv4. IPv4 support and dual-stack operation are permitted.
- MCP as a semantic capability interface, not a hard real-time control protocol.
- Discoverable, independently replaceable and authenticated capability providers.
- Local policy enforcement and safety independent of model inference.
- No mandatory cloud, public DNS or particular hardware platform.
- Logical architecture separated from deployment topology and implementation.

The architecture specifies what an IN or TO must provide and how they interact, not a particular processor, operating system, programming language, physical field bus or inference product.

## Repository

| Document | Purpose |
| --- | --- |
| [Architecture](docs/architecture.md) | Logical roles, components and system boundaries |
| [Requirements](docs/requirements.md) | Architecture-level requirements and verification objectives |
| [Networking](docs/networking.md) | IPv6, MCP, discovery and transport boundaries |
| [Security](docs/security.md) | Trust, independent enforcement and physical safety |
| [Ecosystem](docs/ecosystem.md) | Separation of architecture and implementation repositories |
| [Scenarios](docs/scenarios.md) | Technology-independent interaction scenarios |
| [Specifications](specifications/) | Shared interoperability contract areas |
| [Roadmap](ROADMAP.md) | Architecture and specification development |

## Implementations

Concrete IN runtimes, TO services, devices, firmware, drivers, deployment packages and reference hardware belong in separate repositories. They may independently claim conformance to a published version of the architecture and relevant profiles; this repository does not imply conformance for any particular product.

Project-owned implementation container images will use GitHub Container Registry (GHCR). This architecture repository has no container image.

## Scope and license

in.to is not a foundation model, operating system, fieldbus standard, certified safety controller or claim of compatibility with another ecosystem such as Matter.

The intended release is open source. License selection and publication are pending maintainer approval; the MIT License is proposed.
