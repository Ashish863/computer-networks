# 6. HTTP, TLS, Cookies, CORS and Reverse Proxies

## HTTP
HTTP is an application request/response protocol. A request has method, target, headers and optional body; response has status, headers and optional body.

Methods: GET is safe; PUT and DELETE are intended to be idempotent; POST is not inherently idempotent; PATCH semantics depend on operation. Idempotency keys can protect payment/order creation from duplicate effects after retries, if enforced and persisted server-side.

Status families: 2xx success, 3xx redirection, 4xx request/client issue, 5xx server/gateway issue. Common:
- 401 authentication required/failed.
- 403 understood but refused.
- 404 resource/route not found.
- 429 rate limited.
- 500 application error.
- 502 gateway got invalid/unavailable upstream response.
- 503 unavailable/overloaded.
- 504 gateway timed out waiting for upstream.

HTTP/1.1 and HTTP/2 commonly use TCP; HTTP/3 uses QUIC over UDP. HTTP/2 multiplexes streams but TCP loss can block delivery across streams on the shared TCP connection. QUIC provides independent stream delivery behavior.

## TLS
TLS provides confidentiality, integrity and authentication. A simplified TLS 1.3 exchange: ClientHello (versions, key shares, SNI), ServerHello, encrypted handshake messages/certificate/proof, Finished, then protected application data. SNI lets a client indicate hostname so a multi-host server can choose the right certificate/configuration. Certificate validation checks trust chain, hostname and validity period.

Command: `openssl s_client -connect example.com:443 -servername example.com`.

## Headers and cookies
`Content-Type` describes body type; `Accept` describes acceptable response types; `Authorization` carries credentials; `Set-Cookie` sets browser cookie; `Origin` identifies initiating origin; `Cache-Control` controls caching.

Cookie flags:
- HttpOnly blocks ordinary JavaScript access.
- Secure limits sending to secure transport.
- SameSite controls cross-site sending.
- Domain/Path scope cookie.
- Max-Age/Expires define lifetime.

HttpOnly reduces token theft via JS but does not remove XSS impact. SameSite helps with CSRF but is not the only defense.

## CORS
CORS is a browser-enforced cross-origin access policy, not authentication or a firewall. Certain requests trigger an OPTIONS preflight. Credentialed CORS needs an explicit origin; wildcard `*` cannot be used with credentialed browser access. curl and server-to-server clients are not restricted by browser CORS enforcement.

## Reverse proxy
A reverse proxy receives requests for backend services; it can terminate TLS, route paths/hosts, load balance and centralize logs.

Nginx example:

```nginx
location /api/ {
    proxy_pass http://backend:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

A trailing slash in `proxy_pass` changes URI rewriting. Express `trust proxy` must match known proxy hops; blindly trusting forwarded headers permits spoofing.

## Review
1. Why is retrying a POST payment request risky?
2. Why is CORS not authentication?
3. What is SNI?
4. Difference between 502 and 504?

## Two connections at a TLS-terminating reverse proxy

```text
Browser -- TCP + TLS + HTTPS --> Nginx -- separate TCP + HTTP --> Express
```

The first leg's certificate says nothing about encryption on the second. In the local deployment lab, Nginx presented a mkcert certificate and proxied to Express by service name. The browser's SNI is used in the TLS exchange to select the certificate; HTTP Host (or HTTP/2 authority) travels later and can select an application route. Inspect the certificate SAN for the hostname or IP you actually typed: a certificate for localhost is not enough for an arbitrary IP. A trusted development CA belongs only on machines you deliberately configure for this lab; never commit its private key.

### Diagnose web-layer errors using a known endpoint

- **Browser reports CORS; curl can read the API:** Look in DevTools for the actual request, the OPTIONS preflight (when applicable), redirects, and response headers. Different scheme, hostname or port means a different origin. In authenticated requests, check the named allowed origin, allowed method/headers, credential setting, and whether the browser sent cookies. A request may still reach the API even if the browser prevents JavaScript from reading the response.
- **401 with a verified TLS connection:** Confirm which component returned the response. Trace credentials and expiration at that component rather than altering DNS or firewall rules.
- **502 versus 504:** A refusal or broken upstream exchange often produces 502; an upstream wait that exceeds a proxy timeout often produces 504. The proxy error log gives the actual reason and destination. An HTTP status alone is not packet-level proof.

Use browser DevTools with requests to your own application. CORS is not a restriction on server-side clients and is not a replacement for authentication or CSRF defenses. Browser response policies, cookie sending rules, and application permissions each answer different questions.
