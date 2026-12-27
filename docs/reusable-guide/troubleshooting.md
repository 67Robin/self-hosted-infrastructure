# Self-Hosted Infrastructure Troubleshooting Guide

This guide provides a systematic approach to identifying and resolving common problems in a Docker-based self-hosted infrastructure.

It covers Docker, networking, DNS, Nginx Proxy Manager, HTTPS, application deployment, databases, and host resource problems.

The procedures are designed for macOS and Linux environments using Docker, Docker Compose, Technitium DNS, and Nginx Proxy Manager.

> **Note:** This is a reusable troubleshooting reference. Commands and examples should be adapted to the actual host, application, container names, and network configuration.

---

## 1. Troubleshooting Methodology

When a service becomes unavailable, avoid changing multiple configurations simultaneously.

Follow a systematic troubleshooting process:

1. Identify the affected service.
2. Check whether the host is running correctly.
3. Verify the container state.
4. Inspect application and container logs.
5. Check Docker network connectivity.
6. Verify DNS resolution.
7. Check port availability and firewall rules.
8. Verify reverse proxy configuration.
9. Test the application directly.
10. Apply one change at a time and verify the result.

### Infrastructure troubleshooting flow

```text
          Service Unavailable
                  |
                  v
          Check Host Status
                  |
                  v
          Check Container State
                  |
                  v
          Inspect Container Logs
                  |
                  v
          Check Docker Network
                  |
                  v
             Check DNS
                  |
                  v
        Check Reverse Proxy
                  |
                  v
          Check Application
                  |
                  v
          Verify Resolution
```

### Useful initial commands

Check Docker:

```bash
docker version
docker info
docker ps
```

Check Compose services:

```bash
docker compose ps
```

Check recent container logs:

```bash
docker logs --tail=100 <container_name>
```

Check available disk space:

```bash
df -h
```

Check memory:

```bash
free -h
```

Note: `free` is commonly available on Linux. On macOS, use Activity Monitor or:

```bash
vm_stat
```

---

## 2. Docker Troubleshooting

### 2.1 Docker daemon is not running

**Symptoms:**

- Docker commands fail.
- Docker CLI cannot connect to the Docker daemon.
- Containers cannot be started or inspected.

Example error:

```text
Cannot connect to the Docker daemon
```

**Check Docker:**

```bash
docker info
```

**Linux:**

Check the Docker service:

```bash
sudo systemctl status docker
```

Start Docker if necessary:

```bash
sudo systemctl start docker
```

Enable automatic startup:

```bash
sudo systemctl enable docker
```

**macOS with Docker Desktop:**

1. Open Docker Desktop.
2. Wait for the engine to finish starting.
3. Check the Docker status.
4. Retry:

```bash
docker info
```

### 2.2 Container exits immediately

**Symptoms:**

- Container repeatedly stops.
- Application is unavailable.
- Container status shows `Exited`.

Inspect:

```bash
docker ps -a
```

Read logs:

```bash
docker logs <container_name>
```

Inspect the exit code:

```bash
docker inspect <container_name> \
  --format='{{.State.ExitCode}}'
```

Common causes:

- Incorrect startup command.
- Missing environment variables.
- Invalid configuration.
- Application dependency failures.
- Permission problems.
- Missing files or mounted directories.

Resolve the actual startup error before restarting the service.

### 2.3 Container repeatedly restarts

Check its state:

```bash
docker ps -a
```

Inspect restart count:

```bash
docker inspect <container_name> \
  --format='{{.RestartCount}}'
```

Inspect logs:

```bash
docker logs --tail=200 <container_name>
```

Common causes include:

- Application startup failure.
- Database unavailable.
- Invalid configuration.
- Failed health checks.
- Insufficient resources.

### 2.4 Image pull failure

Example error:

```text
pull access denied
```

Check the image:

```bash
docker image ls
```

Try pulling it manually:

```bash
docker pull <image_name>:<tag>
```

Check:

- Image name and tag.
- Registry availability.
- Authentication.
- Repository permissions.
- Architecture compatibility.

For private registries:

```bash
docker login
```

Avoid placing registry passwords directly in shell commands or repository files.

