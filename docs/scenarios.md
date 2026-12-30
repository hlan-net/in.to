# Logical interaction scenarios

These scenarios describe expected architecture behavior, not executable examples or a selected hardware platform.

## Observe and act

1. An IN receives a task and its constraints.
2. It discovers, verifies and authorizes an observation provider and an action provider.
3. The observation provider returns contextual information with suitable provenance and freshness.
4. The IN proposes an action, checks applicable policy and invokes the capability.
5. The action provider independently validates the request and reports its outcome.
6. The IN evaluates the result and reassesses the task.

The common interaction can be demonstrated without IPv4. An implementation may also demonstrate an IPv4 or dual-stack path.

## External context and authority

An IN may request relevant context from a separately trusted provider. The provider may disclose the requested information, reject the request or require an additional condition. Likewise, a provider may offer an operation using protected material without disclosing the material itself. The IN remains responsible for task orchestration; the provider remains responsible for its own access policy.

## Failure and degradation

An untrusted capability is advertised, a request violates a declared constraint, an observation becomes stale, a provider becomes unavailable, or reasoning fails. The IN must not treat a failed or unauthorized interaction as a successful operation. Where relevant, a TO independently enforces operating bounds and safe-state behavior.

Individual implementations develop executable scenarios that demonstrate these behaviors for their selected technology.
