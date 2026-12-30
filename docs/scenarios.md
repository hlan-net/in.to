# Logical interaction scenarios

These scenarios describe expected architecture behavior, not executable examples or a selected hardware platform.

## Observe and act

1. An IN receives a task and its constraints.
2. It discovers, verifies and authorizes an observation provider and an action provider.
3. The observation provider returns contextual information with suitable provenance and freshness.
4. The IN proposes an action, checks applicable policy and invokes the capability.
5. The action provider independently validates the request and reports its outcome.
6. The IN evaluates the result and reassesses the task.

The common network interaction can be demonstrated without IPv4. An implementation may also demonstrate an IPv4 or dual-stack path, or a supported direct attachment without IP.

## Previously unknown TO and prepared memory

1. An IN already supports a generic direct attachment profile but has no knowledge of a new TO provider.
2. An authorized prepared memory supplies a locator for a provider that cannot announce itself on the attachment.
3. The IN uses the existing profile to contact the provider and establish trust.
4. The provider supplies its own capability descriptions and local constraints through MCP.
5. The IN selects and uses an authorized capability according to its goal, and may retain useful learned memory.
6. After restart or reconnection, the IN can reuse the locator but verifies identity, current capability availability and authorization again.

No IN firmware modification, TO-specific driver or executable semantic adapter is required. A transport that supports automatic discovery may omit the locator hint.

## External context and authority

An IN may request relevant context from a separately trusted provider. The provider may disclose the requested information, reject the request or require an additional condition. Likewise, a provider may offer an operation using protected material without disclosing the material itself. The IN remains responsible for task orchestration; the provider remains responsible for its own access policy.

## Optional delegated reflex

An IN observes a situation and identifies a beneficial bounded local response. It proposes and obtains applicable authority for a rule connecting an observation to an action. Participating TO providers accept or reject the rule according to their own conditions. In a simulated or otherwise appropriately controlled environment, the event triggers the approved response without waiting for another inference step. Independent safeguards remain effective. The rule has a defined lifecycle, including expiry or revocation and behavior when the IN is unavailable. See [delegated reflexes](reflexes.md).

## Failure and degradation

An untrusted capability is advertised, a request violates a declared constraint, an observation becomes stale, a provider becomes unavailable, or reasoning fails. The IN must not treat a failed or unauthorized interaction as a successful operation. Where relevant, a TO independently enforces operating bounds and safe-state behavior.

Individual implementations develop executable scenarios that demonstrate these behaviors for their selected technology.