### 2.5 Permission denied

Example:

```text
permission denied while trying to connect to the Docker daemon
```

On Linux, check group membership:

```bash
groups
```

Add the current user to the Docker group if appropriate:

```bash
sudo usermod -aG docker "$USER"
```

Log out and log back in for group membership changes to take effect.

**Security warning:** Membership in the Docker group effectively grants root-level control over the host. Only grant this access to trusted users.

### 2.6 Docker disk usage is high

Check Docker storage:

```bash
docker system df
```

List containers:

```bash
docker ps -a
```

List images:

```bash
docker image ls
```

Inspect volumes:

```bash
docker volume ls
```

Remove unused objects carefully:

```bash
docker container prune
docker image prune
docker network prune
```

Do not run volume pruning or broad cleanup commands without first checking whether persistent application data depends on those volumes.

Avoid:

```bash
docker system prune --volumes
```

unless you have verified that removing unused volumes is safe.

---

## 3. Docker Networking Problems

### 3.1 Application cannot communicate with Nginx Proxy Manager

**Symptoms:**

- NPM returns 502 Bad Gateway.
- Backend containers are running.
- Direct application access through the proxy fails.

Check the shared network:

```bash
docker network ls
```

Inspect `webnet`:

```bash
docker network inspect webnet
```

Verify that both the application and NPM containers are connected.

Check the application container:

```bash
docker inspect <container_name>
```

Check NPM:

```bash
docker inspect nginx_proxy
```

Both containers should have a common Docker network.

### 3.2 Container name cannot be resolved

Test from a container attached to `webnet`:

```bash
docker run --rm \
  --network webnet \
  busybox nslookup <container_name>
```

Check:

- Correct container or service name.
- Shared network membership.
- Container running state.
- Duplicate or conflicting aliases.

Use Docker network aliases when a stable network-specific name is required.

### 3.3 Application listens only on localhost

A backend application may be running but inaccessible from other containers.

For example, an application listening on:

```text
127.0.0.1:8080
```

may only accept connections inside its own container.

Configure it to listen on:

```text
0.0.0.0:8080
```

The actual port must match the application's configuration.

### 3.4 Container port is incorrect

Inspect exposed and published ports:

```bash
docker port <container_name>
```

Inspect container configuration:

```bash
docker inspect <container_name>
```

Remember:

- `expose` documents an internal container port.
- `ports` publishes a port through the Docker host.
- NPM normally connects to the application's internal container port over the shared network.

### 3.5 Test connectivity using a diagnostic container

If NPM does not contain diagnostic tools, use a temporary container:

```bash
docker run --rm \
  --network webnet \
  curlimages/curl:latest \
  -I http://<container_name>:<port>
```

For DNS diagnostics:

```bash
docker run --rm \
  --network webnet \
  busybox nslookup <container_name>
```

These commands do not require installing troubleshooting utilities inside the production application container.

---

## 4. DNS Troubleshooting

DNS problems can make a working application appear unavailable.

### 4.1 Domain returns NXDOMAIN

Example:

```text
NXDOMAIN
```

This means the DNS resolver did not find the requested name.

Check:

```bash
nslookup app.home.arpa
```

Or:

```bash
dig app.home.arpa
```

Verify:

- The DNS zone exists.
- The hostname record exists.
- The record is spelled correctly.
- The client is using the intended DNS server.
- The DNS server has loaded the latest configuration.

For this infrastructure, internal application records should generally point to the Nginx Proxy Manager host's LAN IP.

### 4.2 DNS query times out

Example:

```text
connection timed out
```

Check the DNS server:

- Is Technitium running?
- Is the DNS service listening?
- Is port 53 available?
- Is the firewall allowing DNS traffic?
- Is the client configured with the correct resolver?

Check DNS ports on Linux:

```bash
sudo ss -lntup | grep ':53'
```

On macOS:

```bash
sudo lsof -nP -iUDP:53
sudo lsof -nP -iTCP:53
```

DNS normally uses both UDP and TCP port 53.

### 4.3 Client is using the wrong DNS server

Check the active resolver configuration.

**macOS:**

```bash
scutil --dns
```

