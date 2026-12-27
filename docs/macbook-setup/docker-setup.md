
# Docker Desktop and Networking

## 1. Overview

Docker Desktop was used as the container platform for the self-hosted infrastructure.

It provided the environment required to run Nginx Proxy Manager and multiple independent application containers on the MacBook Air M1.

Applications were deployed using Docker Compose and connected through a shared external Docker network.

## 2. Docker Environment

The reference environment used:

| Component | Specification |
|---|---|
| Host | MacBook Air M1 |
| Architecture | ARM64 |
| Container platform | Docker Desktop |
| Docker CLI | 29.10.1 |
| Docker Compose | 5.8.1 |
| Docker runtime architecture | aarch64 |

Versions describe the environment when it was documented and may differ in future installations.

## 3. Docker Desktop Installation

For a new macOS installation:

1. Download Docker Desktop from the official Docker website.
2. Select the Apple Silicon version for M1, M2, M3 or later Apple Silicon Macs.
3. Install Docker Desktop.
4. Start Docker Desktop.
5. Wait until the Docker Engine is running.
6. Verify the installation from Terminal.

Official download:

https://www.docker.com/products/docker-desktop/

Verify Docker:

```bash
docker --version
docker compose version
docker info
```

If Docker commands cannot connect to the Docker daemon, start Docker Desktop and wait for the engine to become ready.

## 4. Docker Architecture

Docker Desktop runs Linux containers through its managed Linux environment on macOS.

The infrastructure uses Docker networking to allow containers to communicate with one another.

Nginx Proxy Manager and application containers share a user-defined bridge network named:

`webnet`

## 5. Create the Shared Network

Create the network:

```bash
docker network create webnet
```

Verify:

```bash
docker network ls
```

Inspect:

```bash
docker network inspect webnet
```

The network is created once and reused by independent Docker Compose projects.

If it already exists, do not create another network with the same name.

## 6. Connect Docker Compose Projects

Each application is maintained as an independent Compose project.

To connect an application to the shared network, declare the network as external.

Example:

```yaml
services:
  app:
    build: .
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

The application must actually listen on port 8080 inside the container.

The `expose` declaration does not publish the port to the host or start a listening service.

## 7. Container Communication

Containers connected to the same user-defined bridge network can communicate using their Docker network names or configured container names.

For example:

```text
Nginx Proxy Manager
        |
        v
example-app:8080
```

The reverse proxy forwards requests to the application using its internal container port.

Individual application ports do not need to be published to the MacBook host when access is provided through Nginx Proxy Manager.

## 8. Network Inspection

List networks:

```bash
docker network ls
```

Inspect the shared network:

```bash
docker network inspect webnet
```

List running containers:

```bash
docker ps
```

Inspect a container:

```bash
docker inspect example-app
```

View container logs:

```bash
docker logs example-app
```

## 9. Test Container Connectivity

From the Nginx Proxy Manager container, test connectivity to an application:

```bash
docker exec nginx_proxy \
  curl -I http://example-app:8080
```

Replace the container name and port with the actual application configuration.

A successful HTTP response indicates that the reverse proxy container can reach the application.

If curl is unavailable inside the proxy container, use another temporary diagnostic container attached to `webnet`.

## 10. Application Port Exposure

Use the following distinction:

| Configuration | Purpose |
|---|---|
| `ports` | Publishes a container port to the host |
| `expose` | Documents an internal container port |
| `networks` | Connects containers to Docker networks |

For this architecture, application services generally use `expose` rather than publishing their ports directly.

Nginx Proxy Manager publishes the required host-facing HTTP, HTTPS and administration ports.

## 11. ARM64 Compatibility

The reference host uses Apple Silicon.

Prefer images that support ARM64 or multi-platform manifests.

Check image architecture:

```bash
docker image inspect IMAGE_NAME \
  --format '{{.Architecture}}'
```

Some images may run using emulation when an ARM64 image is unavailable. This can introduce performance and compatibility considerations.

## 12. Resource Management

The reference MacBook has 8 GB of physical memory.

Docker Desktop resource allocation should be considered when running several containers.

Recommended practices:

- Avoid unnecessary containers.
- Monitor CPU and memory usage.
- Use lightweight images.
- Configure appropriate resource limits.
- Avoid running multiple resource-intensive workloads concurrently.

## 13. Troubleshooting

### Docker daemon unavailable

Start Docker Desktop and wait for the engine to become ready.

Check:

```bash
docker info
```

### Network not found

Check:

```bash
docker network ls
```

If the external network does not exist:

```bash
docker network create webnet
```

### Container cannot reach another container

Check:

- Both containers are running.
- Both containers are connected to `webnet`.
- The destination container name is correct.
- The destination application listens on the expected internal port.
- The application binds to `0.0.0.0` inside the container.

### Port conflicts

Check published ports:

```bash
docker ps
```

Ensure that no other service is already using the required host port.

## 14. Security Considerations

- Avoid publishing application ports unnecessarily.
- Use trusted container images.
- Keep Docker Desktop and images updated.
- Do not store production credentials in Compose files.
- Use environment variables or an appropriate secrets-management solution.
- Restrict access to the Docker daemon and administration interfaces.

