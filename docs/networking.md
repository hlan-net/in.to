# Peripheral network and service discovery

Status: draft 0.1.

## Layering

| Layer | Baseline / candidate |
| --- | --- |
| Semantic capability interface | MCP tools, resources and applicable protocol features |
| Network transport | Standard MCP Streamable HTTP binding; authenticated HTTPS for real devices |
| Network | IPv6; TCP for HTTP-based MCP |
| Discovery | DNS-SD; link-local mDNS for the first isolated segment |
| Link / physical | Conventional Ethernet for MVP; 10BASE-T1S for field-network evaluation |

The native IN–TO path does not require IPv4, NAT, a DHCPv4 server or public DNS. A separate management interface or configured model-provider connection may have different network requirements; this does not change the native peripheral contract.

## IPv6 profile

Use link-local connectivity for single-link commissioning and experiments. For multi-link deployments, use appropriately managed routable IPv6 addressing, such as a deployment-specific ULA prefix, and explicit routing and filtering.

Do not encode IPv6 addresses into device identity. Implementations must preserve interface scope when handling link-local endpoints and must correctly bracket IPv6 literals in URI authorities when a literal is needed. Prefer authenticated host names and service records to hard-coded addresses.

## Discovery

The logical architecture uses DNS-style ordering: the root is IN and the peripheral namespace is TO.IN. Public domains `in.to` and `to.in` are **not** assumed to be owned by this project. They are not required for operation.

For a first experimental link, use mDNS in the reserved `.local.` domain and DNS-SD records. A provisional experimental service type is `_into-mcp._tcp.local.`. It is a project-specific proposal, not an existing MCP standard or a claim of IANA registration. Final service-type naming and registration must be reviewed before a public interoperability specification.

Example:

```text
Service instance: Laboratory temperature._into-mcp._tcp.local.
SRV target:       temperature-01.local.
SRV port:         8443
TXT (proposed):   path=/mcp, profile=0.1
AAAA:             <link-local or scoped deployment address>
```

DNS-SD supplies candidate endpoints; pairing and authorization establish trust. The advertised device name, version and capabilities are untrusted hints until verified. A service disappearing from discovery is a signal to re-evaluate health, not a substitute for session supervision.

mDNS is link-local. Do not assume it crosses routed segments; larger deployments need explicit service discovery arrangements, such as managed DNS-SD, a discovery proxy, or enrolled endpoint configuration.

## Field-network candidate: 10BASE-T1S

10BASE-T1S provides 10 Mb/s single-pair Ethernet and supports multidrop operation. It is an attractive candidate for a modular shared wired network because it can carry IP rather than requiring a separate application gateway for each device.

Validate topology, node count, PHY/MAC/PLCA configuration, bandwidth, worst-case latency and jitter, cabling, EMC, fault isolation and power distribution for the selected hardware. A shared segment is not a safety certification or a guarantee of application-level timing. Do not assume power is available over the same pair; powering requires its own compatible design.

Low-rate commands and observations are appropriate initial workloads. Cameras and other high-bandwidth or timing-sensitive devices may require separate faster network links or local processing.

## References

- [MCP specification](https://modelcontextprotocol.io/specification/)
- [RFC 6762: Multicast DNS](https://www.rfc-editor.org/rfc/rfc6762)
- [RFC 6763: DNS-Based Service Discovery](https://www.rfc-editor.org/rfc/rfc6763)
- [IEEE 802.3cg task force](https://www.ieee802.org/3/cg/)
