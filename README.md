# in.to

**Intelligent Nucleus · Tools & Observations**

An open, AI-native reference architecture for modular robots and other physically embodied intelligent systems.

> Project status: design and bootstrap (pre-alpha). This repository defines an architecture and a path to a reference implementation. It does not yet contain a working robot runtime.

## Concept

A robot should be able to reason about its environment and use discoverable physical capabilities without having to hard-code every peripheral into its application.

**IN (Intelligent Nucleus)** is the decision-making core: it maintains context, interprets observations, plans actions, and coordinates capabilities through a generative AI model or another interchangeable reasoning engine.

**TO (Tools & Observations)** is the peripheral layer: sensors, actuators, and local controllers expose high-level capabilities through Model Context Protocol (MCP) services.

```mermaid
flowchart TD
    U["Operator / mission"] --> IN["IN — Intelligent Nucleus"]
    IN <--> M["Local or remote reasoning model"]
    IN --> P["Policy and capability broker"]
    P <-->|MCP over IPv6| N["Peripheral network"]
    N <--> S["TO — Sensors"]
    N <--> A["TO — Actuator controllers"]
    N <--> D["TO — Other capabilities"]
    A --> HW["Physical actuators"]
    F["Independent safety interlocks"] --> HW
```

## Design principles

- Model-independent reasoning; local inference is a first-class option.
- IPv6-only communication on the native peripheral network.
- MCP as the semantic capability interface, not a hard real-time control bus.
- Discoverable, independently replaceable and authenticated peripherals.
- Local deterministic control and safety independent of the model.
- Local robot operation without mandatory cloud or public DNS dependencies.
- Open specifications, hardware independence and incremental prototyping.

The initial wired field-network candidate is **10BASE-T1S single-pair Ethernet**. Conventional Ethernet will be used for the first software experiments. Other physical transports can be evaluated without changing the capability interface.

## Repository

| Path | Purpose |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | Architecture and system boundaries |
| [docs/requirements.md](docs/requirements.md) | Draft system requirements |
| [docs/networking.md](docs/networking.md) | IPv6, discovery and field-network design |
| [docs/security.md](docs/security.md) | Trust and physical safety |
| [specifications/](specifications/) | Draft interoperability profile |
| [core/](core/) | Future IN reference implementation |
| [peripherals/](peripherals/) | Future TO reference implementations |
| [reference-hardware/](reference-hardware/) | Hardware evaluation |
| [examples/](examples/) | Integration examples and test scenarios |
| [ROADMAP.md](ROADMAP.md) | Incremental implementation plan |

## Distribution

Repository: [hlan-net/in.to](https://github.com/hlan-net/in.to).

The planned container distribution is GitHub Container Registry (GHCR), under `ghcr.io/hlan-net/in.to`. The reference core is intended to support Linux ARM64 and AMD64. No container image has been published yet.

## Project scope

in.to is not a new foundation model, a replacement for motor-control firmware, a certified safety controller, a proprietary robot operating system, or a claim of Matter interoperability. It uses established protocols where practical and specifies the integration profile that makes them useful together.

## License

The intended release is open source. License selection and publication are pending maintainer approval; the MIT License is proposed.

