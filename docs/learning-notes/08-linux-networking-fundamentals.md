# Linux Networking Fundamentals

> Project TITAN — Cloud Infrastructure Engineering  
> Purpose: Theory refresh and reference notes  
> Practical status: Hands-on networking labs are intentionally reserved for the Linux virtual machines (VMs), not the current WSL environment.

## Objective

Refresh the networking concepts needed to administer Linux servers and troubleshoot cloud infrastructure. This note is a theory/reference record. It does not claim that the VM practical exercises have been completed.

## 1. What a network does

A network allows devices and applications to exchange data using agreed protocols. Communication involves:
- An application that creates or consumes data.
- Transport protocols such as TCP or UDP.
- Internet Protocol (IP) addressing and routing.
- A network interface that sends and receives frames.
- Link-layer delivery on the local network.

A cloud VM uses virtual networking components in much the same way a physical server uses network adapters and switches. Cloud platforms add logical constructs such as virtual networks, subnets, route tables, network security rules and virtual network interfaces.

## 2. Network interfaces and MAC addresses

A network interface is a connection point through which a system sends and receives network traffic. It may be physical (Ethernet or Wi-Fi) or virtual (VM, container, VPN or WSL interface).

Linux interface names commonly include:
- `lo`: loopback interface, used for communication within the same host.
- `eth0`, `ens...` or `enp...`: common Ethernet-style interface names.
- `wlan0` or `wlp...`: common wireless interface names.

A MAC address is a link-layer address associated with a network interface. Ethernet uses MAC addresses for local-link frame delivery. A MAC address is not the same as an IP address: MAC addresses operate at the link layer, while IP addresses support communication across IP networks.

Useful inspection commands for the later VM lab:

```bash
ip link show
ip -br link
` ```

## 3. IPv4 addressing

An IPv4 address is 32 bits, conventionally written as four decimal octets separated by dots, for example:

```text
192.168.10.25
` ```

Each octet represents 8 bits and ranges from 0 to 255. An IP address is interpreted together with its subnet prefix to determine the network portion and host portion.

### Common private IPv4 ranges

The following ranges are reserved for private networks and are not globally routed on the public internet:

| Private range | CIDR | Typical use |
|---|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | Large enterprise/cloud networks |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | Enterprise and virtual networks |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | Home and smaller office networks |

A public IPv4 address is globally unique and can be routed on the public internet, subject to routing and security controls. A private address normally needs routing and often NAT or another gateway mechanism to reach public internet destinations.

### Special IPv4 addresses

- `127.0.0.0/8`: loopback range; `127.0.0.1` is the usual localhost address.
- `169.254.0.0/16`: IPv4 link-local range, often used for automatic local addressing when normal configuration is unavailable.
- `0.0.0.0`: context-dependent unspecified or wildcard address. A service binding to `0.0.0.0` on IPv4 usually listens on all local IPv4 interfaces.
- `255.255.255.255`: limited broadcast address.

## 4. Subnet masks and CIDR

A subnet mask identifies which bits of an IPv4 address are the network prefix. CIDR expresses the prefix length as a slash followed by the number of network bits.

Examples:

| CIDR | Subnet mask | Total IPv4 addresses |
|---|---|---:|
| /8 | 255.0.0.0 | 16,777,216 |
| /16 | 255.255.0.0 | 65,536 |
| /20 | 255.255.240.0 | 4,096 |
| /24 | 255.255.255.0 | 256 |
| /26 | 255.255.255.192 | 64 |
| /30 | 255.255.255.252 | 4 |
| /32 | 255.255.255.255 | 1 |

For a conventional IPv4 subnet with a network and broadcast address, usable host count is usually total addresses minus two. There are exceptions and special-purpose cases, including point-to-point links and cloud-provider subnet reservations.

Example: `192.168.10.25/24`
- Network address: `192.168.10.0`
- Broadcast address: `192.168.10.255`
- Conventional usable host range: `192.168.10.1` through `192.168.10.254`
- Total addresses: 256
- Conventional usable host addresses: 254

A subnet is a logical division of an IP network. Subnetting helps organise address space, control routing boundaries and apply security policies.

## 5. IPv6 basics

IPv6 uses 128-bit addresses, written in hexadecimal groups separated by colons. Example:

