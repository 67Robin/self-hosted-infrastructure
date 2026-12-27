# Self-Hosted Docker Infrastructure

A self-hosted infrastructure project built using Docker, Technitium DNS, and Nginx Proxy Manager.

This repository documents infrastructure I previously deployed and tested on a MacBook Air M1, alongside reusable installation guides and configuration examples for developers who want to build a similar environment on macOS or Linux.

The original environment has since been cleared. Historical deployment details are documented separately from reusable procedures that can be followed to reproduce the setup.

## Overview

The objective of this project is to design and build a centralized environment for hosting and managing multiple containerized applications on a local network.

Instead of exposing individual application ports, applications communicate through a shared Docker network and are accessed through a centralized reverse proxy.

The infrastructure is designed around modular deployment, centralized service management, and reusable configurations.

### Key Features

- Centralized internal DNS using Technitium DNS.
- Docker-based application hosting.
- Nginx Proxy Manager for reverse proxy management.
- Shared Docker bridge network for application communication.
- Independent Docker Compose projects for applications.
- Internal HTTPS architecture using a private certificate authority.
- Reusable macOS and Linux installation guides.
- Infrastructure troubleshooting and operational documentation.

## Architecture

```text
                       LAN CLIENTS
                            |
                 DNS Query  |  DNS Response
                            |
                            v
                     Technitium DNS
                      (Internal DNS)
                            |
                  Resolves hostname
                  to host LAN IP
                            |
                            v
                       LAN CLIENT
                            |
                     HTTP / HTTPS
                            |
                            v
                       MacBook Host
                            |
                    Docker Desktop
                            |
                    Nginx Proxy Manager
                            |
                     Shared Docker
                       Network
                        webnet
                    /      |      \
                   /       |       \
                  v        v        v
               App 1     App 2    App 3
```

Technitium DNS resolves internal hostnames to the host machine's LAN IP address.

Clients then connect to Nginx Proxy Manager through HTTP or HTTPS. NPM forwards requests to the appropriate application containers through the shared Docker network.

This architecture allows multiple applications to use individual internal hostnames without unnecessarily exposing application ports directly to the LAN.

## Technology Stack

| Component | Technology |
|---|---|
| Reference host | MacBook Air M1 |
| Host operating system | macOS |
| Container platform | Docker Desktop |
| Container orchestration | Docker Compose |
| DNS server | Technitium DNS |
| Reverse proxy | Nginx Proxy Manager |
| Container networking | Docker Bridge Network |
| Internal HTTPS approach | mkcert / Private CA |
| Version control | Git and GitHub |

## Repository Structure

```text
self-hosted-infrastructure/
├── README.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── 01-architecture.md
│   │
│   ├── macbook-setup/
│   │   ├── README.md
│   │   ├── host-environment.md
│   │   ├── technitium-dns.md
│   │   ├── docker-setup.md
│   │   ├── nginx-proxy-manager.md
│   │   ├── application-deployment.md
│   │   ├── ssl-https.md
│   │   └── troubleshooting.md
│   │
│   └── reusable-guide/
│       ├── README.md
│       ├── prerequisites.md
│       ├── macos-installation.md
│       ├── linux-installation.md
│       ├── docker-network.md
│       ├── dns-configuration.md
│       ├── reverse-proxy.md
│       ├── application-deployment.md
│       ├── ssl-https.md
│       └── troubleshooting.md
│
├── examples/
│   ├── nginx-proxy-manager/
│   │   └── docker-compose.yml
│   ├── applications/
│   │   └── docker-compose.example.yml
│   └── environment/
│       └── .env.example
│
├── diagrams/
└── screenshots/
```

## Documentation

The documentation is divided into two sections: historical infrastructure reference documentation and reusable installation guides.

### 1. MacBook Infrastructure Reference

Documents the original infrastructure deployment on my MacBook Air M1, including host configuration, Docker networking, DNS, reverse proxy setup, and application deployment.

- [MacBook Setup Overview](docs/macbook-setup/README.md)
- [Host Environment](docs/macbook-setup/host-environment.md)
- [Technitium DNS Configuration](docs/macbook-setup/technitium-dns.md)
- [Docker Setup](docs/macbook-setup/docker-setup.md)
- [Nginx Proxy Manager](docs/macbook-setup/nginx-proxy-manager.md)
- [Application Deployment](docs/macbook-setup/application-deployment.md)
- [SSL and HTTPS](docs/macbook-setup/ssl-https.md)
- [Troubleshooting](docs/macbook-setup/troubleshooting.md)

