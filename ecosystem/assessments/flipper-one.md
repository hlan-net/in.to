# Flipper One as a prospective IN platform

| Field | Value |
| --- | --- |
| Entry type | Hypothetical platform suitability assessment |
| Project, product or solution | Flipper One (Flipper Devices) |
| Source or product URL | [Flipper One](https://flipper.net/pages/flipper-one) |
| Evaluated version, commit or configuration | Public development specifications; no production hardware or software revision tested |
| Scope | Candidate hardware and OS platform for an IN implementation |
| in.to architecture revision | Draft 0.4, commit `5a7c7a608fa91a3531ee5430b5913e023436eeb3` |
| Interoperability profile | Not selected or tested |
| Date of assessment | 2026-12-30 |
| Contributor and relationship | Independent in.to project assessment |
| Assessment state | Hypothetical, documentation-based; not a conformance assessment |

## Scope and summary

Flipper One is an example of a portable, extensible embedded computing platform on which an IN implementation could potentially run. The manufacturer describes a Linux-oriented design with application processing, AI acceleration and an independent low-power controller. The device is under development; its documented specifications may change [1–3].

The classification is **candidate IN host (enabling platform)**, not an existing conforming IN. The presence of an NPU, Linux, physical interfaces or a microcontroller does not establish goal ownership, a reasoning loop, MCP interoperability or self-describing capabilities.

## Documented platform characteristics

| Documented design characteristic | Relevance to a hypothetical IN deployment |
| --- | --- |
| Rockchip RK3576 application processor, Linux, NPU rated at 6 TOPS (INT8) [1, 2] | Candidate for a lightweight on-device reasoning engine and orchestration runtime. NPU model compatibility, tool-use reliability, latency and available software must be measured; TOPS is not an LLM benchmark. |
| Planned 4/8/16 GB RAM and 64/128 GB internal flash configurations [1] | Potential capacity for local inference, application state and persistent memory. Evaluate the selected configuration and workload rather than assuming suitability. |
| USB host connectivity, two Gigabit Ethernet ports, Wi-Fi 6E and expansion interfaces including UART and I²C [1, 3] | Candidate physical attachments for independent TOs. Generic MCP transport bindings and discovery are separate software requirements. |
| RP2350-family low-power MCU, separate from the application processor [2, 3] | Demonstrates a useful separation of application processing and device-local functions. Does not itself establish a TO role, delegated reflex, independent safety mechanism or real-time guarantee. |
| Portable UI, buttons and power management [1, 3] | Possible interface for goals, status, approvals and operation away from fixed infrastructure. |

## Hypothetical deployment

A future IN runtime, potentially derived from [Haamu](../../docs/haamu.md), could run in Linux userspace on Flipper One, with a replaceable local reasoning engine and optional external model endpoint. A generic MCP client would locate and negotiate with independent TOs over supported transport profiles. Local storage could retain learned context and prepared attachment hints.

```mermaid
flowchart TD
    U["Operator / goals"] --> IN["Proposed IN runtime on Flipper One Linux"]
    IN <--> R["Local or optional remote reasoning engine"]
    IN <--> M["Persistent memory"]
    IN --> P["Policy and capability selection"]
    P <-->|Generic MCP over supported profiles| TO["Independent physical or virtual TOs"]
    MCU["Existing low-power MCU / device-local functions"] --- IN
```

This diagram proposes an integration, not the manufacturer's current software architecture. Internal peripherals would only be logical TOs if an appropriate independent capability provider exposed their own self-description and enforced applicable constraints. Standard platform drivers are not automatically TO providers; the IN must not need new TO-specific executable knowledge for a conforming device over a supported profile.

## Architecture alignment: open questions

The documented hardware offers enabling characteristics but no tested architecture behavior. The following findings apply to the unimplemented hypothetical IN configuration, not to the quality or completeness of the manufacturer's product.

| Requirement ID | Finding | Evidence or explanation |
| --- | --- | --- |
| IN-01, IN-08 | Unknown | Local inference appears plausible based on the architecture and advertised accelerator. Demonstrate a compatible model, replaceability and operation without a mandatory remote service. |
| IN-09 | Unknown | Implement and demonstrate system-level goal ownership and authorized capability selection. |
| IN-02, IN-03, IN-10 | Unknown | Physical ports are documented. Demonstrate generic MCP negotiation, capability tracking and adoption of previously unknown TOs without modifying the IN executable. |
| IN-04, IN-11 | Unknown | Persistent storage is documented. Demonstrate preservation, provenance and revalidation of context and attachment hints. |
| IN-05, IN-06, IN-07 | Unknown | Policy enforcement, action accounting and controlled failure require runtime evidence. |
| NET-01, NET-02, NET-04 | Unknown | Test an IPv4-independent network profile (IPv6) or a supported direct non-IP profile, discovery or prepared hints, and preservation of MCP semantics. IPv4 support is not excluded. |
| NET-03 | Unknown | Link suitability, timing, power and reliability require workload-specific tests. |
| SEC-01, SEC-02 | Unknown | Provider authentication, authorization and credential lifecycle must be implemented and tested. |
| INT-01 | Unknown | No in.to version or supported profile declaration is established for this configuration. |
| TO-01–TO-05 | Out of scope | External TOs and internal peripheral capability-provider implementations are not part of this platform-only assessment. |
| REF-01, REF-02 | Out of scope | Optional delegated reflexes are not assumed for the initial hypothetical implementation. |

## Suggested validation

1. Once suitable hardware and software are available, run a small tool-capable local model and an IN runtime; measure memory, power, latency and successful structured tool use.
2. Connect simulated MCP TOs and repeat a Haamu goal-directed scenario with the same architectural boundaries.
3. Exercise an IPv6-only network or a supported direct non-IP transport; attach an independent physical TO using its own self-description and, if necessary, a prepared locator hint.
4. Verify persistence across restart, authorization failures, lost connectivity and controlled reasoning-engine failure.
5. Record hardware, software, model and profile versions and reproducible results using the [agent-guided Architecture Review](../../review/).

No implementation inspection, hardware tests, inference benchmarks or conformance tests were performed. The assessment uses public manufacturer documentation only. It does not claim cooperation with or endorsement by Flipper Devices, and no Flipper One dependency is introduced into in.to or Haamu.

## References

All sources accessed 2026-12-30.

1. Flipper One Documentation — [Technical specifications](https://docs.flipper.net/one/general/tech-specs).
2. Flipper One Documentation — [Linux (CPU Software)](https://docs.flipper.net/one/cpu-software/about).
3. Flipper Devices — [Flipper One product and development overview](https://flipper.net/pages/flipper-one), [development announcement](https://blog.flipper.net/flipper-one-we-need-your-help/).

This entry is a hypothetical architectural opportunity, not certification, validated compatibility or a claim of physical safety.