**Linux:**

```bash
resolvectl status
```

Some Linux distributions may use different resolver management tools.

Check whether the client is using the intended Technitium DNS server.

### 4.4 DNS cache problems

A client may retain an old DNS response.

**macOS:**

```bash
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

**Linux with systemd-resolved:**

```bash
sudo resolvectl flush-caches
```

Retry:

```bash
nslookup app.home.arpa
```

### 4.5 DNS resolves to an incorrect IP

Check the returned address:

```bash
dig +short app.home.arpa
```

Compare it with the current LAN IP of the Nginx Proxy Manager host.

Avoid relying on an IP address that may change after a router or DHCP lease update.

A DHCP reservation is recommended for infrastructure hosts.

---

## 5. Nginx Proxy Manager Troubleshooting

### 5.1 NPM dashboard is inaccessible

The NPM administration interface commonly uses port 81.

Check:

```bash
docker ps
```

Verify the port mapping:

```text
0.0.0.0:81 -> 81
```

Check the container logs:

```bash
docker logs --tail=100 nginx_proxy
```

Check whether port 81 is occupied.

**macOS:**

```bash
sudo lsof -nP -iTCP:81
```

**Linux:**

```bash
sudo ss -lntp | grep ':81'
```

Access the dashboard:

```text
http://<NPM_HOST_LAN_IP>:81
```

### 5.2 502 Bad Gateway

A 502 generally indicates that NPM could not successfully communicate with the configured upstream.

Check:

1. Application container state.
2. Upstream hostname.
3. Internal application port.
4. Docker network membership.
5. Application listening interface.
6. Backend application logs.

Test the upstream directly:

```bash
docker exec nginx_proxy \
  curl -I http://<container_name>:<port>
```

If curl is unavailable inside NPM, use a diagnostic container attached to `webnet`.

### 5.3 504 Gateway Timeout

A 504 indicates that the proxy did not receive a timely response from its upstream.

Possible causes:

- Slow application response.
- Database query delays.
- Backend overload.
- Network connectivity problems.
- Application dependency failures.

Inspect application logs:

```bash
docker compose logs --tail=200 app
```

Check resource usage:

```bash
docker stats
```

Investigate the underlying delay before increasing proxy timeouts.

### 5.4 404 Not Found

Possible causes:

- Incorrect domain configuration.
- Incorrect application route.
- Wrong upstream service.
- Application does not implement the requested path.

Test the backend directly and compare its response with the NPM response.

### 5.5 WebSocket connection failure

Applications using WebSockets may require WebSocket support in the Proxy Host configuration.

Check:

- WebSocket support is enabled where required.
- The backend supports WebSocket connections.
- Reverse proxy headers are configured correctly.
- The application is reachable on the expected internal port.

Inspect browser developer tools for failed WebSocket requests.

### 5.6 NPM container logs

Inspect recent logs:

```bash
docker logs --tail=200 nginx_proxy
```

Follow logs:

```bash
docker logs -f nginx_proxy
```

Use logs alongside upstream connectivity tests rather than assuming every proxy error is caused by NPM itself.

---

## 6. SSL and HTTPS Troubleshooting

### 6.1 Browser reports certificate is not trusted

Possible causes:

- The client does not trust the private CA.
- The wrong certificate is configured.
- The certificate has expired.
- The certificate chain is incorrect.

For mkcert-based internal HTTPS, make sure the client trusts the public `rootCA.pem` certificate.

Never distribute `rootCA-key.pem`.

### 6.2 Certificate hostname mismatch

Inspect the certificate:

```bash
openssl x509 \
  -in certificate.pem \
  -noout \
  -subject \
  -issuer \
  -dates \
  -ext subjectAltName
```

Confirm that the requested hostname is included in the certificate's subject alternative names.

### 6.3 Certificate has expired

Check validity:

```bash
openssl x509 \
  -in certificate.pem \
  -noout \
  -dates
