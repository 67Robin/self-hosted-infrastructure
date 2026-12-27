# Application Deployment

This guide documents how applications were deployed behind Nginx Proxy Manager using Docker Compose and a shared external Docker network.

> **Reference configuration:** The applications documented here were previously deployed and tested in the self-hosted environment. The original infrastructure has since been cleared. Container names, ports, and configurations below are historical reference values and should be verified before reuse.

## 1. Deployment Architecture

Each application runs as an independent Docker Compose project.

The applications connect to a shared external Docker network named `webnet`. Nginx Proxy Manager uses this network to communicate with application containers.

```text
                    LAN Clients
                         |
                         v
                  Technitium DNS
                         |
                         v
                  Nginx Proxy Manager
                         |
                    webnet network
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      NECROSAND        Anubis       Cookie Forge
      :20000           :3000           :8080
                         |
                         v
                     Challenge
                       :30003
```

The diagram is conceptual. Each application is an independent deployment; the applications do not necessarily depend on one another.

## 2. Shared Docker Network

Before deploying applications, create the external network if it does not already exist:

```bash
docker network create webnet
```

Verify:

```bash
docker network ls
docker network inspect webnet
```

Every application that needs to communicate with Nginx Proxy Manager must join this network.

## 3. Application Reference Configuration

The following table records the historical container names and internal ports.

| Application | Container name | Internal port |
|---|---|---:|
| NECROSAND internal Nginx | `necrosand-proxy` | 20000 |
| NECROSAND backend | `necrosand-hub` | 3000 |
| Anubis | `anubis-app` | 3000 |
| Cookie Forge | `cookie-forge-ctf` | 8080 |
| Challenge | `challenge-app` | 30003 |

The NECROSAND backend was accessed through its internal Nginx container. Nginx Proxy Manager forwarded requests to `necrosand-proxy:20000`.

The Challenge port and application listener should be verified before using this configuration.

## 4. Docker Compose Configuration

A typical application Compose configuration should connect the service to the external `webnet` network.

Example:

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

Replace the image, container name, and port with the actual application configuration.

### Why use `expose` instead of `ports`?

For applications accessed only through Nginx Proxy Manager:

- `expose` makes the container port available to other containers on the Docker network.
- `ports` publishes the container port on the Mac host.
- Publishing application ports unnecessarily increases direct host-level exposure.

Only publish application ports when direct host access is actually required.

## 5. NECROSAND Deployment

NECROSAND used an internal Nginx container to route traffic to its backend.

Historical container arrangement:

```text
Nginx Proxy Manager
        |
        v
necrosand-proxy:20000
        |
        v
necrosand-hub:3000
```

The Nginx Proxy Manager upstream configuration was:

```text
Forward Hostname: necrosand-proxy
Forward Port:     20000
Scheme:           http
```

Both containers should be connected to `webnet`.

Verify connectivity from the Nginx Proxy Manager container:

```bash
docker exec nginx_proxy \
  curl -I http://necrosand-proxy:20000
```

## 6. Anubis Deployment

Historical upstream configuration:

```text
Forward Hostname: anubis-app
Forward Port:     3000
Scheme:           http
```

Verify:

```bash
docker exec nginx_proxy \
  curl -I http://anubis-app:3000
```

## 7. Cookie Forge Deployment

Historical upstream configuration:

```text
Forward Hostname: cookie-forge-ctf
Forward Port:     8080
Scheme:           http
```

Verify:

```bash
docker exec nginx_proxy \
  curl -I http://cookie-forge-ctf:8080
```

A successful HTTP response confirms that the upstream is reachable. The application may return different status codes depending on its routes and authentication requirements.

## 8. Challenge Deployment

Historical intended upstream configuration:

```text
Forward Hostname: challenge-app
Forward Port:     30003
Scheme:           http
```

Before using this configuration, verify:

1. The container name is correct.
2. The application listens on port `30003`.
3. The application binds to `0.0.0.0`, not only `127.0.0.1`.
4. The container is connected to `webnet`.

## 9. Deploying an Application

A general deployment workflow:

### Step 1 — Prepare the application

Clone or copy the application source into its deployment directory.

```bash
mkdir -p ~/applications/example-app
cd ~/applications/example-app
```

### Step 2 — Configure environment variables

Create an environment file:

```bash
nano .env
```

Store application configuration and secrets in this file.

Do not commit real `.env` files, passwords, API keys, or tokens to Git.

### Step 3 — Start the application

```bash
docker compose up -d
```

### Step 4 — Verify the container

```bash
docker compose ps
docker compose logs -f
```

### Step 5 — Connect to the shared network

Ensure the application is attached to `webnet`.

```bash
docker network inspect webnet
```

### Step 6 — Configure Nginx Proxy Manager

Create a Proxy Host using:

- Domain name: Your internal DNS hostname
- Scheme: `http`
- Forward hostname: Application container name
- Forward port: Application internal port

Save the configuration and test access through the hostname.

## 10. Updating Applications

To pull updated images and recreate containers:

```bash
docker compose pull
docker compose up -d
```

For applications built locally:

```bash
docker compose up -d --build
```

Check application logs:

```bash
docker compose logs --tail=100
```

Check container status:

```bash
docker compose ps
```

## 11. Troubleshooting

### Application not reachable

Check:

- Is the application container running?
- Is it attached to `webnet`?
- Is the internal port correct?
- Is the application listening on `0.0.0.0`?
- Is Nginx Proxy Manager using the correct container name?

### 502 Bad Gateway

A 502 response commonly indicates that Nginx Proxy Manager cannot obtain a valid response from its upstream.

Test connectivity:

```bash
docker exec nginx_proxy \
  curl -I http://<container_name>:<port>
```

If the command fails, investigate container health, Docker networking, application port, and application logs.

### Container DNS resolution failure

Inspect the network:

```bash
docker network inspect webnet
```

Ensure both Nginx Proxy Manager and the target application are connected to the same network.

### Inspect logs

```bash
docker logs nginx_proxy
docker compose logs --tail=100
```

## 12. Security Recommendations

- Do not publish internal application ports unnecessarily.
- Keep secrets outside version control.
- Use strong application credentials.
- Keep Docker images updated.
- Use HTTPS through Nginx Proxy Manager where appropriate.
- Restrict access to administrative interfaces.
- Back up persistent application data.
- Verify image sources and avoid untrusted container images.

## 13. Summary

The deployment architecture uses independent Docker Compose projects connected through a shared external Docker network.

Nginx Proxy Manager acts as the central reverse proxy, routing internal DNS hostnames to the appropriate application containers and ports.

This approach makes it possible to deploy, update, and maintain multiple applications without exposing every application directly on the host machine.
