# Memory

Status: draft 0.4.

Memory is persistent information available to the IN as runtime data, distinct from executable firmware and from the authority of a TO's own capability definitions. The IN owns the system's goals and decisions, and can retain knowledge over time. The physical storage mechanism is an implementation choice: memory may be internal, external or offered through an independently trusted TO.

## Origins of memory

The architecture distinguishes prepared memories from learned memories by provenance, not by requiring different storage systems.

- **Prepared memory:** information supplied before or during operation by an authorized source, such as a goal, instruction or hint about where a TO can be reached.
- **Learned memory:** information acquired through observation, interaction or prior experience, such as a previously encountered provider, a remembered locator or a result.

Memory may inform reasoning and discovery. It does not silently grant permissions, replace a provider's current description or create executable device support.

## Attachment hints

A prepared memory can contain enough information to reach a TO that is not automatically discoverable through its physical attachment. A learned memory may preserve the same kind of locator after an earlier encounter.

An illustrative logical record, not a proposed wire or storage format:

| Information | Purpose |
| --- | --- |
| Transport profile | A generic profile already supported by the IN |
| Attachment locator | Parameters appropriate to the profile, for example a bus reference and target address |
| Provenance | Who supplied the hint or where it was learned |
| Validity or freshness | Whether the hint should be rechecked or retired |

The hint says **where and how to contact** a provider, not **what the provider can do**. Once reached, the TO supplies its own capability descriptions through the agreed protocol; the IN independently verifies the relevant individual or composite trust unit, its binding to the provider and authorization. Prepared memory may carry a verified reference to a prior trust-unit baseline, not authority to accept an unverified identity or changed composition. A locator can become stale, be reused by another device or be incorrect. Remembering a capability description does not make it current.

Learned memories may also inform a proposed [delegated reflex](reflexes.md), and may retain its established rule, version or observed outcomes as appropriate. Remembering a proposed or previously active rule does not itself authorize reactivation or physical action. Persist prior admission assessments, evidence, goal dependencies and uncertainty with provenance and validity; at bootstrap these are candidate evidence, not restored operational authority. See [goal-oriented system integrity](goal-integrity.md).

## Lifecycle and bootstrap

The IN requires a way to retain relevant memories across restarts. Memory access, retention, integrity, privacy and revocation are governed by policy. Storage format, database, physical location and representation are not prescribed.

If a memory provider is external and not automatically discoverable, the bootstrap path to reach it must be available independently of that provider; otherwise locating the memory would depend on memory not yet accessible. This path may itself be provisioned as minimal prepared information.

An IN can use new TO providers and accumulate memory without changing its executable or acquiring a device-specific driver. Updates to memory must be distinguishable from software or firmware changes and from authorization decisions.
