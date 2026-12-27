# Infrastructure Troubleshooting Guide

This guide covers common issues encountered when operating a self-hosted Docker infrastructure using macOS, Technitium DNS, Docker Desktop and Nginx Proxy Manager.

> **Reference note:** These troubleshooting procedures are based on the previously deployed infrastructure. The original environment has since been cleared, so commands and configurations should be validated against the actual deployment.

## 1. Docker Desktop Issues

### Docker daemon is not running

**Symptoms:**
- Docker commands fail.
- Docker Compose cannot connect to the daemon.
- Docker reports that the Docker engine is unavailable.

**Solution:**

Start Docker Desktop and wait until the engine is running.

Verify:

```bash
docker info
docker ps
```

### Docker container keeps restarting

Inspect container status:

```bash
docker ps -a
```

Check logs:

```bash
docker logs <container_name>
```

For Compose applications:

```bash
docker compose ps
docker compose logs --tail=100
```

Check environment variables, application configuration, port conflicts and container health checks.

## 2. Docker Network Issues

### Container cannot communicate with another container

**Possible causes:**
- Containers are connected to different networks.
- The destination container is not running.
- Incorrect container name or port.
- Application is listening only on localhost.

Inspect the network:

```bash
docker network inspect webnet
```

Check container network membership:

```bash
docker inspect <container_name>
```

Test connectivity from Nginx Proxy Manager:

```bash
docker exec nginx_proxy \
  curl -I http://<container_name>:<port>
```

If curl is unavailable inside the container, use a temporary diagnostic container:

```bash
docker run --rm \
  --network webnet \
  curlimages/curl:latest \
  -I http://<container_name>:<port>
```

### External Docker network does not exist

If Compose reports that an external network cannot be found:

```bash
docker network ls
```

Create the network:

```bash
docker network create webnet
```

Restart the application:

```bash
docker compose up -d
```

### Container name cannot be resolved

Check that both containers are connected to the same user-defined Docker network.

```bash
docker network inspect webnet
```

Use the correct container name or network alias as the upstream hostname.

## 3. Technitium DNS Issues

### DNS returns NXDOMAIN

**Symptoms:**
- Internal hostname does not resolve.
- Browser reports that the server cannot be found.
- `nslookup` returns NXDOMAIN.

Check DNS resolution:

```bash
nslookup app.home.arpa
```

Specify the DNS server directly:

```bash
nslookup app.home.arpa <DNS_SERVER_IP>
```

Check:
- DNS zone exists.
- Correct A record exists.
- Record points to the reverse proxy's LAN IP.
- Client is using the intended DNS server.

### DNS queries time out

Check that Technitium DNS is running and listening on port 53.

Test UDP and TCP DNS:

```bash
dig @<DNS_SERVER_IP> app.home.arpa
dig +tcp @<DNS_SERVER_IP> app.home.arpa
```

Check firewall rules and network connectivity.

### DNS works on one device but not another

Possible causes:
- Client uses a different DNS server.
- DNS cache contains an old record.
- Router DHCP distributes another DNS server.
- Client uses private DNS or encrypted DNS.

Inspect the DNS configuration on the affected device and clear its DNS cache where appropriate.

### DNS record points to an outdated IP

Check the current host IP:

```bash
ipconfig getifaddr en0
```

Update the DNS A record if the host IP has changed.

For a stable home infrastructure, consider configuring a DHCP reservation on the router.

## 4. Nginx Proxy Manager Issues

### 502 Bad Gateway

A 502 response commonly means that Nginx Proxy Manager cannot obtain a valid response from the configured upstream.

Check the application:

```bash
docker ps
docker logs <application_container>
```

Test upstream connectivity:

```bash
docker exec nginx_proxy \
  curl -I http://<container_name>:<port>
```

Verify:
- Correct upstream hostname.
- Correct internal application port.
- Both containers are connected to `webnet`.
- Application is running and listening on `0.0.0.0`.
- Application is returning a valid HTTP response.

### 504 Gateway Timeout

A 504 response indicates that the upstream did not respond within the configured timeout.

Investigate:
- Application performance.
- Database connectivity.
- Long-running requests.
- Container resource limits.
- Nginx proxy timeout settings.

Check application logs before increasing timeout values.

### Nginx Proxy Manager dashboard unavailable

The historical dashboard port was 81.

Check:

```bash
docker ps
docker logs nginx_proxy
```

Try:

```text
http://<MACBOOK_LAN_IP>:81
```

Confirm that the container publishes port 81 and that no other service is using the port.

### Proxy Host works by IP but not hostname

Check:
- DNS A record.
- Proxy Host domain configuration.
- Client DNS configuration.
- Browser DNS cache.
- Nginx Proxy Manager logs.

