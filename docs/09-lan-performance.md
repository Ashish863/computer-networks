# 9. DHCP, VLANs, MTU, PMTUD and Performance

## DHCP
DHCPv4 commonly uses DORA:
1. Discover (client broadcast)
2. Offer (server offer)
3. Request (client requests)
4. Acknowledge (server confirms)

DHCPv4 uses UDP 67 server and 68 client. A relay forwards requests across subnets. `169.254.0.0/16` may indicate self-assigned link-local IPv4 after DHCP failure. Lease renewal happens before expiry using client timers.

## VLANs
VLANs separate Layer 2 broadcast domains. Access ports normally carry one VLAN; trunks carry multiple VLANs with 802.1Q tags; inter-VLAN traffic requires routing and should be filtered according to policy.

## MTU/MSS
MTU is maximum Layer 3 packet size supported by a link. Standard Ethernet commonly uses IP MTU 1500.
- IPv4/TCP basic MSS: 1500 - 20-byte IPv4 header - 20-byte TCP header = 1460.
- IPv6/TCP basic MSS: 1500 - 40-byte IPv6 base header - 20-byte TCP header = 1440.
Options and extension headers affect actual packet size.

IPv4 routers may fragment packets when permitted. If DF is set and a packet is too large, ICMP fragmentation-needed should be returned. IPv6 routers do not fragment in transit; they send ICMPv6 Packet Too Big. PMTUD discovers usable path size. If needed ICMP is blocked, large transfers can stall while small ones work (PMTU black hole). MSS clamping may be a workaround, not a replacement for correct PMTU behavior.

Windows example:
```powershell
netsh interface ipv4 show subinterfaces
ping 1.1.1.1 -f -l 1472
```
1472 + 8-byte ICMP + 20-byte IPv4 header = 1500. ICMP may be filtered, so failure is not conclusive.

## Performance metrics
- Latency: time for data to travel; RTT is round-trip time.
- Bandwidth: theoretical/configured link capacity.
- Throughput: achieved transfer rate.
- Goodput: useful application payload per time, excluding protocol overhead/retransmitted data.
- Jitter: variation in delay.
- Packet loss: packets fail to arrive.

1 Gbps link capacity with 200 Mbps actual rate means throughput is 200 Mbps. Divide bits/s by 8 for bytes/s before overhead. TCP loss can trigger retransmission and congestion-window reduction, reducing throughput. Loss is not always congestion.

curl timing example:
```powershell
curl.exe -o NUL -s -w "DNS: %{time_namelookup}s`nConnect: %{time_connect}s`nTLS: %{time_appconnect}s`nFirst byte: %{time_starttransfer}s`nTotal: %{time_total}s`n" https://example.com
```
Milestones are cumulative; `time_starttransfer - time_appconnect` is only an approximation of post-TLS time to first byte, not pure application execution time.

## DHCP: debug the missing piece, not just the address

A lease can deliver the address, subnet mask, default gateway and DNS resolvers. An initial DHCPv4 client can send **Discover** with no usable IP address. The **Offer** proposes a lease, **Request** selects/requests it, and **ACK** confirms it. A relay carries the exchange to a server across a routed boundary. Capture on the interface that actually owns the connection; WSL may show virtual networking rather than Wi-Fi DHCP traffic.

| Client observation | Likely scope of the next check |
|---|---|
| Link-local IPv4 such as `169.254.x.x` on an otherwise DHCP-managed adapter | Is link up? Is an Offer returning? Check subnet, relay and available leases |
| Valid IPv4 but no default route | Check DHCP router option and route table |
| Can reach your test service by IP but not by name | Check configured resolver and DNS path |
| Devices in same VLAN work, cross-VLAN traffic fails | Check Layer 3 gateway and policy; no need to merge VLANs |

Use `ipconfig /all` on Windows to inspect the active adapter's lease and DNS. Do not release your lease just to revise the sequence.

## MTU arithmetic and a large-transfer diagnosis

For a 1,500-byte IPv4 path without options, a 1,472-byte ping payload uses 1,500 bytes after 8 bytes ICMP and 20 bytes IPv4. On Linux, `ping -4 -M do -s 1472 ${LAB_HOST}` requests a DF probe; set LAB_HOST to your authorized test peer. On Windows use `ping -4 -f -l 1472` plus that peer. A tunnel can lower the path MTU, so repeat with a smaller payload and compare. Local “message too long,” a returned ICMP error, and silence are different observations. A peer can ignore ping entirely.

If small requests work but uploads stall, compare proxy limits (a 413 is a useful clue), timeouts, buffering, loss, receiver backpressure, and PMTU. Don't jump straight to changing the interface MTU. Correlate size thresholds with captures or error logs, and remember IPv6 routers signal Packet Too Big rather than fragmenting forwarded packets.

### Performance worked example

A 100 Mbit/s path with 80 ms RTT has a bandwidth-delay product of about **1 MB** (100,000,000 × 0.08 ÷ 8). Roughly that much data has to be in flight to fill it, ignoring overhead. A 64 KiB effective window at that RTT limits an idealized single stream to about **6.55 Mbit/s**, even before loss. This explains why a fast link can deliver slow transfers; it doesn't establish that the window is your real bottleneck. Compare warm and fresh connections and inspect TCP state before attributing all delay to the server.
