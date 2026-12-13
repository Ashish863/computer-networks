# 3. IPv4, CIDR, Subnetting and Routing

## IPv4 and prefixes
IPv4 is 32 bits, commonly written as four decimal octets. `192.168.10.25/24` means the first 24 bits are the network prefix; `/24` mask is `255.255.255.0`.

Private ranges (RFC 1918):
- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

Other useful ranges: `127.0.0.0/8` loopback; `169.254.0.0/16` link-local (often seen after DHCP failure). `0.0.0.0` is context-dependent unspecified/wildcard, not a normal remote destination.

## Subnet arithmetic
For prefix `/p`, host bits = `32-p`, total addresses = `2^(32-p)`. Traditional IPv4 usable host count is total minus network and broadcast addresses, with exceptions such as `/31` point-to-point and `/32` host routes.

| Prefix | Total | Traditional usable |
|---|---:|---:|
| /24 | 256 | 254 |
| /25 | 128 | 126 |
| /26 | 64 | 62 |
| /27 | 32 | 30 |
| /28 | 16 | 14 |
| /30 | 4 | 2 |

Example `192.168.1.64/26`: network `.64`, hosts `.65`–`.126`, broadcast `.127`. A `/26` has 64 total addresses, not 64 traditional usable hosts.

## Routing
A route includes destination prefix, next hop, output interface and metric/preference. Routers use longest-prefix match: the most-specific matching prefix wins. Default route is `0.0.0.0/0` (IPv4) or `::/0` (IPv6), used only when no more-specific route matches.

For a remote destination, a host sends the first Ethernet frame to its default gateway's MAC. The router forwards based on destination IP, decrements TTL and creates a new link-layer frame for the next link.

Commands:
- Windows: `route print`, `tracert 1.1.1.1`
- Linux: `ip route`, `ip route get 1.1.1.1`, `traceroute 1.1.1.1`

Traceroute probes can be filtered; `*` does not automatically mean path failure.

## Review
1. How many traditional usable addresses in /26?
2. Define longest-prefix match.
3. What is the first-hop Ethernet destination for an off-subnet packet?

## Worked exercise: find the block before counting hosts

For `192.168.10.77/26`, the mask is `255.255.255.192`. The final octet advances in blocks of `256 - 192 = 64`: 0, 64, 128 and 192.

- 77 falls in the 64–127 block.
- Network: `192.168.10.64`. Broadcast: `192.168.10.127`.
- Conventional usable range: `192.168.10.65–126`, **62 hosts**, 64 addresses total.
- `192.168.10.126` is on-link for this host; `192.168.10.130` is not on the same /26.

Planning trick: for 25 ordinary IPv4 hosts, five host bits provide 32 total and 30 usable. Choose /27 (before separately accounting for any reserved IPs required by your environment). A /28 provides only 14 traditional usable addresses.

## Route lookup: prefix before metric

| Candidate | Example next hop | Metric |
|---|---|---:|
| `0.0.0.0/0` | Default gateway | 10 |
| `10.0.0.0/8` | Router A | 20 |
| `10.4.0.0/16` | Router B | 100 |

For `10.4.5.6`, Router B wins in this table because /16 is the longest match. Its larger metric does not make the /8 preferable. Real Linux configurations can select a routing table first via policy rules; the example assumes a single selected table. Compare what you expect with `ip route get 10.4.5.6`, which asks the kernel for a decision and does not transmit a packet. In traceroute, asterisk hops can still forward normal traffic even if they do not reply to probes. Check the final destination separately.

**Recall:** A routing decision identifies the *next hop*, not necessarily a machine whose address replaces the destination IP. NAT is a separate function.
