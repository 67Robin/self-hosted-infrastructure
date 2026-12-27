# Self-Hosted Infrastructure

An ongoing self-hosted infrastructure project focused on building, managing, and documenting a centralized environment for containerized applications.

Built around Docker, Technitium DNS, and Nginx Proxy Manager, the project explores container networking, internal DNS resolution, reverse proxy management, application deployment, and secure infrastructure practices.

The repository includes practical deployment documentation, reusable configuration examples, and installation guides for macOS and Linux.

## Overview

The objective of this project is to build a centralized environment for hosting and managing multiple containerized applications on a local network.

Instead of exposing individual application ports, applications communicate through a shared Docker network and are accessed through a centralized reverse proxy.

### Key Features

- Centralized internal DNS using Technitium DNS.
- Docker-based application hosting.
- Nginx Proxy Manager for reverse proxy management.
- Shared Docker bridge network for application communication.
- Internal HTTPS using a private certificate authority.
- Independent Docker Compose projects for applications.
- Reusable macOS and Linux installation documentation.

## Architecture

```text
                  LAN CLIENTS
                       |
                       v
                Technitium DNS
                 (Internal DNS)
                       |
                       v
                 MacBook Host
                       |
                 Docker Desktop
                       |
                Nginx Proxy Manager
                  /     |      \
                 /      |       \
                v       v        v
             App 1    App 2    App 3
                 \      |       /
                  \     |      /
                   Shared Docker
                    Network
                     webnet
```

Technitium DNS resolves internal hostnames to the host machine's LAN IP address. Nginx Proxy Manager receives HTTP/HTTPS requests and forwards them to the appropriate application containers.

## Technology Stack

| Component | Technology |
|---|---|
| Host machine | MacBook Air M1 |
| Host operating system | macOS |
| Container platform | Docker Desktop |
| DNS server | Technitium DNS |
| Reverse proxy | Nginx Proxy Manager |
| Container networking | Docker Bridge Network |
| Application deployment | Docker Compose |
| Internal HTTPS | mkcert / Private CA |

## Repository Structure

```text
self-hosted-infrastructure/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── 01-architecture.md
│   ├── macbook-setup/
│   └── reusable-guide/
├── examples/
│   ├── nginx-proxy-manager/
│   ├── applications/
│   └── environment/
├── diagrams/
└── screenshots/
```

## Documentation

### 1. Actual MacBook Infrastructure

Documentation of the infrastructure running on my MacBook Air M1.

- [MacBook Setup](docs/macbook-setup/README.md)
- [Host Environment](docs/macbook-setup/host-environment.md)
- [Technitium DNS](docs/macbook-setup/technitium-dns.md)
- [Docker Setup](docs/macbook-setup/docker-setup.md)
- [Nginx Proxy Manager](docs/macbook-setup/nginx-proxy-manager.md)
- [Application Deployment](docs/macbook-setup/application-deployment.md)
- [SSL and HTTPS](docs/macbook-setup/ssl-https.md)
- [Troubleshooting](docs/macbook-setup/troubleshooting.md)

### 2. Reusable Installation Guide

Step-by-step instructions for building a similar environment on another machine.

- [Prerequisites](docs/reusable-guide/prerequisites.md)
- [macOS Installation](docs/reusable-guide/macos-installation.md)
- [Linux Installation](docs/reusable-guide/linux-installation.md)
- [Docker Network](docs/reusable-guide/docker-network.md)
- [DNS Configuration](docs/reusable-guide/dns-configuration.md)
- [Reverse Proxy](docs/reusable-guide/reverse-proxy.md)
- [Application Deployment](docs/reusable-guide/application-deployment.md)
- [SSL and HTTPS](docs/reusable-guide/ssl-https.md)
- [Troubleshooting](docs/reusable-guide/troubleshooting.md)

## Application Deployment

Applications run as independent Docker Compose projects and connect to a shared external Docker network named `webnet`.

This allows Nginx Proxy Manager to communicate with application containers without exposing every application's port directly to the host.

See the [application deployment example](examples/applications/docker-compose.example.yml).

## Network and DNS

The current MacBook setup uses an internal DNS configuration with the hostname:

`home.necrosand.local`

The reusable installation guide uses `home.arpa` as its recommended private home-network namespace.

## Security Considerations

- Do not commit real `.env` files or credentials.
- Never publish private keys or certificate authority private keys.
- Use strong application secrets.
- Restrict access to the Nginx Proxy Manager administration interface.
- Keep Docker images and host software updated.
- Avoid exposing internal application ports unnecessarily.

## Project Goals

- Build and maintain a centralized self-hosted application environment.
- Improve practical knowledge of Docker and container networking.
- Understand DNS resolution and reverse proxy architecture.
- Implement secure internal HTTPS.
- Create reproducible infrastructure documentation.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.