```text
2001:db8:1234:1::10
` ```

Important IPv6 address types:
- `::1`: loopback.
- `fe80::/10`: link-local.
- `2000::/3`: global unicast address space commonly used for public IPv6 addressing.
- `::`: unspecified address.

IPv6 does not use broadcast; it uses multicast and anycast mechanisms. IPv6 addresses can be shortened by omitting leading zeroes in groups and compressing one consecutive run of zero groups with `::` (only once in an address).

## 6. Default gateway and routing

A router forwards IP packets between networks. A host uses its routing table to decide where packets should go.

- Traffic for a directly connected subnet can be sent on that local link.
- Traffic for a remote network is forwarded according to a matching route.
- The default route is used when no more specific route matches.

A common IPv4 default route looks like:

```text
default via 192.168.10.1 dev eth0
` ```

This means packets for destinations without a more specific route are sent to next-hop gateway `192.168.10.1` through interface `eth0`.

Linux inspection commands:

```bash
ip route
ip route get 8.8.8.8
` ```

A route lookup can show the interface, source address and next hop Linux would use for a destination. A default gateway is not necessarily the same thing as a DNS server.

## 7. DNS name resolution

The Domain Name System (DNS) translates domain names into records such as IP addresses. For example, a client may query DNS to find the address associated with a service hostname.

Common record types:
- A: maps a name to an IPv4 address.
- AAAA: maps a name to an IPv6 address.
- CNAME: alias to another DNS name.
- MX: mail exchange server.
- NS: authoritative name server.
- TXT: text data often used for verification and email security.
- PTR: reverse lookup from an IP address to a name.

DNS commonly uses UDP port 53; TCP port 53 is also used, including for zone transfers and responses that require TCP. DNS over TLS and DNS over HTTPS use other transport arrangements.

Useful commands for later labs:

```bash
getent hosts example.com
resolvectl status
nslookup example.com
dig example.com
` ```

DNS resolution can fail even when IP connectivity works. Conversely, successful DNS resolution does not prove that the destination application is reachable.

## 8. TCP and UDP

TCP and UDP are transport-layer protocols that use port numbers to identify application endpoints.

### TCP

TCP is connection-oriented and provides a reliable, ordered byte stream. It uses acknowledgements and retransmission to recover from packet loss and manages flow and congestion control.

Common uses include HTTPS, SSH and many database connections.

### UDP

UDP is connectionless and sends datagrams without TCP's built-in reliability, ordering or retransmission guarantees. Applications can add their own reliability mechanisms if required.

Common uses include DNS queries, real-time media, voice/video, gaming and some service discovery.

Neither protocol is universally better. The application requirements determine which is appropriate.

## 9. Ports and sockets

A port is a 16-bit transport-layer number (0–65535) used to identify an application endpoint on a host. A socket endpoint is commonly described by protocol, IP address and port.

Port ranges:
- 0–1023: well-known/system ports.
- 1024–49151: registered ports.
- 49152–65535: dynamic/private ports (commonly used as ephemeral client ports).

Common service ports:

| Port | Protocol | Typical service |
|---:|---|---|
| 22 | TCP | SSH |
| 53 | UDP/TCP | DNS |
| 67/68 | UDP | DHCPv4 |
| 80 | TCP | HTTP |
| 123 | UDP | NTP |
| 443 | TCP | HTTPS |
| 3389 | TCP/UDP | RDP |
| 5432 | TCP | PostgreSQL |
| 3306 | TCP | MySQL |

A port being listed as a common default does not guarantee that a service is actually listening there. Services can be configured to use other ports.

## 10. HTTP and HTTPS

HTTP is an application-layer protocol used by clients and servers to exchange requests and responses. HTTPS is HTTP protected by TLS.

TLS provides encryption in transit, integrity protection and server authentication through certificates (and optionally client authentication). HTTPS commonly uses TCP port 443. HTTP commonly uses TCP port 80. HTTP/3 uses QUIC over UDP.

Useful client test:

