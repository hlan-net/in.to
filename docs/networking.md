# Network architecture

Status: draft 0.2.

## Native IN–TO communication

| Layer | Architectural choice |
| --- | --- |
| Semantic capability interface | Model Context Protocol (MCP) |
| Network transport | Standard network-capable MCP binding; binding and security requirements in the applicable profile |
| Network | IPv6 baseline; IPv4 support and dual-stack operation permitted |
| Discovery | DNS-based service discovery; local discovery without public DNS |
| Link and physical | Not prescribed by this architecture |

The architecture does not depend on IPv4, NAT, a DHCPv4 server or public DNS. This is a dependency constraint, not an IPv4 prohibition. Implementations may use IPv4 alongside IPv6 or when appropriate to a deployment; the common native interoperability baseline must also work without IPv4. Separate management connections, external model services and legacy adapters may have different network requirements without changing this contract.

MCP Streamable HTTP is a candidate standard network binding. Specific MCP versions, supported features, endpoint metadata and authenticated transport requirements belong to the versioned interoperability profile.

## Addressing and discovery

Address assignment, routing and topology are deployment choices. Use appropriate IPv6 addressing and preserve link scope where link-local addresses are used. Do not equate an IP address or DNS name with authenticated device identity.

The logical namespace uses DNS-style ordering: IN is the root and TO.IN denotes the capability-provider domain. The public domains `in.to` and `to.in` are not assumed to belong to this project and are not necessary for operation.

DNS-SD and mDNS are suitable foundations for local discovery. An implementation may use managed DNS-SD, a discovery proxy or enrolled endpoint configuration for routed environments. mDNS discovery is local to a link; it is not assumed to cross routers.

Service types, metadata, compatible versions and lifecycle behavior belong to the interoperability profile. Advertised information is an untrusted hint until the provider is verified; discovery alone never authorizes invocation.

## Field networks and additional data planes

The architecture does not mandate a specific field bus, wired bus topology, radio, connector, power delivery mechanism or hardware controller. It requires the common native capability interface to remain usable over IPv6 without relying on IPv4, while allowing IPv4 where supported.

Conventional Ethernet, single-pair Ethernet (including 10BASE-T1S), and other suitable IPv6-capable links are possible implementation choices, not conformance requirements. Each deployment must validate throughput, latency, jitter, reliability, cabling and applicable safety properties for its workloads.

High-bandwidth observations, media and timing-sensitive feedback loops may use appropriate separate data or control planes. The semantic capability interface can refer to these planes without making MCP the raw data or real-time control transport.

## References

- [MCP specification](https://modelcontextprotocol.io/specification/)
- [RFC 6762: Multicast DNS](https://www.rfc-editor.org/rfc/rfc6762)
- [RFC 6763: DNS-Based Service Discovery](https://www.rfc-editor.org/rfc/rfc6763)
