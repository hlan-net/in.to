# Requirements

Status: draft 0.1. Requirements are baseline design targets; conformance has not been demonstrated.

Priority: **MVP** = needed for the initial software proof of concept; **Later** = required before the indicated wider deployment or still to be designed.

| ID | Priority | Requirement | Acceptance evidence |
| --- | --- | --- | --- |
| IN-01 | MVP | The IN exposes a replaceable reasoning-model adapter. | A deterministic test adapter and one real model adapter execute the same scenario. |
| IN-02 | MVP | The IN discovers or configures TO endpoints and negotiates MCP sessions. | Two simulated peripherals appear in the catalog and return capabilities. |
| IN-03 | MVP | The IN tracks available capabilities and device health. | Disconnect a TO; it becomes unavailable, then is rediscovered and reverified. |
| IN-04 | MVP | The IN holds observations with provenance, timestamps, quality and freshness. | An expired observation cannot authorize a dependent action. |
| IN-05 | MVP | All proposed device calls pass policy and input validation before transmission. | A forbidden tool or out-of-range parameter is denied and logged. |
| IN-06 | MVP | The runtime records action requests, outcomes and policy decisions. | The scenario can be reconstructed from audit events without model secrets. |
| IN-07 | MVP | Model outages produce controlled degradation. | Stop the model service; no new model-driven actuator commands are issued. |
| IN-08 | Later | An offline deployment runs without a mandatory remote service. | Run a local model and TO nodes with WAN access disabled. |
| TO-01 | MVP | A native peripheral provides an MCP service using the network profile. | An independent client can initialize and call its advertised operation. |
| TO-02 | MVP | Capability schemas define typed arguments and bounded operations. | Invalid inputs are rejected by the peripheral itself. |
| TO-03 | MVP | Each peripheral has a stable, enrolled identity independent of its address. | A device address change preserves identity; an untrusted replacement is denied. |
| TO-04 | MVP | Actuator commands have explicit completion or failure semantics. | A simulated operation reports its outcome; an uncertain result is not blindly retried. |
| TO-05 | Later | Hardware controllers enforce local safe states and watchdogs. | Physically validated loss-of-communication and emergency-stop tests. |
| NET-01 | MVP | The native peripheral network operates over IPv6 without an IPv4 dependency. | End-to-end discovery and MCP operation with IPv4 disabled on the test segment. |
| NET-02 | MVP | DNS-SD can discover TO candidates without public DNS. | A new peripheral is discovered on the isolated link. |
| NET-03 | Later | 10BASE-T1S is evaluated for the intended topology and workload. | Measured throughput, latency, jitter, error behavior, cabling and node-count limits. |
| SEC-01 | MVP | Untrusted, unauthenticated or unauthorized TO interfaces cannot control physical actions. | Negative enrollment and authorization tests. |
| SEC-02 | Later | Firmware identity, updates, key protection, revocation and commissioning are defined for actual hardware. | Documented lifecycle and security tests. |
| REL-01 | Later | The core is buildable for Linux AMD64 and ARM64. | CI builds and tests both target architectures. |
| REL-02 | Later | Container releases use GHCR and versioned OCI images. | Verified pull and execution from GHCR after maintainer-approved release. |

## Non-functional constraints

- No hard real-time guarantees are assigned to model inference, MCP or ordinary IP transport.
- No single timing budget is imposed before workloads and selected hardware are measured.
- The MVP is simulated or uses low-risk peripherals; physical motion is a separate validation milestone.
- No mandatory public DNS, public cloud, or public network exposure for native peripheral operation.
- Failure and recovery semantics must be explicit, particularly for actions that are not safely repeatable.
- Prefer protocol conformance and interchangeable components over vendor-specific shortcuts.

Additional targets for power, resource usage, startup time, deployment scale and availability will be established during hardware evaluation.
