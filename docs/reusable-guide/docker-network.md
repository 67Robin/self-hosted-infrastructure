# Docker Network Configuration

This guide explains how to configure Docker networking for a self-hosted infrastructure environment.

The architecture uses a shared external bridge network named `webnet`. Nginx Proxy Manager and application containers connect to this network to communicate using Docker DNS and container names.

## 1. Docker Network Architecture

The reference architecture uses a user-defined bridge network.

```text
                 Host Machine
                      |
                Docker Engine
                      |
                webnet (bridge)
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
         NPM       App One      App Two
          |
          +------ App Three
```

Containers connected to the same user-defined bridge network can communicate with one another using container names or network aliases.

## 2. Docker Network Types

Common Docker network drivers include:

| Driver | Purpose |
|---|---|
| bridge | Communication between containers on one Docker host |
| host | Container shares the host network namespace |
| none | Disables normal container networking |
| overlay | Connects containers across Docker hosts in supported configurations |
| macvlan | Gives containers a presence on the physical network |

This project uses the `bridge` driver for its shared application network.

## 3. Create the Shared Network

Create the external network:

```bash
docker network create webnet
```

Inspect available networks:

```bash
docker network ls
```

Inspect the network configuration:

```bash
docker network inspect webnet
```

The network should use the bridge driver.

If `webnet` already exists, inspect and reuse it rather than creating another network.

## 4. Connect Containers to the Network

In Docker Compose, declare the external network:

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

The external network must exist before starting the Compose project.

Start the service:

```bash
docker compose up -d
```

## 5. Attach an Application to webnet

Example application configuration:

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

Both the application and Nginx Proxy Manager must be connected to `webnet`.

## 6. Container-to-Container Communication

Docker provides DNS resolution for containers on user-defined networks.

For example, Nginx Proxy Manager can access an application using:

```text
http://example-app:8080
```

The hostname is the container name or a configured network alias.

The destination port is the application's internal listening port, not necessarily a published host port.

## 7. Understanding expose vs ports

These two Compose options serve different purposes.

### expose

```yaml
expose:
  - "8080"
```

Documents the container port intended for communication between containers. It does not publish the port on the host.

### ports

```yaml
ports:
  - "8080:8080"
```

Publishes the container port on the host.

For applications accessed only through Nginx Proxy Manager, prefer internal network communication and avoid unnecessary host port publishing.

Nginx Proxy Manager itself needs published host ports for incoming HTTP, HTTPS and dashboard access.

## 8. Verify Network Membership

List Docker networks:

```bash
docker network ls
```

Inspect the shared network:

```bash
docker network inspect webnet
```

Check a container's network configuration:

```bash
docker inspect nginx_proxy
docker inspect example-app
```

Confirm that both containers appear as members of `webnet`.

## 9. Test Connectivity

Test an application from Nginx Proxy Manager:

```bash
docker exec nginx_proxy \
  curl -I http://example-app:8080
```

If curl is unavailable inside the NPM container, run a temporary diagnostic container:

```bash
docker run --rm \
  --network webnet \
  curlimages/curl:latest \
  -I http://example-app:8080
```

A successful HTTP response confirms that the upstream is reachable. The exact response code depends on the application.

## 10. Connect an Existing Container

An existing running container can be attached to the network:

```bash
docker network connect webnet example-app
```

Verify:

```bash
docker network inspect webnet
```

To disconnect it:

```bash
docker network disconnect webnet example-app
```

For long-term deployments, declare network membership in Compose so it remains part of the desired configuration.

## 11. Network Aliases

A service can use an explicit network alias:

```yaml
services:
  example-app:
    image: your-image:latest

    networks:
      webnet:
        aliases:
          - application-service

networks:
  webnet:
    external: true
```

Other containers on the network can resolve:

```text
application-service
```

Use aliases when a stable internal name is useful independently of the container name.

## 12. Multiple Compose Projects

Docker Compose projects can independently join the same external network.

Example:

```text
~/self-hosted/
├── nginx-proxy-manager/
│   └── compose.yaml
├── application-one/
│   └── compose.yaml
└── application-two/
    └── compose.yaml
```

Each Compose project declares:

```yaml
networks:
  webnet:
    external: true
```

This allows independently managed applications to communicate with the central reverse proxy.

## 13. Troubleshooting

### Container name cannot be resolved

Check:

```bash
docker network inspect webnet
```

Ensure both containers are connected to the same network and the correct hostname is being used.

### Connection refused

Possible causes:

- Application is not running.
- Incorrect internal port.
- Application listens only on `127.0.0.1`.
- Application has not completed startup.

Check logs:

```bash
docker logs example-app
```

### Network not found

Create the external network:

```bash
docker network create webnet
```

Then restart the Compose project:

```bash
docker compose up -d
```

### Nginx Proxy Manager returns 502

Test the upstream directly from the NPM container:

```bash
docker exec nginx_proxy \
  curl -I http://example-app:8080
```

Check network membership, application health and the configured upstream port.

## 14. Security Recommendations

- Avoid publishing application ports unless necessary.
- Keep administrative interfaces restricted to trusted networks.
- Use separate networks for applications that should not communicate with each other.
- Do not expose the Docker API without appropriate protection.
- Use trusted container images.
- Monitor container network access.
- Keep Docker and container images updated.

A shared network provides connectivity, not application-level isolation. Containers on `webnet` may be able to communicate with one another, so use additional networks and access controls where needed.

## 15. Summary

A shared user-defined bridge network provides a straightforward way to connect Nginx Proxy Manager with independently deployed application containers.

Using `webnet` allows the reverse proxy to reach applications through Docker DNS without requiring every application port to be published on the host.
