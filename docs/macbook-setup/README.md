# MacBook Self-Hosted Infrastructure Setup

This guide documents the process of setting up a self-hosted infrastructure environment on an Apple Silicon MacBook using Docker Desktop, Technitium DNS and Nginx Proxy Manager.

The setup is designed for hosting multiple applications on a local network through a centralized reverse proxy.

> **Important:** This documentation describes a previously deployed reference environment. The original infrastructure has since been cleared. Some configurations are historical, while the installation procedures are provided as reusable guidance.

## Architecture Overview

The infrastructure consists of:

- **macOS:** Host operating system.
- **Technitium DNS:** Internal DNS resolution.
- **Docker Desktop:** Container runtime.
- **Docker Compose:** Application and service orchestration.
- **Nginx Proxy Manager:** Reverse proxy and HTTPS management.
- **mkcert:** Local certificate authority and internal TLS certificates.
- **External Docker network:** Shared communication between containers.

See the [Infrastructure Architecture](../01-architecture.md) document for the overall design.

## Setup Documentation

Follow these guides in order when recreating the environment.

| Step | Documentation | Description |
|---|---|---|
| 1 | [Host Environment](host-environment.md) | Reference hardware, macOS and environment details |
| 2 | [Technitium DNS](technitium-dns.md) | Internal DNS configuration |
| 3 | [Docker Setup](docker-setup.md) | Docker Desktop installation and networking |
| 4 | [Nginx Proxy Manager](nginx-proxy-manager.md) | Reverse proxy installation and configuration |
| 5 | [Application Deployment](application-deployment.md) | Deploy applications behind the reverse proxy |
| 6 | [SSL/HTTPS](ssl-https.md) | Configure internal HTTPS using mkcert |
| 7 | [Troubleshooting](troubleshooting.md) | Diagnose common infrastructure problems |

## Deployment Flow

```text
macOS Host
    |
    +---- Technitium DNS
    |
    +---- Docker Desktop
              |
              +---- webnet
                      |
                      +---- Nginx Proxy Manager
                      |
                      +---- Application 1
                      |
                      +---- Application 2
                      |
                      +---- Application 3
```

## Important Configuration Notes

### Network

The reference setup uses a shared external Docker network:

```text
webnet
```

Create it before deploying services:

```bash
docker network create webnet
```

### DNS

The historical environment used:

```text
home.necrosand.local
```

For new deployments, this guide recommends using the `home.arpa` namespace instead.

### Reverse Proxy

Nginx Proxy Manager handles incoming HTTP and HTTPS traffic and forwards requests to application containers using their Docker network names and internal ports.

### Security

- Keep environment files and credentials out of Git.
- Never publish private keys or CA private keys.
- Restrict administrative dashboard access.
- Use persistent storage for important application data.
- Keep containers and host software updated.

## Related Documentation

- [Overall Infrastructure Architecture](../01-architecture.md)
- [Reusable Installation Guide](../reusable-guide/README.md)
- [Repository Main README](../../README.md)

## Project Objective

This documentation demonstrates a practical self-hosted infrastructure approach using containerization, DNS management, reverse proxying, internal networking and TLS.

It also provides a foundation for recreating the environment on other macOS and Linux systems.
