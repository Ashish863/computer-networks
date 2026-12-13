# 8. Packet Capture and Troubleshooting

## Troubleshooting discipline
Treat troubleshooting as hypothesis testing. Define source, destination, protocol, port, time and exact symptom. Test one boundary at a time:

1. DNS
2. Routing/reachability
3. TCP
4. TLS
5. HTTP/proxy
6. Application
7. Dependencies/database

DNS success does not prove server reachability. Ping success does not prove a TCP service works.

## Refused vs timeout
Connection refused often means RST or no listener/active rejection and usually fails quickly. Timeout means no successful connection before deadline; possible causes include DROP filtering, route failure, host outage or severe loss. Neither uniquely identifies root cause.

## Windows toolkit
```powershell
ipconfig /all
ipconfig /displaydns
ipconfig /flushdns
nslookup example.com
route print
arp -a
tracert example.com
Test-NetConnection example.com -Port 443
netstat -ano
curl.exe -v https://example.com
```

## Linux toolkit
```bash
ip -br address
ip route
ip route get 1.1.1.1
ip neigh
ss -lntup
ss -tn
dig example.com
getent ahosts example.com
curl -v https://example.com
traceroute example.com
sudo tcpdump -ni any 'host 203.0.113.10 and tcp port 443'
```

## Packet interpretation
- SYN: connection attempt.
- SYN-ACK: server responded to SYN.
- ACK: handshake completion.
- RST: reset/rejection.
- Repeated SYN without response: filtering, route failure or unavailable endpoint.
- Retransmission: sender did not receive expected acknowledgement in time; investigate both directions.

Wireshark filters:
`dns`, `tcp`, `tcp.flags.syn == 1`, `tcp.flags.reset == 1`, `tcp.analysis.retransmission`, `tls`.

TLS 1.3 encrypts much of the handshake after ServerHello, so packet visibility differs from older TLS versions.

## Incident checklist
Confirm scope/time; inspect DNS A/AAAA; provider and VPS health; cloud and host firewall; listening sockets; Nginx logs; container status/restarts; backend logs/request ID; database reachability/auth/pool; CPU/memory/disk/file descriptors; TLS chain/expiry/hostname; recent changes.

Never disable firewalls as the first step, expose databases for testing, capture unauthorized traffic, or paste secrets/tokens into logs.

## A decision tree you can actually use

| First clear symptom | Evidence to collect | What to test next |
|---|---|---|
| Could not resolve host | Resolver result and query type | Correct resolver, A/AAAA, application vs shell resolution |
| Immediate refusal | RST in capture or socket error and elapsed time | Destination IP/port, listening socket, namespace, active reject |
| Repeated SYN with no observed reply | A bounded trace plus capture location | Route, filtering and destination state; if possible inspect both endpoints |
| TCP connects; certificate error | Hostname, SAN, expiry and trust chain | Correct SNI/target and trust store; don't disable validation as a fix |
| Browser fails but curl succeeds | Browser request and preflight headers | CORS, cookie restrictions, unintended redirect, browser-only policies |
| HTTP 502/504 | Proxy error log and upstream address | Name resolution and listener from the proxy's network |
| HTTP 401 | Which component emitted it; redacted request metadata | Auth configuration and credential validity |

### Separate DNS from TLS without changing a hosts file

For your own HTTPS service, use curl's `--resolve` to send the test to a specific IP while keeping the URL hostname for HTTP and certificate validation. Example form: `curl -v --resolve app.example.test:443:203.0.113.20 https://app.example.test/`. Replace both documentation placeholders with your own lab host and its known address. Compare to ordinary curl. A success only with the override suggests a name-to-address difference; it does not by itself identify which cache or DNS record is wrong.

### Capture perspective

Start by stating “captured on Windows loopback,” “WSL lo,” or “inside the Docker network.” The same connection may look different before and after NAT, and packets may be missed or coalesced. Wireshark display filters such as `tcp.stream eq 0` narrow what you see after capture; a tcpdump/BPF filter controls what you collect. Choose the actual stream number. Highlight a repeated sequence range rather than treating a Wireshark analysis label as an independent ground truth. Use the [guided lab](../labs/course-evidence.md) for a bounded local capture.
