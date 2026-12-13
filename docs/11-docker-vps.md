# 11. Docker, VPS and Backend Networking Architecture

## Request path
```text
Browser
  | DNS: app.example -> VPS public IP
  | TCP 443 + TLS
VPS/cloud firewall
  |
Nginx reverse proxy (public ingress)
  | private Docker network
Express API :3000
  | private Docker network
MongoDB :27017
```

Only intended ingress should be published. MongoDB normally needs no public host port.

## Network namespaces and service discovery
Each container has its own network namespace, including loopback. `localhost` inside Express means Express itself. On a shared Compose network, Docker DNS resolves the service name `mongo` to the MongoDB container IP. Use `mongodb://mongo:27017/app`, not `localhost`.

Express commonly listens on `0.0.0.0:3000` inside its container so other containers can connect. Binding to `127.0.0.1` normally makes it reachable only inside that container.

## ports vs expose
- `ports: ["8080:3000"]` publishes host port 8080 to container port 3000.
- `expose: ["3000"]` documents an internal port; it does not publish it on the host.
- Services on the same user-defined network can communicate without host port publishing.

Docker firewall rules can interact with host firewall policy. Verify actual exposure instead of assuming a host rule alone controls every path.

## Compose teaching example
```yaml
services:
  backend:
    build: ./backend
    environment:
      MONGO_URI: mongodb://mongo:27017/myapp
    depends_on:
      mongo:
        condition: service_healthy
    networks: [private]

  mongo:
    image: mongo:8
    volumes:
      - mongo-data:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--quiet", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks: [private]

  nginx:
    image: nginx:stable
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on: [backend]
    networks: [private]

networks:
  private:
    driver: bridge

volumes:
  mongo-data:
```

This is a teaching example, not a complete production setup. Add database authentication, secrets, backups, TLS automation, health endpoints, resource limits, image pinning, log rotation and monitoring. Verify the chosen Mongo image supports the health-check command.

## Nginx and Express
```nginx
location /api/ {
    proxy_pass http://backend:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```
This is a simplified HTTP proxy location; configure TLS and redirect separately. A trailing slash in `proxy_pass` changes URI rewriting. Configure Express `trust proxy` for only the actual trusted hops, e.g. `app.set('trust proxy', 1)` for exactly one trusted proxy.

## Operations
```bash
docker compose ps
docker compose logs -f nginx
docker compose logs -f backend
docker compose logs -f mongo
docker network ls
docker network inspect <network>
docker compose exec nginx getent hosts backend
docker compose exec nginx wget -qO- http://backend:3000/health
```
`wget` must exist in the Nginx image; otherwise use an installed diagnostic container/client.

## Common failure patterns
- Domain wrong: DNS A/AAAA and caches.
- TCP 443 timeout: route/firewall/listener.
- TLS hostname mismatch: certificate/SNI.
- Nginx 502: upstream connection/process/DNS/port.
- Nginx 504: upstream delay or unresponsive service.
- `ENOTFOUND mongo`: Docker DNS/network membership.
- `ECONNREFUSED mongo:27017`: Mongo process/readiness/listener.
- HTTP 401: authentication.
- HTTP 500: application/dependency error.

## Case study: Windows → Nginx → Express → MongoDB

This case comes from the separate [network deployment lab](https://github.com/Ashish863/real-world-network-deployment-lab). It ran in Docker Desktop and was bound to the Windows host's loopback. It did not expose a public VPS.

```text
Windows browser/curl
  ├─ HTTP 127.0.0.1:8081 → Nginx:80 → HTTPS redirect
  └─ HTTPS 127.0.0.1:8443 → Nginx:443
                            └─ HTTP via Compose DNS → api:3000
                                                       └─ MongoDB protocol → mongo:27017
```

| Evidence observed in the lab | What it demonstrated | What it did not demonstrate |
|---|---|---|
| HTTPS /health returned HTTP 200 | Windows could reach Nginx using HTTPS and get a response from the API route | Database readiness, Internet exposure or public trust |
| Host tests to local ports 3000 and 27017 failed | Those API/database ports were not reachable by the tested Windows loopback path | Container-to-container ports were closed |
| Resolving `mongo` from the API worked | Compose service discovery worked on that network | The credentials and database app path worked |
| Mongo reported healthy; API database health responded | The configured checks passed at that time | Every query will succeed, or credentials/ports are safe from all other paths |

### Re-test without changing the topology

Run `docker compose ps` and the following from the **deployment lab directory**, with Docker Desktop running, the containers started, and the local certificate trusted.

```powershell
curl.exe -i https://localhost:8443/health
curl.exe -i https://localhost:8443/api/db-health
Test-NetConnection 127.0.0.1 -Port 8443
Test-NetConnection 127.0.0.1 -Port 3000
Test-NetConnection 127.0.0.1 -Port 27017
```

Port expectations for that lab: 8443 reachable; 3000 and 27017 not reachable from Windows, assuming no unrelated services own those ports. To inspect the app's view, use the Node runtime already in its container:

```bash
docker compose exec api node -e 'require("node:dns").lookup("mongo",(e,a)=>{ if(e){console.error(e.code);process.exitCode=1}else{console.log(a)} })'
docker compose logs --tail=30 nginx api mongo
```

A Compose name is stable as an address to configure, but its resolved IP can change when the container is recreated. Startup readiness is not permanent readiness; compare database health and application logs independently when failures recur. On a real VPS, also check cloud rules, the OS firewall, publicly trusted certificates and administrative access. Don't expose the database to confirm connectivity.
