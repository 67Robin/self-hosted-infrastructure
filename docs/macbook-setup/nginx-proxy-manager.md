
# Nginx Proxy Manager

## 1. Overview

Nginx Proxy Manager (NPM) is used as the centralized reverse proxy for the self-hosted infrastructure.

It provides a web-based interface for managing proxy hosts, SSL certificates and routing rules.

Instead of accessing applications through individual IP addresses and ports, users can access them through internal domain names.

## 2. Architecture

```text
                 LAN CLIENT
                     |
                     |
              Internal DNS
                     |
                     v
              MacBook LAN IP
                     |
                     v
             Nginx Proxy Manager
                /    |    \
               /     |     \
              v      v      v
          NECROSAND Anubis Cookie Forge
              |
              |
        Shared Docker Network
              webnet
```

NPM receives HTTP and HTTPS requests and forwards them to the appropriate application container through the shared Docker network.

## 3. Previous Configuration

The reference implementation used the following configuration:

| Setting | Value |
|---|---|
| Container name | nginx_proxy |
| Docker image | jc21/nginx-proxy-manager |
| HTTP port | 80 |
| HTTPS port | 443 |
| Administration port | 81 |
| Docker network | webnet |
| Data directory | /data |
| Certificate directory | /etc/letsencrypt |

The administration interface was available on the MacBook LAN IP at port 81.

## 4. Prerequisites

Before deploying NPM:

- Docker Desktop or Docker Engine must be running.
- Docker Compose must be available.
- The external Docker network `webnet` must exist.
- Host ports 80, 81 and 443 must be available.

Create the network if it does not already exist:

```bash
docker network create webnet
```

## 5. Docker Compose Deployment

Create a directory for NPM:

```bash
mkdir -p ~/self-hosted-infrastructure/npm
cd ~/self-hosted-infrastructure/npm
```

Create `docker-compose.yml`:

```yaml
services:
  nginx-proxy-manager:
    image: jc21/nginx-proxy-manager:latest
    container_name: nginx_proxy
    restart: unless-stopped

    ports:
      - "80:80"
      - "443:443"
      - "81:81"

    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt

    networks:
      - webnet

networks:
  webnet:
    external: true
```

Start the service:

```bash
docker compose up -d
```

Check the container:

```bash
docker ps
```

Check logs:

```bash
docker logs nginx_proxy
```

Note: The `latest` image tag is used here for simplicity. For a controlled production deployment, select and pin a tested image version.

## 6. Access the Administration Interface

Open a browser and navigate to:

```text
http://<MACBOOK_LAN_IP>:81
```

Replace the placeholder with the actual host LAN IP address.

Complete the initial NPM administrator setup.

The administration interface should only be accessible to trusted administrators.

## 7. Configure a Proxy Host

To publish an internal application through NPM:

1. Open the NPM dashboard.
2. Navigate to Hosts.
3. Select Proxy Hosts.
4. Click Add Proxy Host.
5. Enter the application domain.
6. Select the upstream scheme.
7. Enter the application container name.
8. Enter its internal listening port.
9. Save the proxy host.

Example configuration:

| Field | Example |
|---|---|
| Domain | cookie.home.arpa |
| Scheme | http |
| Forward hostname | cookie-forge-ctf |
| Forward port | 8080 |

The hostname and port must match the actual application container configuration.

## 8. Application Routing Examples

The following are reference routing targets from the previous deployment.

| Application | Container | Internal port |
|---|---|---:|
| NECROSAND | necrosand-proxy | 20000 |
| Anubis | anubis-app | 3000 |
| Cookie Forge | cookie-forge-ctf | 8080 |
| Challenge | challenge-app | 30003 |

These targets must be verified against the actual Compose files and application listeners before deployment.

## 9. Container Connectivity Testing

NPM must be able to reach the upstream application container.

Example:

```bash
docker exec nginx_proxy \
  curl -I http://cookie-forge-ctf:8080
```

A successful HTTP response indicates that the upstream is reachable.

If curl is unavailable inside the NPM container, use a temporary diagnostic container connected to `webnet`.

## 10. SSL and HTTPS

NPM can terminate HTTPS connections and forward requests to application containers over the internal Docker network.

For private internal domains, a private certificate authority can be used.

The client devices must trust the corresponding root CA certificate.

Refer to:

[SSL and HTTPS Configuration](ssl-https.md)

Never commit private keys or certificate authority private keys to the repository.

## 11. Security Considerations

- Restrict access to the administration interface.
- Do not expose the NPM dashboard to the public internet.
- Use strong administrator credentials.
- Keep NPM updated.
- Maintain backups of persistent NPM data.
- Avoid exposing application ports directly.
- Use HTTPS for browser-facing application access where appropriate.

## 12. Troubleshooting

### HTTP 502 Bad Gateway

Possible causes:

- Incorrect upstream container name.
- Incorrect internal port.
- Application container is stopped.
- Application is not listening on the expected port.
- NPM and application are not connected to the same Docker network.

Check running containers:

```bash
docker ps
```

Check network membership:

```bash
docker network inspect webnet
```

Test upstream connectivity:

```bash
docker exec nginx_proxy \
  curl -I http://<CONTAINER_NAME>:<PORT>
```

### Connection refused

Verify that the application listens on `0.0.0.0` inside the container rather than only on `127.0.0.1`.

### Proxy host does not resolve

Check the internal DNS record and verify that it points to the current MacBook LAN IP.

### Port already in use

Check whether another process is occupying ports 80, 81 or 443.

On macOS:

```bash
sudo lsof -nP -iTCP:80 -iTCP:81 -iTCP:443 -sTCP:LISTEN
```

Resolve the conflict before starting NPM.

## 13. Backup and Recovery

NPM persistent data is stored in the mounted data directory.

The reference deployment uses:

```text
npm/
├── docker-compose.yml
├── data/
└── letsencrypt/
```

Back up the persistent directories securely.

Do not commit these directories to GitHub because they may contain sensitive configuration and certificate material.

