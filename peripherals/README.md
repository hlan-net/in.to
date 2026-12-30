# TO — Tools & Observations

Future reference peripheral services. No hardware drivers or runnable MCP servers are available yet.

A TO wraps a physical or simulated capability behind an MCP service. A peripheral may be hosted on its own MCU or SBC, or on an explicitly identified gateway for legacy hardware.

Candidate MVP services:

- A simulated temperature sensor exposing a timestamped observation.
- A simulated status indicator exposing a bounded state-change operation.

Both should implement the same discovery and trust profile, explicit capability schemas and local validation. The status indicator is intentionally low-risk; no motor-control demo is needed to validate the initial architecture.

High-rate telemetry and video can use a separate data plane rather than forcing large data streams through MCP.
