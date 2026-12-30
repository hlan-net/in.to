# IN — Intelligent Nucleus

Future reference runtime. No executable implementation is available yet.

The core will provide replaceable model adapters, context and world state, a capability catalog, MCP clients, discovery and enrollment, policy checks, orchestration, runtime supervision and auditing.

The first implementation should be small enough to exercise on a Linux SBC and AMD64 development host. It must support a deterministic mock reasoner for reproducible integration tests before relying on model output. Language, runtime libraries and persistence are to be selected after a thin vertical-slice design.

The planned primary container image is `ghcr.io/hlan-net/in.to`; see the release plan in [ROADMAP.md](../ROADMAP.md).