### 2. Reusable Infrastructure Guide

Step-by-step instructions for building a similar self-hosted infrastructure environment on macOS or Linux.

- [Reusable Guide Overview](docs/reusable-guide/README.md)
- [Prerequisites](docs/reusable-guide/prerequisites.md)
- [macOS Installation](docs/reusable-guide/macos-installation.md)
- [Linux Installation](docs/reusable-guide/linux-installation.md)
- [Docker Network Configuration](docs/reusable-guide/docker-network.md)
- [DNS Configuration](docs/reusable-guide/dns-configuration.md)
- [Reverse Proxy Configuration](docs/reusable-guide/reverse-proxy.md)
- [Application Deployment](docs/reusable-guide/application-deployment.md)
- [SSL and HTTPS](docs/reusable-guide/ssl-https.md)
- [Troubleshooting](docs/reusable-guide/troubleshooting.md)

### 3. Architecture Diagrams

Visual documentation of the infrastructure architecture, Docker networking, and application request flow.

- [Architecture Diagrams Overview](docs/architecture-diagrams.md)
- [Infrastructure Architecture](diagrams/infrastructure-architecture.mmd)
- [Docker Network Architecture](diagrams/docker-network-architecture.mmd)
- [Application Request Flow](diagrams/request-flow.mmd)

## Quick Start

The following steps prepare the basic Nginx Proxy Manager environment using the provided Docker Compose configuration.

### Prerequisites

- Docker Desktop or Docker Engine installed.
- Docker Compose available.
- A working network configuration.
- Sufficient permissions to run Docker commands.

### 1. Clone the repository

```bash
git clone https://github.com/67Robin/self-hosted-infrastructure.git

cd self-hosted-infrastructure
```

### 2. Create the shared Docker network

```bash
docker network create webnet
```

### 3. Start Nginx Proxy Manager

```bash
docker compose -f examples/nginx-proxy-manager/docker-compose.yml up -d
```

### 4. Verify the container

```bash
docker ps
```

### 5. Access the administration dashboard

Open the following address on the Docker host:

```text
http://127.0.0.1:81
```

The administration interface is bound to localhost in the supplied example.

**Note:** The application Compose configuration is a template. Replace its placeholder image, configure the required environment variables, and adjust the health-check endpoint before deploying an application.

For complete DNS, networking, reverse proxy, and HTTPS configuration, follow the [Reusable Infrastructure Guide](docs/reusable-guide/README.md).

## Application Deployment

Applications are designed to run as independent Docker Compose projects and connect to a shared external Docker network named `webnet`.

This allows Nginx Proxy Manager to communicate with application containers using their Docker service names and internal ports without unnecessarily exposing application ports directly to the host.

### Configuration Examples

- [Nginx Proxy Manager Compose Configuration](examples/nginx-proxy-manager/docker-compose.yml)
- [Application Compose Template](examples/applications/docker-compose.example.yml)
- [Environment Variable Template](examples/environment/.env.example)

These examples provide a starting point for deploying additional containerized applications.

## Network and DNS

The original infrastructure used an internal DNS configuration with the hostname:

`home.necrosand.local`

For new deployments, this repository recommends `home.arpa` as the private home-network namespace.

The DNS server resolves internal service hostnames to the host machine's LAN IP address, while Nginx Proxy Manager routes incoming requests to the appropriate application containers.

The host's LAN IP address should be configured according to the local network rather than relying on a fixed example address.

## Security Considerations

Security is an important consideration when operating self-hosted infrastructure.

- Never commit real `.env` files, credentials, or API keys.
- Protect private keys and certificate authority private keys.
- Use strong and unique application secrets.
- Restrict access to the Nginx Proxy Manager administration interface.
- Keep Docker images and host software updated.
- Avoid exposing internal application ports unnecessarily.
- Use HTTPS where appropriate.
- Ensure client devices trust the internal certificate authority when using private certificates.
- Back up persistent Docker volumes and application data.

## Project Goals

- Design and maintain a centralized self-hosted application environment.
- Develop practical experience with Docker and container networking.
- Improve infrastructure deployment and service management workflows.
- Understand internal DNS resolution and reverse proxy architecture.
- Implement secure internal communication.
- Create reusable infrastructure configurations.
- Document deployment procedures and troubleshooting workflows.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.