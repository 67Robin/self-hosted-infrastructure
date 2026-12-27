# Reverse Proxy Configuration Guide

This guide explains how to deploy and configure Nginx Proxy Manager (NPM) as the central reverse proxy for a self-hosted Docker infrastructure.

Nginx Proxy Manager provides a web interface for managing reverse proxy hosts, SSL certificates and application routing.

## 1. Architecture Overview

The reverse proxy receives incoming HTTP and HTTPS requests and forwards them to the appropriate application containers.

```text
                 LAN Clients
                      |
                      v
                Technitium DNS
                      |
                      v
              Nginx Proxy Manager
                 Ports 80/443
                      |
                Docker webnet
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       App One     App Two     App Three
```

DNS resolves internal hostnames to the LAN IP of the reverse proxy host.

Nginx Proxy Manager uses the requested hostname to select the appropriate application upstream.

## 2. Prerequisites

Before deploying Nginx Proxy Manager, ensure:

- Docker Engine or Docker Desktop is installed.
- Docker Compose is available.
- The external Docker network `webnet` exists.
- Host ports 80, 81 and 443 are available.
- The host has a stable LAN IP.
- Internal DNS resolution is configured or planned.

Create the shared network if it does not already exist:

```bash
docker network create webnet
```

Verify:

```bash
docker network inspect webnet
```

## 3. Create the Deployment Directory

Create a dedicated directory:

```bash
mkdir -p ~/self-hosted/nginx-proxy-manager
cd ~/self-hosted/nginx-proxy-manager
```

Create the Compose file:

```bash
nano compose.yaml
```

## 4. Configure Docker Compose

Add:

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

The configuration uses:

| Port | Purpose |
|---|---|
| 80 | HTTP traffic |
| 443 | HTTPS traffic |
| 81 | Administration dashboard |

The persistent bind mounts retain Nginx Proxy Manager data and certificate files across container recreation.

For controlled deployments, pin a tested image version rather than relying indefinitely on the `latest` tag.

## 5. Start Nginx Proxy Manager

Start the service:

```bash
docker compose up -d
```

Check container status:

```bash
docker compose ps
```

Check logs:

```bash
docker compose logs -f
```

Verify that the container is running:

```bash
docker ps
```

## 6. Access the Administration Dashboard

Open:

```text
http://<HOST_LAN_IP>:81
```

Complete the initial administrator setup using the credentials and instructions supplied by your installed Nginx Proxy Manager version.

Immediately configure a strong administrator password.

Restrict dashboard access to trusted LAN clients or an appropriate management network.

Do not expose the administration dashboard directly to the public internet.

## 7. Configure DNS Records

Before creating Proxy Hosts, configure internal DNS records pointing to the reverse proxy host.

Example:

| Hostname | Destination |
|---|---|
| app.home.arpa | Host LAN IP |
| dashboard.home.arpa | Host LAN IP |
| service.home.arpa | Host LAN IP |

Multiple internal hostnames can resolve to the same Nginx Proxy Manager IP.

See the [DNS Configuration Guide](dns-configuration.md) for Technitium DNS setup.

## 8. Deploy an Application on webnet

Applications accessed through Nginx Proxy Manager should connect to the shared Docker network.

Example Compose configuration:

```yaml
services:
  example-app:
    image: your-image:latest
    container_name: example-app
    restart: unless-stopped

    expose:
      - "8080"

    networks:
      - webnet

networks:
  webnet:
    external: true
```

Start the application:

```bash
docker compose up -d
```

Verify that both Nginx Proxy Manager and the application are connected to `webnet`:

```bash
docker network inspect webnet
```

The application must listen on the expected internal port and generally bind to `0.0.0.0` so other containers can reach it.

## 9. Create a Proxy Host

Open the Nginx Proxy Manager dashboard.

Navigate to:

**Hosts → Proxy Hosts → Add Proxy Host**

Configure the following fields.

| Field | Example |
|---|---|
| Domain Names | `app.home.arpa` |
| Scheme | `http` |
| Forward Hostname / IP | `example-app` |
| Forward Port | `8080` |
| Cache Assets | Optional |
| Block Common Exploits | Enabled where appropriate |
| Websockets Support | Enable if required by the application |

Save the Proxy Host.

The reverse proxy now routes requests for `app.home.arpa` to the application container.

## 10. Configure Multiple Applications

Each application can have its own Proxy Host.

Example reference configuration:

| Domain | Upstream container | Internal port |
|---|---|---:|
| necrosand.home.arpa | `necrosand-proxy` | 20000 |
| anubis.home.arpa | `anubis-app` | 3000 |
| cookieforge.home.arpa | `cookie-forge-ctf` | 8080 |
| challenge.home.arpa | `challenge-app` | 30003 |

