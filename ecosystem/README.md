# in.to ecosystem catalogue

This catalogue makes independent implementations and assessments of existing solutions discoverable. It is an evidence-oriented index, not a certification program or list of approved vendors.

## Two ways to participate

| Entry type | Purpose |
| --- | --- |
| [Implementations](implementations/) | Projects or products intentionally implementing one or more in.to architecture responsibilities or interoperability profiles. |
| [Assessments](assessments/) | Evaluations of existing products, libraries, protocols or platforms against the in.to architecture, including partial alignment and gaps. |

An implementation can also have one or more separate assessments. Existing solutions do not have to adopt the in.to name or change their source code to be evaluated. An assessment can be performed independently by someone other than the project's maintainer; identify that relationship.

Open-source and commercial solutions may be listed. Keep source code, firmware, product designs and implementation-specific test tooling in their own repositories or distribution channels. Do not copy proprietary or confidential material here.

## Agent-guided review

The [in.to Architecture Review](../review/) is the default structured way to evaluate a project. Give an agent in the target project context the [review task](../review/AGENT_REVIEW.md). Role classification comes first; assessments can document the resulting role, partial alignment, unknowns and evidence. Review reports may remain private or be shared with the catalogue at the contributor's discretion.

## How to add an entry

1. Choose the appropriate category and copy [ENTRY_TEMPLATE.md](ENTRY_TEMPLATE.md) into that directory, using a clear, stable filename.
2. Identify the solution, its version or evaluated configuration, your relationship to it, and the in.to architecture revision and profile scope being assessed.
3. Map relevant [requirements](../docs/requirements.md) to findings and evidence. Partial results, gaps and unknowns are useful. Include links to source, public documentation, reproducible tests or results that can be shared.
4. Add a link to the new entry in the corresponding category README and submit a pull request. You can also start with an issue if the scope or evidence is uncertain.

## Evidence and interpretation

Distinguish a proposal, documentary assessment, observed test, or independently reproduced result. Identify the exact environment and versions when relevant. Date the assessment so it can be revisited as a product or architecture changes.

An entry may describe only a subset of the architecture. A listing or accepted pull request does not verify every claim, imply product endorsement, certify interoperability or establish physical safety. There is no certified conformance program at this draft stage; do not use full-conformance language without defining and substantiating its scope.

Evidence may reveal an architectural assumption that needs revision. Raise such changes separately through the [architecture contribution process](../CONTRIBUTING.md).