```

Generate or obtain a replacement certificate and update NPM.

Verify the new certificate after configuration.

### 6.4 HTTPS fails but HTTP works

Check:

- Port 443 is published and reachable.
- NPM is running.
- The correct certificate is assigned.
- The Proxy Host SSL settings are correct.
- Firewall rules allow the connection.
- The client trusts the issuing CA.

Test:

```bash
curl -Iv https://app.home.arpa
```

For an untrusted internal CA during diagnosis:

```bash
curl --cacert rootCA.pem \
  -Iv https://app.home.arpa
```

Do not use disabled certificate verification as a permanent solution.

### 6.5 Redirect loop

A redirect loop can occur when an application and reverse proxy disagree about the original request scheme.

Check:

- NPM Force SSL configuration.
- Application HTTPS settings.
- Trusted proxy settings.
- Forwarded protocol headers.
- Application base URL.

Configure the application to trust proxy headers only from appropriate trusted proxy sources.

---

## 7. Application Deployment Problems

### 7.1 Docker Compose configuration error

Validate the configuration:

```bash
docker compose config
```

Check:

- YAML indentation.
- Service names.
- Environment variables.
- Volume paths.
- Network declarations.
- Image references.

### 7.2 Application cannot connect to the database

Check the database:

```bash
docker compose ps
docker compose logs db
```

Verify:

- Database hostname.
- Database port.
- Username.
- Password.
- Database name.
- Database readiness.
- Shared network connectivity.

The application should normally use the database service or container hostname and internal database port.

### 7.3 Environment variables are missing

Inspect the resolved Compose configuration:

```bash
docker compose config
```

Be careful when sharing its output because interpolated configuration can contain sensitive values.

Check the environment file:

```bash
ls -la .env
```

Verify that the variable names match the application's documentation.

### 7.4 Application is unhealthy

Check:

```bash
docker ps
```

Inspect health information:

```bash
docker inspect <container_name> \
  --format='{{json .State.Health}}'
```

Possible causes:

- Incorrect health-check endpoint.
- Incorrect internal port.
- Application startup takes longer than expected.
- Health-check utility is missing from the image.
- Application is not responding correctly.

A health check must test something meaningful for that application.

### 7.5 Data disappears after container recreation

Check persistent volumes:

```bash
docker volume ls
```

Inspect mounts:

```bash
docker inspect <container_name> \
  --format='{{json .Mounts}}'
