# Contributing to in.to

Contributions are welcome from people working on architecture, AI systems, embedded devices, networking, security, and independent implementations. You do not need to own a particular device, work in a particular programming language, or implement an entire robot to participate.

## What belongs here?

This repository maintains the reference architecture and shared interoperability contracts. Useful contributions include:

- Clarifying terminology, responsibilities and architecture requirements.
- Proposing or improving generic transport, discovery, security or memory-related profiles.
- Identifying contradictions, gaps, unsafe assumptions or unnecessary dependencies.
- Documenting technology-independent use cases and expected behavior.
- Sharing reproducible interoperability or conformance evidence from independently maintained implementations.
- Improving diagrams, explanations and references.

Concrete IN runtimes, TO devices, firmware, device-specific drivers and deployment packages belong in their own repositories. Experiences from those projects can inform this architecture. An implementation does not have to belong to the same organization or use the same license as in.to, subject to the applicable licensing terms.

## How to contribute

1. **Start with a GitHub issue** for a new architectural decision, requirement or interoperability profile. Explain the problem and why the architecture should address it. A small documentation fix can go directly to a pull request.
2. **Discuss the proposed change.** Consider alternatives, impact on independently developed IN and TO implementations, and how the behavior could be verified.
3. **Open a pull request.** Fork the repository or use a feature branch if you have access. Link the issue, keep the change focused, and update any affected requirements, diagrams, scenarios and references.
4. **Review and revise.** Maintainers review changes for coherence with the architecture. A proposal remains provisional until accepted. Maintainers may ask for evidence, amendments or a separate interoperability profile.

A proposal does not need a complete implementation. Make assumptions and limitations explicit, and distinguish an untested design from demonstrated behavior.

## Proposal checklist

For a substantive architecture proposal, address the relevant questions:

- What problem or use case does it address?
- What behavior or boundary should change, and why?
- What alternatives were considered?
- Does it preserve IN ownership of goals and TO ownership and self-description of capabilities?
- Can an IN use an unknown conforming TO through an already supported generic transport without a device-specific executable change?
- Does it introduce a dependency on a particular model, vendor, operating system, physical connection or network technology? If so, is it better represented as an optional profile?
- How does it affect memory, trust, authorization or physical safety where applicable?
- What evidence or verification scenario could demonstrate the intended behavior?

## Implementations and assessments

You can contribute even without changing the architecture or writing new code. Add an intentional in.to implementation or an assessment of an existing solution to the [ecosystem catalogue](ecosystem/). Copy the [entry template](ecosystem/ENTRY_TEMPLATE.md) into the relevant category, identify the solution version and architecture scope, map relevant requirements to findings and evidence, and submit a focused pull request with a link in the category index.

You may independently assess a third-party solution without its developer participating in in.to, and partial alignment or a documented gap is useful. Distinguish documentary evidence from actual tests and independently reproduced results. Share only information you are entitled to publish. A catalogue listing is not certification or endorsement. Use the [agent-oriented Architecture Review](review/) for a structured evaluation, or contribute additional reusable validation scenarios using its template. If your findings suggest an architecture change, open a separate architecture proposal.

## Documentation and licensing

Use English for shared project documentation and proposals. Prefer concise, implementation-neutral language. Cite primary standards or protocol specifications where appropriate, and identify versions when they matter. Keep device-specific details and confidential product information in their appropriate repositories.

This repository is licensed under the [Apache License 2.0](LICENSE). Contributions made for inclusion in the project are subject to the license's terms, including its contribution provisions. Submit only material you are entitled to contribute. Do not include secrets, third-party confidential information or proprietary material without permission.

See [Architecture](docs/architecture.md), [Requirements](docs/requirements.md) and [Ecosystem](docs/ecosystem.md) for the current design.
