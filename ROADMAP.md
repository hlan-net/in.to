# Architecture roadmap

Status: proposed. Milestones describe the evolution of the reference architecture rather than product delivery commitments.

| Milestone | Outcome | Completion evidence |
| --- | --- | --- |
| A0 — Scope and principles | Shared vocabulary, logical roles, architecture boundaries and ecosystem structure | Maintainer reviews initial architecture and license. |
| A1 — Logical architecture | IN and TO responsibilities, interaction planes and lifecycle | Reviewed requirements and architecture-level scenarios. |
| A2 — Interoperability baseline | Versioned common contracts for self-description, MCP transport profiles, memory-assisted discovery and trust | Agreed profile scope and compatibility requirements. |
| A3 — Independent validation | Feedback from separately maintained implementations | Conformance evidence and documented interoperability gaps. |
| A4 — Architecture release | Versioned, publicly reviewable architecture and applicable profiles | Published documents, traceable changes and scope of validation. |

## Implementation work

Runtime development, model integration, embedded devices, physical field networks, firmware, hardware design and container delivery take place in separate repositories. These activities can inform architecture decisions and supply verification evidence, but are not part of this repository's release backlog.

Project-owned implementation images are distributed via GHCR. See [ecosystem](docs/ecosystem.md).

## Before public publication

- Apache License 2.0 selected and included in [LICENSE](LICENSE).
- Review the logical architecture, terminology, safety boundaries and protocol references.
- Review commit metadata and repository content. Keep private implementation and product details out of the public architecture.
- Keep this repository private until the maintainer explicitly authorizes publication.
- Decide on the first architecture version independently of the readiness of any implementation.
