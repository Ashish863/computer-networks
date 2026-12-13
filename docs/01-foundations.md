# 1. Network Foundations, Models and Encapsulation

## What is a network?
A network is a collection of endpoints and forwarding devices connected by links and governed by protocols. Endpoints include laptops, phones, servers, VMs and containers. Forwarders include switches, routers, firewalls and load balancers. A protocol defines message formats, state transitions, timing and error handling.

LAN is a local network; WAN spans larger geography; WLAN is wireless LAN; the Internet is an interconnection of independently operated IP networks. A LAN can work without Internet access.

## OSI and TCP/IP models
| OSI | Role | Examples |
|---|---|---|
| 7 Application | Application semantics | HTTP, DNS, SMTP |
| 6 Presentation | Representation/encryption concepts | Encoding, TLS concepts |
| 5 Session | Dialog/session concepts | Session coordination |
| 4 Transport | Process-to-process delivery | TCP, UDP |
| 3 Network | Logical addressing/routing | IPv4, IPv6, ICMP |
| 2 Data link | Local-link framing | Ethernet, Wi-Fi |
| 1 Physical | Signals/media | Copper, fiber, radio |

The practical TCP/IP model is commonly Application, Transport, Internet, Link (sometimes Link is split into data-link and physical). Models are diagnostic abstractions, not seven separate boxes in every implementation.

## Encapsulation
Application data is wrapped by lower-layer protocol metadata:

```text
Application data
  -> TCP segment (TCP header)
  -> IP packet (IP header)
  -> Ethernet frame (Ethernet header + FCS trailer)
  -> signals/bits on the medium
```

The receiver decapsulates in reverse. Common names: Ethernet frame, IP packet, TCP segment, UDP datagram. A PDU is a protocol data unit.

## Identifiers
- MAC address: local-link interface delivery.
- IP address: logical network endpoint and routing.
- Port: transport endpoint on a host.
- Application identity: route, user, tenant or resource.

A router normally replaces the incoming link-layer header for the outgoing link. IP source/destination usually remain stable across routing, except when NAT or other transformations apply. TTL/hop-limit changes at each routed hop.

## Practical commands
Windows: `ipconfig /all`, `route print`, `arp -a`.
Linux: `ip address`, `ip route`, `ip neigh`.

## Misconceptions
- Ping success does not prove TCP 443 works.
- An IP address alone does not identify a process.
- MAC addresses are not end-to-end Internet routing identifiers.

## Review
1. Which layer forwards using IP prefixes?
2. Why does a router create a new Layer 2 frame?
3. What identifies a TCP endpoint?

## Worked trace: an HTTPS request through a home gateway

Assume an IPv4 laptop at `192.168.10.20/24`, gateway `192.168.10.1`, and `api.example.test` already resolved to `203.0.113.20` (documentation address). Assume HTTPS over TCP.

1. The application asks the OS for a TCP connection to `203.0.113.20:443`. The OS chooses a local source port, for example 53040.
2. The route lookup selects the gateway because the destination is outside the local prefix. ARP finds the gateway's MAC if the neighbor cache has no usable entry.
3. The first frame is addressed to the gateway's MAC. Inside it, the destination IPv4 address is still `203.0.113.20`. The TCP header carries port 443. These three destinations answer three different questions: next link hop, network destination, and service endpoint.
4. Routers replace the link-layer envelope hop by hop. At the home edge, NAT may also rewrite the source IP and port. On the return path, that NAT device uses its translation state to deliver the reply.
5. After TCP connects, TLS authenticates the server and protects the HTTP request. The server may be a reverse proxy: it can receive the request and start a different connection to the app.

**Predict:** If a port changes from 443 to 8443 while the resolved IP and route stay the same, which fields change? The destination TCP port changes; the next-hop MAC and destination IP need not. If the backend is on `localhost`, ordinary Ethernet/ARP is not involved in that loopback connection.

**Observation boundary:** WSL, Windows and Docker can each have a different view of interfaces and sockets. Record which environment ran each command. A Windows loopback result cannot be directly equated with a container's loopback result.
