# Self-Hosted Infrastructure

An ongoing self-hosted infrastructure project focused on designing, deploying, managing, and documenting a centralized environment for containerized applications.

Built around Docker, Technitium DNS, and Nginx Proxy Manager, this project brings together container networking, internal DNS resolution, reverse proxy management, application deployment, and infrastructure security.

The repository includes practical deployment documentation, reusable Docker Compose configurations, and installation guides for macOS and Linux.

## Overview

The goal of this project is to build and maintain a centralized environment for hosting and managing multiple containerized applications on a local network.

Instead of exposing individual application ports, services communicate through a shared Docker network and are accessed through a centralized reverse proxy.

The infrastructure is designed around modular deployment, reusable configurations, and centralized service management.

### Key Features

- Centralized internal DNS using Technitium DNS.
- Docker-based application hosting.
- Nginx Proxy Manager for reverse proxy management.
- Shared Docker bridge network for application communication.
- Independent Docker Compose projects for applications.
- Internal HTTPS architecture using a private certificate authority.
- Reusable macOS and Linux installation procedures.
- Infrastructure troubleshooting and operational documentation.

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
                      /      |      \
                     /       |       \
                    v        v        v
                 App 1     App 2    App 3
                    \        |       /
                     \       |      /
                      Shared Docker
                         Network
                          webnet
```

Technitium DNS resolves internal hostnames to the host machine's LAN IP address.

Nginx Proxy Manager receives HTTP/HTTPS requests and forwards them to the appropriate application containers through the shared Docker network.

## Technology Stack

| Component | Technology |
|---|---|
| Reference host | MacBook Air M1 |
| Host operating system | macOS |
| Container platform | Docker Desktop |
| DNS server | Technitium DNS |
| Reverse proxy | Nginx Proxy Manager |
| Container networking | Docker Bridge Network |
| Application deployment | Docker Compose |
| Internal HTTPS approach | mkcert / Private CA |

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

### 1. Infrastructure Reference Documentation

Documentation covering the original MacBook-based infrastructure setup, including its host environment, services, networking, and deployment configuration.

- [MacBook Setup](docs/macbook-setup/README.md)
- [Host Environment](docs/macbook-setup/host-environment.md)
- [Technitium DNS](docs/macbook-setup/technitium-dns.md)
- [Docker Setup](docs/macbook-setup/docker-setup.md)
- [Nginx Proxy Manager](docs/macbook-setup/nginx-proxy-manager.md)
- [Application Deployment](docs/macbook-setup/application-deployment.md)
- [SSL and HTTPS](docs/macbook-setup/ssl-https.md)
- [Troubleshooting](docs/macbook-setup/troubleshooting.md)

### 2. Reusable Infrastructure Guide

Step-by-step procedures for building a similar infrastructure environment on macOS or Linux.

- [Reusable Guide Overview](docs/reusable-guide/README.md)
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

Applications are designed to run as independent Docker Compose projects and connect to a shared external Docker network named `webnet`.

This allows Nginx Proxy Manager to communicate with application containers using their Docker service names and internal ports, without unnecessarily exposing application ports directly to the host.

Example configuration:

- [Nginx Proxy Manager Compose](examples/nginx-proxy-manager/docker-compose.yml)
- [Application Compose Template](examples/applications/docker-compose.example.yml)
- [Environment Variable Template](examples/environment/.env.example)

## Network and DNS

The original infrastructure used an internal DNS configuration with the hostname:

`home.necrosand.local`

For new deployments, the reusable guide recommends `home.arpa` as the private home-network namespace.

DNS records point internal service hostnames to the host machine's LAN IP, while Nginx Proxy Manager routes requests to the appropriate application containers.

## Security Considerations

- Never commit real `.env` files, credentials, or API keys.
- Protect private keys and certificate authority private keys.
- Use strong, unique application secrets.
- Restrict access to the Nginx Proxy Manager administration interface.
- Keep Docker images and host software updated.
- Avoid exposing internal application ports unnecessarily.
- Use HTTPS where appropriate and ensure clients trust the internal certificate authority.

## Project Goals

- Build and maintain a centralized self-hosted application environment.
- Improve infrastructure automation and deployment workflows.
- Develop practical experience with Docker and container networking.
- Understand DNS resolution and reverse proxy architecture.
- Implement secure internal communication.
- Create reproducible infrastructure configurations and documentation.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.