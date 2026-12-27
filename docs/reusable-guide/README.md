# Reusable Self-Hosted Infrastructure Guide

This section provides reusable installation, configuration, deployment, and troubleshooting procedures for building a self-hosted infrastructure using Docker, Technitium DNS, and Nginx Proxy Manager.

The guides are designed for developers, system administrators, and DevOps engineers who want to build and manage services within a private network.

## 1. Overview

The infrastructure uses the following components:

| Component | Purpose |
|---|---|
| Docker Engine / Docker Desktop | Container runtime |
| Docker Compose | Application orchestration |
| Technitium DNS | Internal DNS management |
| Nginx Proxy Manager | Reverse proxy and HTTPS termination |
| mkcert | Internal TLS certificate generation |
| Docker Bridge Network | Communication between containers |

Applications run in independent Docker Compose projects and connect through a shared external Docker network.

## 2. Architecture

```text
                       LAN Clients
                            |
                            |
                      Technitium DNS
                            |
                       DNS Resolution
                            |
                            v
                  Nginx Proxy Manager
                      Ports 80 / 443
                            |
                     Reverse Proxy
                            |
                      Docker Network
                         webnet
                            |
             +--------------+--------------+
             |              |              |
          App A           App B           App C
             |              |              |
          Database       Database       Database
```

Technitium DNS resolves internal hostnames to the reverse proxy host's LAN IP.

Nginx Proxy Manager routes incoming requests to the appropriate application containers through the shared Docker network.

## 3. Documentation Roadmap

Follow the guides in the recommended order below.

### Phase 1 — Preparation and Host Installation

Prepare the host system and install the required infrastructure software.

| Guide | Description |
|---|---|
| [Prerequisites](prerequisites.md) | Hardware, software, network and system requirements |
| [macOS Installation](macos-installation.md) | Prepare macOS and install Docker Desktop |
| [Linux Installation](linux-installation.md) | Install Docker Engine and Compose on Linux |

### Phase 2 — Docker Networking and DNS

Configure communication between containers and establish internal hostname resolution.

| Guide | Description |
|---|---|
| [Docker Networking](docker-network.md) | Create and configure the shared Docker network |
| [DNS Configuration](dns-configuration.md) | Configure Technitium DNS and internal hostnames |

### Phase 3 — Reverse Proxy and Application Deployment

Configure the reverse proxy and deploy applications.

| Guide | Description |
|---|---|
| [Reverse Proxy](reverse-proxy.md) | Install and configure Nginx Proxy Manager |
| [Application Deployment](application-deployment.md) | Deploy applications using Docker Compose |

### Phase 4 — HTTPS and Security

Configure secure access to internal applications.

| Guide | Description |
|---|---|
| [SSL and HTTPS](ssl-https.md) | Configure internal HTTPS using mkcert and NPM |

### Phase 5 — Maintenance and Troubleshooting

Maintain the infrastructure and diagnose operational problems.

| Guide | Description |
|---|---|
| [Troubleshooting](troubleshooting.md) | Diagnose Docker, DNS, networking, proxy and application issues |

## 4. Recommended Implementation Workflow

For a new deployment, follow this sequence:

1. Review the infrastructure prerequisites.
2. Prepare the host operating system.
3. Install and verify Docker.
4. Create the shared `webnet` network.
5. Install and configure Technitium DNS.
6. Configure internal DNS records.
7. Deploy Nginx Proxy Manager.
8. Deploy application containers.
9. Connect applications to `webnet`.
10. Configure Proxy Hosts in NPM.
11. Configure internal HTTPS if required.
12. Verify connectivity and application functionality.
13. Establish backup and troubleshooting procedures.

## 5. Example Internal Domain Structure

The following hostname structure is used throughout the reusable examples.

| Service | Example hostname |
|---|---|
| Main application | `app.home.arpa` |
| Monitoring | `monitoring.home.arpa` |
| Dashboard | `dashboard.home.arpa` |
| Documentation | `docs.home.arpa` |

These are illustrative hostnames. Replace them with names appropriate for your environment.

The guides use `home.arpa` for private home-network naming rather than `.local`, which is reserved for Multicast DNS.

Reference: [RFC 8375](https://www.rfc-editor.org/rfc/rfc8375)

## 6. Repository Examples

Reusable configuration examples are maintained in the repository's `examples/` directory.

| Directory | Purpose |
|---|---|
| `examples/nginx-proxy-manager/` | Nginx Proxy Manager Compose configuration |
| `examples/applications/` | Application deployment Compose example |
| `examples/environment/` | Environment variable template |

These examples are starting points. Review and adjust image versions, ports, volume paths, environment variables and security settings before deployment.

Never commit actual credentials, private keys or production environment files.

## 7. Historical Reference Documentation

This repository also contains documentation describing a previously deployed MacBook-based infrastructure.

Those historical implementation notes are maintained separately:

[View MacBook Setup Documentation](../macbook-setup/README.md)

The distinction is important:

- **MacBook Setup:** Records the historical reference environment and its previous configuration.
- **Reusable Guide:** Provides procedures and examples that can be adapted to other macOS and Linux systems.

The historical infrastructure has since been cleared. Not every procedure in the reusable guide has been independently re-tested on a fresh installation.

## 8. Important Security Considerations

Before using these procedures in a production environment:

- Protect all credentials and private keys.
- Use strong, unique passwords.
- Keep Docker images and host software updated.
- Avoid unnecessary host port exposure.
- Restrict access to administration interfaces.
- Use persistent storage for application data.
- Maintain tested backups.
- Configure HTTPS where appropriate.
- Review firewall rules and Docker network exposure.
- Verify all configuration examples against the actual application requirements.

## 9. Project Goals

This documentation aims to:

- Provide a practical self-hosted infrastructure reference.
- Demonstrate Docker and Linux administration workflows.
- Explain DNS and reverse proxy architecture.
- Encourage reusable and maintainable infrastructure configuration.
- Help developers deploy multiple applications on a shared host.
- Document operational practices and troubleshooting techniques.

---

**End of Reusable Self-Hosted Infrastructure Guide**
