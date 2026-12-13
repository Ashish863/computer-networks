# Computer Networks course index

This repository groups the course into 12 revision chapters. The early TCP and DNS material uses separate blocks in the course conversation; those are grouped below rather than forcing ambiguous one-to-one numbering. Later lesson numbers refer to the original course, not the chapter filenames.

| Course checkpoint | What to revise | Chapter |
|---|---|---|
| Foundations practical block | MAC vs IP vs port, encapsulation, Ethernet/ARP, routes and first captures | [01 Foundations](01-foundations.md), [02 Ethernet](02-ethernet.md), [03 IP routing](03-ip-routing.md), [08 Diagnostics](08-diagnostics.md) |
| TCP deep-dive block (before DNS) | Handshake, SEQ/ACK, loss lab, receive window and congestion | [04 TCP](04-tcp.md) |
| DNS block | Recursive vs authoritative, records, TTL, negative caching and Docker names | [05 UDP and DNS](05-udp-dns.md) |
| Web block through L10 | HTTP/HTTPS, TLS, headers, cookies and CORS | [06 Web](06-web.md) |
| L11 | Reverse proxies and load balancers | [06 Web](06-web.md) |
| L12 | Listening sockets, bind addresses and TCP connections | [04 TCP](04-tcp.md), [07 Security](07-security.md) |
| L13–15 | How packets travel, IPv4 subnetting, and route selection | [02 Ethernet](02-ethernet.md), [03 IP routing](03-ip-routing.md) |
| L16–17 | NAT, forwarding, and IPv6 | [07 Security](07-security.md) |
| L18–19 | TCP vs UDP, then TCP sliding windows and loss recovery revisited | [05 UDP and DNS](05-udp-dns.md), [04 TCP](04-tcp.md) |
| L20 | Firewalls and packet filtering | [07 Security](07-security.md) |
| L21–22 | Packet capture and isolating DNS/TCP/TLS/HTTP failures | [08 Diagnostics](08-diagnostics.md) |
| L23 | DHCP and the configuration a host needs to join a network | [09 LAN and performance](09-lan-performance.md) |
| L24 | Ethernet switching and VLAN segmentation | [02 Ethernet](02-ethernet.md), [09 LAN and performance](09-lan-performance.md) |
| L25 | MTU, fragmentation and PMTUD | [09 LAN and performance](09-lan-performance.md) |
| L26 | Firewall and network-security fundamentals | [07 Security](07-security.md) |
| L27 | VPNs, proxies and tunnels | [10 Tunnels](10-tunnels.md) |
| L28 | Latency, capacity, jitter, loss and throughput | [09 LAN and performance](09-lan-performance.md) |
| L29 | Docker, VPS and backend networking | [11 Docker/VPS](11-docker-vps.md) |
| L30 | End-to-end troubleshooting and assessment | [12 Capstone](12-capstone.md) |
| Follow-on project | Local Express/MongoDB stack behind Nginx HTTPS | [Deployment case study](11-docker-vps.md#case-study-windows--nginx--express--mongodb) |

For an active recall pass, start with [the revision checklist](revision-guide.md), then run a [guided practical](../labs/course-evidence.md).