```

Verify that database and application data are stored in persistent volumes or suitable bind mounts.

Do not remove volumes during routine application updates.

---

## 8. Port and Firewall Troubleshooting

### 8.1 Port is already in use

**macOS:**

```bash
sudo lsof -nP -iTCP:80
sudo lsof -nP -iTCP:443
sudo lsof -nP -iTCP:81
```

**Linux:**

```bash
sudo ss -lntup
```

Identify the process using the port before changing or stopping anything.

Do not terminate an unknown process simply because it occupies a required port.

### 8.2 Check Linux firewall rules

For UFW:

```bash
sudo ufw status verbose
```

Review rules for required infrastructure ports.

Typical ports include:

| Port | Purpose |
|---|---|
| 53 TCP/UDP | DNS |
| 80 TCP | HTTP |
| 81 TCP | NPM administration |
| 443 TCP | HTTPS |

Only permit ports that are required by the deployment.

**Important:** Docker-published ports can bypass some UFW filtering behavior. Review Docker firewall integration and use the appropriate Docker firewall controls, such as the `DOCKER-USER` chain where applicable.

Do not assume that a UFW rule alone provides complete protection for every published Docker port.

### 8.3 Check connectivity to a host port

From a client:

```bash
nc -vz <host_ip> 443
```

Test HTTP:

```bash
curl -I http://<host_ip>
```

Test HTTPS:

```bash
curl -Iv https://<hostname>
```

A successful TCP connection does not guarantee that the application is functioning correctly.

---

## 9. Performance and Resource Problems

### 9.1 High CPU usage

Check container resource consumption:

```bash
docker stats
```

Identify containers consuming unusually high CPU.

Inspect application logs and workload behavior.

### 9.2 High memory usage

Check:

```bash
docker stats
```

On Linux:

```bash
free -h
```

On macOS:

```bash
vm_stat
```

Potential causes:

- Memory leaks.
- Excessive concurrent workloads.
- Database memory consumption.
- Too many running containers.
- Resource limits not configured appropriately.

Reduce unnecessary workloads and review container resource requirements.

### 9.3 Disk space exhausted

Check:

```bash
df -h
```

Check Docker storage:

```bash
docker system df
```

Inspect application logs and persistent storage directories.

Common causes:

- Unrotated container logs.
- Large database files.
- Old Docker images.
- Accumulated backups.
- Unused build cache.

Clean up only verified unused data.

### 9.4 Slow application responses

Investigate:

- Application CPU and memory.
- Database query performance.
- Network latency.
- Reverse proxy response time.
- Storage performance.
- Application dependencies.

Do not assume that increasing proxy timeout values will resolve an underlying application performance problem.

---

## 10. Useful Diagnostic Command Reference

### Docker

```bash
docker version
docker info
docker ps -a
docker image ls
docker volume ls
docker network ls
docker system df
docker stats
```

### Docker Compose

```bash
docker compose config
docker compose ps
docker compose logs --tail=100
docker compose restart
docker compose up -d
```

### Networking

```bash
ip addr
ip route
ping <ip_address>
traceroute <ip_address>
nc -vz <host> <port>
```

On macOS, use:

```bash
ifconfig
netstat -rn
route -n get default
```

Some Linux systems use `tracepath` or `trace` instead of `traceroute`, depending on installed packages.

### DNS

```bash
nslookup <hostname>
dig <hostname>
dig +short <hostname>
```

### Ports

```bash
sudo lsof -nP -i
```

Linux alternative:

```bash
sudo ss -lntup
```

### Logs

```bash
docker logs --tail=100 <container_name>
docker logs -f <container_name>
docker compose logs --tail=100
```

---

## 11. Systematic Incident Investigation Example

Consider an application that is accessible through its container but unavailable through its internal hostname.

### Step 1: Check application state

```bash
docker ps
```

Confirm the application container is running.

### Step 2: Check application logs

```bash
docker logs --tail=100 my-app
```

Look for startup errors or application failures.

### Step 3: Check network membership

```bash
docker network inspect webnet
```

Confirm the application and NPM are connected.

### Step 4: Test the upstream

```bash
docker exec nginx_proxy \
  curl -I http://my-app:8080
```

If this fails, investigate container networking, service names, ports, and application listening interfaces.

### Step 5: Check DNS

```bash
nslookup myapp.home.arpa
```

Confirm that the hostname resolves to the reverse proxy host.

### Step 6: Check HTTPS

```bash
curl -Iv https://myapp.home.arpa
```

Investigate certificate trust, hostname matching, port 443 and proxy configuration.

### Step 7: Verify the browser

Open the application hostname and confirm that the expected application loads.

Document the root cause and the corrective action so the same problem can be resolved more quickly in the future.

---

## 12. Operational Best Practices

To make troubleshooting easier over time:

- Use consistent container and service names.
- Maintain separate Compose projects where practical.
- Keep application configuration under version control without secrets.
- Maintain an `.env.example` file.
- Use persistent storage for important data.
- Monitor container health and resource usage.
- Keep application and infrastructure logs accessible.
- Back up databases and application configuration.
- Record changes to network and DNS configuration.
- Document known issues and their resolutions.
- Test recovery procedures periodically.
- Avoid making multiple unrelated changes during an incident.

### Recommended troubleshooting record

For significant incidents, record:

| Field | Description |
|---|---|
| Incident | What stopped working? |
| Impact | Which services or users were affected? |
| Symptoms | What errors were observed? |
| Root cause | What caused the failure? |
| Resolution | What fixed the issue? |
| Prevention | How can recurrence be reduced? |

---

## 13. Related Documentation

- [Infrastructure Architecture](../01-architecture.md)
- [MacBook Setup](../macbook-setup/README.md)
- [Docker Networking Guide](docker-network.md)
- [DNS Configuration Guide](dns-configuration.md)
- [Reverse Proxy Guide](reverse-proxy.md)
- [Application Deployment Guide](application-deployment.md)
- [SSL and HTTPS Guide](ssl-https.md)

---

**End of Self-Hosted Infrastructure Troubleshooting Guide**