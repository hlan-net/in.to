# Logical interaction scenarios

These scenarios describe expected architecture behavior, not executable examples or a selected hardware platform.

## Observe and act

1. An IN receives a task and its constraints.
2. Starting with no admitted TOs, it discovers candidate observation and action providers, verifies their trust units and capability bindings, evaluates their justified contribution and admits authorized capabilities.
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
5. The IN evaluates its contribution and potential conflicts before admitting the authorized capability; it may retain useful learned memory.
6. After restart or reconnection, the IN can reuse the locator but verifies identity, current capability availability and authorization again.

No IN firmware modification, TO-specific driver or executable semantic adapter is required. A transport that supports automatic discovery may omit the locator hint.

## Goal-oriented capability admission

An IN has a goal to remain upright and has admitted relevant orientation and motion providers and stabilization capability. A candidate microphone reports wind-like sound. Verify its identity and evaluate it separately from the active system; do not treat sound alone as evidence of a fall when the established observations indicate no loss of balance. Keep any unvalidated corrective use out of the admitted set. If evidence later establishes a useful contribution or detects an existing sensor fault, reconsider the justified scope without assuming established sensors are infallible. Independent safety responses are not delayed or disabled. See [goal-oriented system integrity](goal-integrity.md).

## Anonymous component within a verified composite

A simple sensor has no individual serial number or credential. Verify the trusted measurement assembly, the sensor's approved attachment or equivalent role, and relevant composition or operating evidence before using independently described capabilities exposed from that unit. Alternatively, verify a composite against an authorized derived identity and integrity baseline through a trusted observation path. A changed unapproved composition or failed verification excludes dependent capabilities and invalidates delegated reflexes; re-evaluate the unit before admitting it again. The IN does not claim individual sensor authentication where it cannot establish it. See [goal-oriented system integrity](goal-integrity.md).

## Cross-TO functional verification

A light TO has no individual hardware identifier; a camera TO can observe its effect. In a bounded simulated or safe test environment the IN verifies the applicable trust boundaries and independently checkable capability paths, requests a fresh safe sequence of illumination state changes and compares the camera's attributed observations with the expected effects. A match provides evidence of the light's current operation and the composite's actuation-observation relationship. A mismatch or missing observation is a failed functional check, not proof of malicious activity. Evaluate the evidence under the declared trust policy. A recorded or fabricated camera response, an observationally equivalent replacement, or common-mode compromise may limit the identity assurance; do not claim cryptographic individual authentication. If a required check of an admitted composite fails, apply the trust withdrawal rules. See [goal-oriented system integrity](goal-integrity.md).

## External context and authority

An IN may request relevant context from a separately trusted provider. The provider may disclose the requested information, reject the request or require an additional condition. Likewise, a provider may offer an operation using protected material without disclosing the material itself. The IN remains responsible for task orchestration; the provider remains responsible for its own access policy.

## Optional delegated reflex

An IN observes a situation and identifies a beneficial bounded local response. It proposes and obtains applicable authority for a rule connecting an observation to an action. Participating TO providers accept or reject the rule according to their own conditions. In a simulated or otherwise appropriately controlled environment, the event triggers the approved response without waiting for another inference step. Independent safeguards remain effective. The rule has a defined lifecycle, including bounded expiry or revocation and behavior when the IN is unavailable. A failed verification of an admitted TO's trust unit invalidates all active IN-delegated reflexes; locally enforced expiry covers loss of revocation delivery, and independent safety remains intact. See [delegated reflexes](reflexes.md).

## Failure and degradation

An untrusted capability is advertised, a request violates a declared constraint, an observation becomes stale, a provider becomes unavailable, or reasoning fails. The IN must not treat a failed or unauthorized interaction as a successful operation. Where relevant, a TO independently enforces operating bounds and safe-state behavior.

Individual implementations develop executable scenarios that demonstrate these behaviors for their selected technology.