The internal hostname must resolve to the reverse proxy's LAN IP.

## 5. Port Conflicts

### Docker cannot bind to a host port

Example error:

```text
Bind for 0.0.0.0:80 failed: port is already allocated
```

Check the process using the port:

```bash
sudo lsof -i :80
sudo lsof -i :443
sudo lsof -i :81
```

Stop or reconfigure the conflicting service before restarting the container.

### Application port is inaccessible

Check the application listener inside its container:

```bash
docker exec <container_name> \
  sh -c "ss -tulnp"
```

The application should listen on the expected internal port and generally bind to `0.0.0.0` for access from other containers.

If `ss` is unavailable, use the application's logs or another diagnostic utility.

## 6. SSL/HTTPS Issues

### Browser reports an untrusted certificate

Check whether the client trusts the root CA certificate generated by mkcert.

Verify the certificate:

```bash
openssl x509 \
  -in certificate.pem \
  -noout \
  -issuer \
  -subject \
  -dates
```

Install the public root CA certificate on the client device if it is not trusted.

Never distribute the CA private key.

### Certificate hostname mismatch

Inspect the Subject Alternative Name:

```bash
openssl x509 \
  -in certificate.pem \
  -noout \
  -ext subjectAltName
```

Ensure the requested hostname is covered by the certificate.

### HTTPS connection refused

Check Nginx Proxy Manager:

```bash
docker ps
docker logs nginx_proxy
```

Confirm that port 443 is published and available on the host.

### HTTP works but HTTPS fails

Check:
- SSL certificate assignment.
- Certificate and private-key pairing.
- Certificate validity period.
- Client trust configuration.
- Nginx Proxy Manager logs.
- Host port 443 availability.

## 7. Application Deployment Issues

### Container starts but application is unavailable

Inspect:

```bash
docker compose ps
docker compose logs --tail=100
```

Check:
- Required environment variables.
- Database connectivity.
- Application startup errors.
- Internal listening port.
- Container health status.

### Application loses data after recreation

Check whether persistent Docker volumes or bind mounts are configured.

List volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect <volume_name>
```

Ensure database files and important application data are stored in persistent storage rather than only in the container's writable layer.

### Application image does not support Apple Silicon

Check image architecture:

```bash
docker image inspect <image_name> \
  --format '{{.Architecture}}'
```

Prefer images that support `arm64`.

Some images may require an alternative architecture or emulation. Emulation can introduce performance overhead.

## 8. Resource and Performance Issues

### Docker containers consume too much memory

Inspect Docker resource usage:

```bash
docker stats
```

Check Docker Desktop resource settings and reduce unnecessary running containers.

On an 8 GB MacBook Air, avoid running too many memory-intensive containers and virtual machines simultaneously.

### Disk space is running low

Check disk usage:

```bash
df -h
docker system df
```

Remove unused resources carefully:

```bash
docker image prune
docker container prune
```

To remove unused build cache:

```bash
docker builder prune
```

Do not use destructive cleanup commands without understanding their impact. In particular, avoid pruning volumes unless you have confirmed that their data is no longer required and has been backed up.

## 9. Useful Diagnostic Commands

| Purpose | Command |
|---|---|
| Running containers | `docker ps` |
| All containers | `docker ps -a` |
| Container logs | `docker logs <name>` |
| Resource usage | `docker stats` |
| Docker networks | `docker network ls` |
| Network details | `docker network inspect webnet` |
| Docker volumes | `docker volume ls` |
| Compose status | `docker compose ps` |
| Compose logs | `docker compose logs` |
| DNS lookup | `nslookup <hostname>` |
| HTTP test | `curl -I <URL>` |
| Port inspection | `sudo lsof -i :80` |
| Disk usage | `df -h` |

## 10. Recommended Troubleshooting Workflow

When an application is unavailable, investigate in this order:

1. **Host:** Is the Mac running and connected to the LAN?
2. **Docker:** Is Docker Desktop running?
3. **Container:** Is the application container healthy?
4. **Application:** Is the application listening on the expected port?
5. **Network:** Are the application and reverse proxy connected to `webnet`?
6. **Upstream:** Can Nginx Proxy Manager reach the application?
7. **Proxy:** Is the Proxy Host configured correctly?
8. **DNS:** Does the hostname resolve to the correct LAN IP?
9. **TLS:** Is the correct certificate installed and trusted?
10. **Client:** Can the browser reach the hostname?

This layered approach helps isolate the failing component instead of changing multiple configurations at once.

## 11. Summary

A reliable troubleshooting process starts with the host, then checks Docker, application health, network connectivity, reverse proxy configuration, DNS and TLS.

Collect logs and verify each layer before making configuration changes. This reduces unnecessary modifications and makes infrastructure issues easier to diagnose.