These names and ports are historical reference values. Verify the actual container names, application ports and DNS records before deploying.

The NECROSAND configuration uses its internal Nginx container as the Nginx Proxy Manager upstream.

## 11. Test Upstream Connectivity

Before troubleshooting browser access, test whether Nginx Proxy Manager can reach the application directly.

Example:

```bash
docker exec nginx_proxy \
  curl -I http://example-app:8080
```

If curl is unavailable inside Nginx Proxy Manager, use a temporary diagnostic container:

```bash
docker run --rm \
  --network webnet \
  curlimages/curl:latest \
  -I http://example-app:8080
```

A successful HTTP response indicates that the upstream is reachable.

## 12. Configure HTTPS

Nginx Proxy Manager supports SSL certificate management.

For an internal environment, a local CA generated with mkcert can be used.

The general workflow is:

1. Generate the certificate and matching private key.
2. Open **SSL Certificates** in Nginx Proxy Manager.
3. Select **Add SSL Certificate → Custom**.
4. Upload or paste the certificate and private key.
5. Save the certificate.
6. Edit the relevant Proxy Host.
7. Select the certificate under the SSL tab.
8. Enable Force SSL where appropriate.
9. Enable HTTP/2 if supported and required.
10. Save and test HTTPS access.

Clients must trust the issuing CA certificate.

Never distribute or publish the CA private key.

See the [SSL/HTTPS Configuration Guide](ssl-https.md) for the complete certificate procedure.

## 13. Verify Reverse Proxy Operation

Test HTTP:

```bash
curl -I http://app.home.arpa
```

Test HTTPS after certificate configuration:

```bash
curl -I https://app.home.arpa
```

Inspect the proxy container:

```bash
docker ps
docker logs nginx_proxy
```

Confirm:

- DNS resolves to the correct host.
- Nginx Proxy Manager is running.
- The Proxy Host uses the correct upstream.
- The application is healthy.
- The application and reverse proxy share `webnet`.
- The correct certificate is assigned when HTTPS is enabled.

## 14. WebSocket Support

Some applications require WebSocket connections for real-time communication.

Examples include:

- Chat applications.
- Live dashboards.
- Interactive applications.
- Real-time notifications.

Enable Websockets Support in the Proxy Host settings when the application requires it.

Also verify that the application itself supports WebSocket connections and uses the correct protocol and endpoint.

## 15. Troubleshooting

### 502 Bad Gateway

Check upstream connectivity:

```bash
docker exec nginx_proxy \
  curl -I http://example-app:8080
```

Investigate:

- Incorrect upstream hostname.
- Incorrect internal port.
- Application container not running.
- Different Docker networks.
- Application listening only on localhost.

### 504 Gateway Timeout

Check application response time, database connectivity, resource usage and proxy timeout settings.

### Proxy Host does not resolve

Check the internal DNS A record and confirm that it points to the reverse proxy host.

### Dashboard unavailable

Check:

```bash
docker compose ps
docker compose logs --tail=100
```

Confirm port 81 is available and correctly published.

### HTTPS certificate warning

Verify:

- Certificate validity.
- Hostname coverage.
- Certificate and key pairing.
- Client trust of the issuing CA.
- Certificate selection in the Proxy Host.

## 16. Backup and Recovery

Nginx Proxy Manager stores important configuration and certificate data in its persistent directories.

The example deployment uses:

```text
nginx-proxy-manager/
├── compose.yaml
├── data/
└── letsencrypt/
```

Back up the persistent data securely.

Example backup:

```bash
tar -czf npm-backup-$(date +%Y%m%d).tar.gz \
  data letsencrypt compose.yaml
```

Store backups in a secure location and restrict access because they may contain sensitive configuration and private certificate material.

Test recovery procedures before relying on backups.

## 17. Security Recommendations

- Restrict access to the administration dashboard.
- Use strong administrator credentials.
- Avoid exposing unnecessary application ports.
- Use trusted container images.
- Pin tested image versions for controlled deployments.
- Protect certificate private keys.
- Back up persistent configuration.
- Keep Nginx Proxy Manager updated.
- Use appropriate application authentication.
- Do not assume that a reverse proxy replaces application-level access controls.

## 18. Summary

Nginx Proxy Manager provides a centralized entry point for applications running on a shared Docker network.

Internal DNS maps hostnames to the reverse proxy, while Nginx Proxy Manager routes requests to the appropriate container and port.

This architecture allows multiple applications to run independently without publishing every application port directly on the host.

## Official References

- [Nginx Proxy Manager](https://nginxproxymanager.com/)
- [Nginx Proxy Manager GitHub Repository](https://github.com/NginxProxyManager/nginx-proxy-manager)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Docker Networking](https://docs.docker.com/engine/network/)
