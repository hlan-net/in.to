# Examples

Future reproducible integration examples.

## MVP scenario

1. Start the IN and two simulated TO nodes on an isolated IPv6-capable network.
2. Discover and enroll the TO endpoints.
3. Read the temperature observation.
4. Use a deterministic reasoner to decide whether to change a simulated indicator state under a preconfigured policy.
5. Validate and invoke the indicator operation through MCP.
6. Inspect the audit trail and resulting state.
7. Repeat with an untrusted node, invalid parameters, a stale observation, a lost session and an unavailable model.

The first scenario deliberately uses no moving hardware. It should validate the end-to-end architectural contract before adding hardware or performance complexity.
