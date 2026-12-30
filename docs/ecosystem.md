# Architecture and implementation ecosystem

## Repository boundaries

`hlan-net/in.to` is the canonical architecture repository. It defines what interoperable intelligent systems are expected to do and how their logical roles relate. It does not contain concrete runtimes, device-specific code, firmware, product designs or deployment manifests. Its [ecosystem catalogue](../ecosystem/) indexes implementations and scoped evidence-based assessments without certifying any product.

Separate repositories may implement one or more roles:

| Repository category | Responsibility |
| --- | --- |
| IN implementation | Reasoning integration, orchestration, context and capability management for a chosen runtime |
| TO implementation | A particular capability service or device, including its local enforcement |
| Reference platform | Assembly, hardware selection, firmware, network design and deployment instructions for an actual system |
| Integration / conformance | Reproducible tests, adapters and interoperability evidence |

TO-specific driver code and capability definitions belong to the separate TO implementation, not IN firmware. A generic transport adapter in an IN carries messages and locates endpoints, rather than describing the capabilities of individual products. A separate implementation may encompass several logical responsibilities. Repository structure and process boundaries are not architectural boundaries. Implementations need not belong to the same GitHub organization.

Possible project-owned repository names include `in.to-core`, `in.to-<capability>` and `in.to-platform-<name>`. These are examples only; no such repositories are created or reserved by this document.

## Dependencies and conformance

The architecture must not depend on any one implementation. Implementations reference an explicit architecture version and the applicable interoperability profiles. Each declares which requirements it satisfies and which constraints or deviations apply. Architectural decisions arise from independent evidence, rather than automatically inheriting one product's design choices.

## Ecosystem catalogue

Independent implementations may contribute links and evidence to the [implementation catalogue](../ecosystem/implementations/). Existing solutions can also be evaluated against the reference architecture in the [assessment catalogue](../ecosystem/assessments/), even if they were not designed for in.to. An evaluation records the relevant version, requirement mapping, evidence and limitations. A listing does not make the implementation normative or establish certification, endorsement or physical safety.

## Distribution

Project-owned containerized implementations use GitHub Container Registry (GHCR), not Docker Hub as a release registry. For example, an implementation named `hlan-net/in.to-core` could publish an image at `ghcr.io/hlan-net/in.to-core`.

Implementation repositories own their build automation, platform targets, releases, images and package visibility. The architecture repository has no runtime image or device-specific CI pipeline. Repository visibility and package visibility are separate release decisions.

## Publication

Review the architecture independently of implementation or product release schedules. Do not include private product design information or link private product repositories from a public architecture release without the maintainer's explicit approval.