```bash
curl -I https://example.com
` ```

This requests response headers. A successful HTTP response demonstrates that the request reached an HTTP-speaking endpoint and received a response; it does not by itself validate every network path or application function.

## 11. NAT

Network Address Translation (NAT) changes IP address information as packets pass through a network device.

Common forms:
- Source NAT (SNAT): changes the source address, often allowing private hosts to access external networks.
- Destination NAT (DNAT): changes the destination address, commonly used for port forwarding.
- Port Address Translation (PAT): allows multiple private connections to share an external address by translating port numbers.

NAT is not a substitute for a firewall. It changes addressing; security policy must still control which traffic is allowed.

## 12. Firewalls and cloud network security

A firewall applies rules to allow or deny network traffic based on criteria such as source, destination, protocol, port and connection state.

Linux may use tools/frameworks such as:
- `nftables`: modern Linux packet-filtering framework.
- `iptables`: older/common command interface that may use the nftables backend.
- `ufw`: uncomplicated firewall frontend on Ubuntu.

Cloud platforms provide additional network controls. In Azure, examples include Network Security Groups (NSGs), Azure Firewall, route tables and private endpoints. In AWS, examples include security groups and network ACLs.

Important distinctions:
- A network security group/security group typically controls traffic at a network interface or subnet/instance boundary according to platform rules.
- A subnet route table determines where traffic is forwarded.
- A firewall can provide centralised, more advanced inspection and policy enforcement.
- Network reachability requires the combined path, routes, policies and service configuration to permit traffic.

## 13. DHCP and IP configuration

Dynamic Host Configuration Protocol (DHCP) allows a client to obtain network configuration automatically, commonly including an IP address, subnet mask/prefix, default gateway and DNS server information.

Static configuration assigns network settings manually or through managed configuration. In cloud environments, addresses may be allocated or reserved by the platform while the guest operating system receives configuration through the virtual network interface.

## 14. Troubleshooting methodology

Use a layered approach rather than randomly changing settings:

1. **Interface:** Is the interface present and enabled?
2. **Address:** Does it have the expected IP address and prefix?
3. **Local subnet:** Can the host reach an appropriate local peer or gateway?
4. **Routing:** Is there a route to the destination?
5. **DNS:** Does the hostname resolve to the expected address?
6. **Transport:** Is the destination port reachable and is a service listening?
7. **Application/TLS:** Does the application respond correctly and is TLS valid?
8. **Policy:** Are host firewalls, cloud security rules or network ACLs blocking the flow?

Useful Linux commands for the VM practical:

```bash
ip -br addr
ip link show
ip route
ip route get <destination-ip>
ping -c 4 <destination-ip>
getent hosts <hostname>
dig <hostname>
ss -tulpen
curl -v https://<hostname>
traceroute <destination-ip>
tracepath <destination-ip>
` ```

Notes:
- Some commands (for example `dig`, `traceroute` or `tracepath`) may need to be installed in the VM.
- ICMP may be blocked, so a failed ping does not always mean a host or application is down.
- Traceroute results can be incomplete when intermediate devices filter or deprioritise probe traffic.
- `ss` inspects sockets; `-t` TCP, `-u` UDP, `-l` listening, `-p` process details and `-e` extended information. Process details may require elevated privileges.
- `curl -v` provides verbose connection and TLS diagnostics. Avoid sharing output containing credentials, tokens or other secrets.

## 15. Cloud infrastructure connection

These concepts map directly to cloud engineering:

| Networking concept | Cloud infrastructure example |
|---|---|
| Network | Azure Virtual Network (VNet) |
| Subnet | VNet subnet |
| Network interface | Azure VM NIC |
| Private IP | VM private address |
| Public IP | Public IP resource associated with an eligible endpoint |
| Route | User-defined route (UDR) / route table |
| Firewall/security rules | NSG, Azure Firewall |
| DNS | Azure DNS or private DNS zone |
| VPN | Site-to-site or point-to-site VPN |
| NAT | NAT Gateway |

A cloud VM can have a healthy operating system and still be unreachable because of a missing route, incorrect DNS, a blocked security rule, an unbound service or an upstream network issue. Troubleshooting must follow the end-to-end path.

## 16. Practical work reserved for the VM lab

The following hands-on work is intentionally not marked complete in this WSL theory note:

- Inspect VM network adapters and link state.
- Configure and verify static IP addressing where appropriate.
- Identify subnet, gateway and DNS settings.
- Test local subnet and inter-VM communication.
- Inspect and interpret routing tables.
- Test DNS resolution and diagnose failures.
- Start a service and inspect listening ports with `ss`.
- Test TCP connectivity and HTTP/HTTPS.
- Apply and validate firewall rules safely.
- Capture and interpret network traffic if packet-capture tools are available.
- Troubleshoot deliberately introduced connectivity failures.

The VM lab should use an isolated virtual network and snapshots/checkpoints where practical. Avoid exposing test services to the public internet. Record the exact VM addresses and topology in the lab notes once configured.

## Progress

- [x] Theory refresh documented: interfaces, MAC and IP addressing.
- [x] Theory refresh documented: IPv4, IPv6, CIDR and subnetting.
- [x] Theory refresh documented: gateways and routing.
- [x] Theory refresh documented: DNS, TCP, UDP and ports.
- [x] Theory refresh documented: HTTP/HTTPS, NAT and firewalls.
- [x] Theory refresh documented: DHCP and troubleshooting methodology.
- [ ] Complete practical networking labs in Linux VMs.
