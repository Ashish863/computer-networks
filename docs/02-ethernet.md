# 2. Ethernet, MAC, ARP and Switching

## Ethernet frame
Ethernet II has destination MAC (6 bytes), source MAC (6), EtherType (2), payload and FCS (4). A VLAN tag adds 4 bytes. Standard Ethernet commonly carries an IP MTU of 1500 bytes; link-layer headers are not included in that IP MTU convention.

MAC addresses are usually 48-bit values shown as six hexadecimal octets. Unicast identifies one interface; multicast identifies a group; Ethernet broadcast is `FF:FF:FF:FF:FF:FF`.

## Switch learning
A switch learns the source MAC and ingress port/VLAN into its forwarding database (FDB). It looks up the destination:
- Known unicast: forward to the associated port.
- Unknown unicast: flood within that VLAN, excluding ingress.
- Broadcast: replicate within the broadcast domain.
Entries age out if not refreshed. A switch learns from source MACs.

## ARP
ARP resolves an IPv4 next-hop address to a MAC on the local link. If destination is on-link, resolve the destination's MAC. If destination is remote, resolve the default gateway's MAC—not the remote server's MAC. The IP destination remains the remote server while the Ethernet destination is the gateway.

IPv6 uses Neighbor Discovery Protocol (NDP) over ICMPv6 rather than ARP.

Commands:
- Windows: `arp -a`, `Get-NetNeighbor`
- Linux: `ip neigh`
- Wireshark: `arp`

## VLANs
A VLAN separates Layer 2 broadcast domains. Access ports normally carry one VLAN; trunk ports carry multiple VLANs using 802.1Q tags. Inter-VLAN communication requires Layer 3 routing. VLANs are segmentation, not encryption or a complete security boundary.

## Review
1. For off-subnet traffic, which MAC is resolved?
2. What does a switch do with unknown unicast?
3. What does a VLAN isolate?

## WSL observation: ARP can succeed when ping fails

A course capture showed the WSL gateway neighbor entry become `REACHABLE` after a ping attempt, even though the ping received no echo reply. These are separate exchanges:

| Test | Message | What success demonstrates |
|---|---|---|
| Neighbor lookup | ARP Request/Reply | The IPv4 next hop answered at the local link layer |
| Ping | ICMP Echo Request/Reply | The selected destination returned an ICMP echo reply |
| Service test | TCP handshake and optionally HTTP | A particular service path works at the tested layer |

On your own WSL distro, inspect the route with `ip route`, then run `ip neigh`. If you know your gateway, run `ping -c 1 GATEWAY_IP` (replace the placeholder) and inspect the neighbor table again. An existing cache entry may mean no new ARP exchange; no need to flush the whole neighbor table. Common Linux states include `REACHABLE` (recently confirmed), `STALE` (cached but not recently confirmed), and `FAILED` (resolution or validation failed).

## Switching and VLAN dry run

A is on VLAN 10, B is on VLAN 20, and C is on VLAN 10 behind a second switch. A's broadcast stays on VLAN 10. On a trunk carrying VLAN 10, the frame normally crosses with an 802.1Q tag; on C's ordinary access port it leaves untagged. B does not receive it. For A to reach B's subnet, their gateway must route between VLANs and policy must permit it.

A switch forwards using the destination MAC **within the VLAN**, while learning the source MAC from incoming frames. A router chooses an outbound interface/next hop using the destination IP. If two hosts in one VLAN stop seeing each other immediately after a switch change, first check port VLAN membership, trunk allowance and neighbor resolution; do not start by blaming DNS.
