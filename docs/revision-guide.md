# Computer Networks revision guide

Use this page to remember the mechanism, then open the linked chapter for the dry run. For each prompt, predict the outcome before reading the answer.

| If you blank on… | First question | Read |
|---|---|---|
| MAC, IP and port | Is this identity for the next local hop, the remote host or the service? | [Packet journey](01-foundations.md#worked-trace-an-https-request-through-a-home-gateway) |
| A subnet or route | What is the prefix, where is the block boundary, and what is the longest match? | [Routing worksheets](03-ip-routing.md#worked-exercise-find-the-block-before-counting-hosts) |
| A TCP capture | What is each direction's next expected byte? | [TCP and ACK exercises](04-tcp.md#read-the-handshake-instead-of-memorizing-the-flags) |
| A name that won't resolve | What record type and result code did which resolver return? | [DNS result codes](05-udp-dns.md#interpret-the-result-code-not-just-the-answer-count) |
| A browser error | Did DNS, TCP, TLS and HTTP each work? | [Diagnostic decision tree](08-diagnostics.md#a-decision-tree-you-can-actually-use) |
| Small vs large transfer failures | Does the evidence point to network MTU, a proxy limit, or an application timeout? | [Performance and PMTUD](09-lan-performance.md#mtu-arithmetic-and-a-large-transfer-diagnosis) |
| A private database dependency | Which machine/namespace made the request? What did it use as destination? | [Deployment case](11-docker-vps.md#case-study-windows--nginx--express--mongodb) |

## Ten checks without looking at the notes

1. Your laptop sends to a remote subnet. Which device's MAC goes in the first frame, and which IP goes in the packet?
2. A host has `192.168.10.77/26`. Give its network, broadcast and conventional usable range.
3. A destination matches `10.0.0.0/8` and `10.4.0.0/16`. Which is used in a single ordinary route table?
4. A TCP segment starts at 5001 and contains 500 bytes. What is the next expected sequence number if it all arrives? Which window reflects receiver pressure?
5. A DNS lookup for AAAA returns NOERROR with no requested RRset, while A returns an address. What does this show? Why might creating a missing record not immediately help all users?
6. Ping fails but the local gateway becomes `REACHABLE` in `ip neigh`. Which protocol succeeded and what didn't you prove?
7. A browser reports CORS, while curl reads the response. What evidence should you collect and what shouldn't you change first?
8. A 1,500-byte IPv4 path has ordinary 20-byte IP and TCP headers. What's the baseline MSS? How large is an ICMP echo payload at that size?
9. Windows can reach HTTPS on 8443, but not MongoDB on 27017. How can that be correct if the API depends on MongoDB?
10. A user gets a 502. What single evidence source do you check before changing the app or firewall?

<details>
<summary>Answer key</summary>

1. The next-hop router's MAC; the remote destination's IP.
2. Network .64, broadcast .127, usable .65–.126 (62 usable, 64 total).
3. `10.4.0.0/16`, the most specific match.
4. 5501; `rwnd` reflects the receiver's advertised space, unlike `cwnd`.
5. The name can exist without a particular record type. An earlier negative answer may remain cached.
6. IPv4 ARP/neighbor resolution succeeded; an ICMP echo reply did not arrive. Neither result proves a TCP listener is reachable.
7. Inspect the browser's request, origin, preflight if present, response headers and cookies. A firewall change is not the first move.
8. MSS 1460; ICMP echo payload 1472 with a 20-byte IPv4 header and 8-byte ICMP header.
9. Only Nginx's host port is published. The API uses Compose networking to reach `mongo:27017`.
10. The proxy error log corresponding to that request and timestamp. Its upstream address and error narrow the next test.

</details>

## References for deeper revision

- [RFC 9293: TCP](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 2308: DNS negative caching](https://www.rfc-editor.org/rfc/rfc2308)
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 8201: IPv6 path MTU discovery](https://www.rfc-editor.org/rfc/rfc8201)
- [Docker Compose networking documentation](https://docs.docker.com/compose/how-tos/networking/)
