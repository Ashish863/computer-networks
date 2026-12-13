# 7. NAT, IPv6, Firewalls and Security

## NAT/PAT
NAT rewrites address information across a boundary. PAT multiplexes internal flows through a shared public IPv4 address using transport ports and state. NAT is not inherently a firewall, though devices commonly combine translation and filtering.

Port publishing example: Docker `-p 8080:3000` maps host port 8080 to container port 3000. Reachability still depends on bind behavior, routing and firewall policy. CGNAT may prevent unsolicited inbound connections because the ISP controls the translation.

## IPv6
IPv6 is 128-bit, written in hexadecimal groups. `::1` is loopback; `fe80::/10` link-local; `fc00::/7` unique-local; `ff00::/8` multicast. IPv6 has no broadcast. NDP (ICMPv6) handles neighbor discovery; SLAAC can configure addresses from router advertisements; DHCPv6 may also be used. IPv6 does not remove the need for firewalls.

## Firewalls
A firewall filters traffic by properties such as source/destination, protocol, port, interface and connection state. It may be stateless or stateful.

Distinguish:
- Listening: process bound a socket.
- Reachable: routing/filtering allows packets to reach it.
- Authenticated: identity/credential proven.
- Authorized: identity permitted to perform action.

Allowing TCP 443 does not make the API route healthy or authorized.

## Least privilege
Typical single-VPS policy:
- Public: HTTPS 443; HTTP 80 for redirect/certificate workflows.
- SSH: restricted to trusted management sources where practical.
- Express: internal only.
- MongoDB: internal only.
Use cloud firewall, host firewall, container network design, application auth, database credentials, secret management, updates and backups. VLANs and Docker bridges are not complete security boundaries by themselves.

## Threats
Port scanning discovers exposed services; DoS/DDoS exhaust resources; MITM intercepts or modifies traffic; DNS spoofing can return false data; lateral movement uses one foothold to reach internal systems.

## Review
1. Does NAT automatically provide a complete security policy?
2. Listening vs publicly reachable?
3. Why firewall IPv6?

## Reachability requires more than a listening socket

Think of every inbound request crossing separate boundaries: upstream firewall, host firewall, host/namespace binding, Docker publishing, and application authorization. NAT changes addresses/ports; a firewall controls traffic. Forwarding a port does not make the service safe, and a firewall rule alone cannot make a stopped service listen.

| Observation | What it does and doesn't mean |
|---|---|
| App listens on `127.0.0.1:3000` | Available locally in that network namespace; not an external listener |
| App listens on `0.0.0.0:3000` inside a container | Accepts on the container's IPv4 interfaces, not necessarily published on the host |
| Host rule allows TCP 443 | Traffic may reach a listener if the route and earlier rules permit it; auth is a separate question |
| Global IPv6 address exists | Address can be globally routed in principle; live reachability still needs routing, permitted traffic and a listener |

### NAT and dual-stack revision

A home IPv4 NAT can map separate outbound socket flows to distinct public source ports; return traffic is mapped back using translation state. An unsolicited inbound connection needs an explicit mapping or another deliberate ingress path. If troubleshooting one failed family, compare DNS A and AAAA results and exercise the families separately against an approved endpoint. IPv6 uses `::1` for loopback and `fe80::/10` for link-local scope; NDP uses ICMPv6. Router advertisements can tell hosts about the default router and prefixes. Blanket blocking all ICMPv6 can interfere with neighbor discovery or PMTUD, not just ping.

Protect the database by keeping it off public ingress, requiring database authentication, and allowing access only from the intended service/admin paths. Don't publish it as a debugging shortcut.
