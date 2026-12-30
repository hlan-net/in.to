# Reference hardware

The architecture is hardware-independent. A reference configuration has not been selected.

## Evaluation candidates

- Linux SBC (for example, Raspberry Pi or a comparable device) for the initial IN runtime.
- An embedded local inference accelerator as an optional model-hosting component.
- Conventional Ethernet adapters and two simulated TO services for the initial network proof.
- 10BASE-T1S PHY/MAC hardware and compatible controllers for a subsequent wired field-network prototype.
- Flipper One as a platform to evaluate if its available hardware, operating system, IPv6 connectivity, model access and expansion interfaces meet the project requirements.

## Evaluation criteria

Compute and memory, local inference support, Linux or supported firmware ecosystem, IPv6-only networking, MCP implementation feasibility, hardware expansion, power, lifecycle support, component availability, and reproducible development and deployment.

A real field-network prototype follows the software MVP. It will document actual hardware revisions, interfaces, measured performance and failure modes. No compatibility or availability is claimed for any candidate at this stage.
