# Communication and attachment architecture

Status: draft 0.4.

## Shared semantic boundary

| Layer | Architectural choice |
| --- | --- |
| Capability and observation interface | Model Context Protocol (MCP), with capability definitions owned by the TO |
| Transport | A generic, supported MCP binding or transparent framing and adaptation profile |
| Network, where used | IPv6 baseline; IPv4 and dual-stack operation permitted |
| Locating providers | Discovery supported by the transport or explicit attachment hints in memory |
| Link and physical | Not prescribed by this architecture |

A TO provider must describe its own capabilities. The IN's generic transport logic carries MCP messages without interpreting or defining device-specific operations. A connected provider must not require new device-specific executable code in the IN where its transport profile is already supported. Not every IN needs to implement every profile.

## Transport families

- **Networked attachment:** an MCP network binding over IP. Streamable HTTP is one candidate. IPv6 provides the common network baseline without relying on IPv4. IPv4 and dual-stack use are allowed, and external services may use other network configurations.
- **Direct attachment:** a generic MCP framing or adaptation profile over a non-IP connection, potentially a serial stream or addressed bus. Standard MCP stdio may serve as a host-side interface to a transparent adapter when appropriate; stdio is not itself a physical bus binding.
- **Local attachment:** MCP communication to an independent local service or process through an applicable standard binding.

Examples such as USB serial, UART, RS-485, I²C, SPI, Ethernet and single-pair Ethernet are possible implementation choices, not mandated or already standardized in.to profiles. An addressed bus such as I²C is not automatically a stream, nor does it provide universal device capability discovery. The specific generic message framing, addressing, transaction handling, limits, fault behavior and trust requirements must be defined in a profile before interoperability is claimed.

A raw sensor or other legacy component may be incorporated within a separate TO implementation that supplies MCP and owns its device-specific driver. That driver does not belong in the IN.

## Locating a TO

The way to reach a provider and the provider's own description are distinct. A transport may offer automatic endpoint discovery. Otherwise the IN needs an explicit locator hint, which can be a prepared memory provided in advance or a memory learned during prior use.

A locator identifies a supported transport profile and the attachment parameters needed by that profile. For a future addressed-bus profile this could be a bus reference and address; for a network profile it could be an endpoint. It must not define the provider's capabilities, control register map or device-specific executable behavior. After contact, the provider itself supplies capability descriptions through MCP; discovery and stored hints alone do not authorize any operation.

See [memory](memory.md) for the persistence and validity of hints.

## Network discovery and addressing

DNS-SD and mDNS are suitable foundations for local discovery in networked profiles. A routed deployment may use managed DNS-SD, a discovery proxy or enrolled endpoint configuration. mDNS discovery is local to a link and is not assumed to cross routers.

The architecture has no mandatory public DNS, IPv4, NAT or cloud dependency. IPv6 is required for the common IPv4-independent network baseline, not for direct or local non-IP attachment. Address assignment, routing and topology are deployment choices. Preserve relevant interface scope and do not equate any locator with authenticated identity. A locator or bus address can distinguish a role or attachment within a verified trust unit without being an individually unique TO identifier. The security profile defines how the attachment is bound to the verified unit; the transport does not silently establish membership or authority.

The logical namespace uses DNS-style ordering: IN is the root and TO.IN denotes the capability-provider domain. The public domains `in.to` and `to.in` are not assumed to belong to this project and are not necessary for operation. Non-networked profiles need not use DNS names.

## Other data and control planes

High-bandwidth observations, media and timing-sensitive feedback loops may use appropriate separate data or control planes. The associated MCP capability may refer to them without making MCP a raw data or real-time control transport. Physical deployments validate timing, throughput, reliability and applicable safety properties for their workloads.

For optional [delegated reflexes](reflexes.md), a participating TO may communicate directly with another TO under explicit delegated authority. The architecture leaves the peer transport profile open. Local or direct execution must not imply that MCP or ordinary IP is an independently validated real-time or safety control mechanism.

## References

- [MCP specification](https://modelcontextprotocol.io/specification/)
- [RFC 6762: Multicast DNS](https://www.rfc-editor.org/rfc/rfc6762)
- [RFC 6763: DNS-Based Service Discovery](https://www.rfc-editor.org/rfc/rfc6763)
