# 10. VPNs, Proxies and Tunnels

A VPN creates a logical network path over another network, commonly with encryption and authentication. Remote-access VPNs connect users to private resources; site-to-site VPNs connect networks. Tunnels encapsulate inner packets in outer packets. Added headers reduce effective payload MTU and can trigger PMTU issues.

Forward proxy: acts for clients sending requests to external destinations. Reverse proxy: acts for servers, accepting external requests and forwarding to internal services. Nginx in front of Express is a reverse proxy.

SSH local forwarding:
```bash
ssh -L 27018:127.0.0.1:27017 user@your-server
```
A local listener on port 27018 sends traffic through SSH; the SSH server side connects to its own `127.0.0.1:27017`. This can provide controlled database administration without publishing MongoDB publicly. Use keys, restrict SSH and close the tunnel when finished.

If VPN traffic works for small payloads but large transfers stall, investigate tunnel overhead, MTU/PMTUD, routes, DNS and access policy.

## Pick the mechanism based on who needs access

| Need | Mechanism | What changes |
|---|---|---|
| Laptop needs routes to several company subnets | Remote-access VPN | OS routes selected traffic through a virtual interface; DNS policy can change too |
| Two offices need private connectivity | Site-to-site VPN | Routers carry traffic between allowed prefixes |
| Browser needs one public URL for a private Express API | Reverse proxy | Clients connect to the proxy; it opens connections to selected backends |
| Admin needs just one private TCP service on an owned server | SSH local forwarding | A local listening port connects through SSH to one destination from the server's perspective |

In split tunneling, selected routes use the VPN while other traffic uses normal routing; a full tunnel commonly carries the default route too. Verify actual routing and name resolution instead of assuming every packet is tunneled. An SSH tunnel is not full network access, and its encryption runs only between the endpoints of the SSH connection. Bind administrative listeners to loopback and avoid publishing private service ports.

**Debugging exercise:** A private service works by IP over the VPN but fails by name. First inspect the DNS resolver/search-domain policy used while connected; replacing routes is unlikely to fix the name-resolution symptom. If DNS works and only large responses fail, compare packet size/PMTU before assuming the remote application is down.
