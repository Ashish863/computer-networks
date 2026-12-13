# 5. UDP, QUIC and DNS

## UDP and QUIC
UDP is connectionless and datagram-oriented. It provides ports and checksum, but not TCP-style ordering, retransmission or built-in congestion control. Applications may implement these features above UDP.

TCP is an ordered byte stream; UDP preserves datagram boundaries. QUIC uses UDP as substrate but implements encrypted reliable streams, congestion control and connection management. HTTP/3 runs over QUIC.

## DNS hierarchy
DNS is a distributed naming system. A stub resolver asks a recursive resolver. The recursive resolver checks cache, then may query root, TLD and authoritative servers. The authoritative server publishes records for its zone; the recursive resolver returns and caches the answer according to TTL.

Common records:
- A: IPv4
- AAAA: IPv6
- CNAME: alias
- MX: mail exchanger
- NS: nameserver delegation
- TXT: text/verification/policy
- PTR: reverse lookup
- SOA: zone metadata
- SRV: service location

TTL controls how long a record may be cached; changes are not instantly visible in all caches. Registrar, registry, DNS host and application hosting are distinct roles.

DNSSEC authenticates DNS data using signatures; it does not encrypt queries or certify that a website is safe. DoH and DoT encrypt client-to-resolver transport, but the resolver still sees the query.

## Commands
Windows: `nslookup example.com`, `ipconfig /displaydns`, `ipconfig /flushdns`.
Linux: `dig example.com A`, `dig example.com AAAA`, `dig +trace example.com`, `getent ahosts example.com`.

## Docker DNS
Within a user-defined Docker bridge/Compose network, service names can resolve to container IPs. Use `mongodb://mongo:27017/app` from another service, not `localhost`: localhost inside a container is that container itself.

## Review
1. Recursive vs authoritative DNS?
2. Does DNSSEC encrypt queries?
3. Why might a DNS change be delayed?

## Interpret the result code, not just the ANSWER count

| Observed result | Meaning | Useful next test |
|---|---|---|
| `NOERROR` with requested data | The observed resolver returned the record | Inspect the answer, TTL and which resolver was queried |
| `NOERROR` with no requested RRset (NODATA) | Example: a name has an A record but no AAAA record | Query A and AAAA separately; examine authority/CNAME information |
| `NXDOMAIN` | The response says the queried name does not exist (follow alias chains where relevant) | Check spelling and DNS zone; inspect negative-cache age |
| `SERVFAIL` | The resolver could not complete the lookup successfully | Compare resolvers; check delegation, authoritative availability and DNSSEC validation |
| Timeout | No usable response reached this client before its deadline | Check resolver IP, route and permitted DNS transport |

An empty answer is not automatically NODATA: a referral, for example, can also have no answer records. Negative caching can preserve an earlier NXDOMAIN or missing record after a correction. A client cache flush does not flush an upstream recursive resolver. Positive TTL counts down at caches; it is not a universal deployment timer. Negative caching typically uses a TTL derived from the returned zone SOA, not the new record's TTL.

### Distinguish what each lookup sees

- `dig example.com A`: asks the configured DNS resolver, without first consulting application-specific or OS hosts-file rules.
- `getent ahosts example.com`: follows the host's name-service configuration. An app using OS resolution may see this view rather than the output of dig.
- `dig +trace example.com`: follows delegations from the DNS hierarchy as seen by the machine running the command. It does not inspect what the app's recursive resolver cached and may fail if direct DNS queries are filtered.
- An app inside Compose might resolve `mongo`, while Windows cannot. Public DNS, host resolution, and Compose service discovery are distinct namespaces.

**Recall:** DNS often uses UDP, but implementations can retry over TCP after a truncated UDP response. An answer tells you an address, not whether that address accepts HTTPS.
