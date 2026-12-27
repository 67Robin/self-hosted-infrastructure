# Prerequisites

This guide provides the requirements for deploying a self-hosted infrastructure environment using Docker, Technitium DNS and Nginx Proxy Manager.

The setup supports macOS and Linux hosts running on either ARM64 or x86_64 architectures, provided the required software and container images support the target architecture.

## 1. Infrastructure Overview

The reference architecture uses:

- A host machine running macOS or Linux.
- Docker Engine or Docker Desktop.
- Docker Compose for service orchestration.
- Technitium DNS for internal hostname resolution.
- Nginx Proxy Manager for reverse proxy management.
- A shared Docker network for application communication.
- Optional internal HTTPS using mkcert.

## 2. Hardware Requirements

The following are practical starting recommendations, not strict minimum requirements.

| Component | Recommended |
|---|---|
| CPU | 4 cores or more |
| RAM | 8 GB minimum; 16 GB recommended |
| Storage | 20 GB free space or more |
| Network | Ethernet or reliable Wi-Fi |
| Architecture | ARM64 or x86_64 |

Resource requirements depend on the number and type of applications being hosted.

For systems with limited memory, deploy services gradually and monitor resource usage.

## 3. Supported Operating Systems

### macOS

- macOS on Apple Silicon or Intel hardware.
- Docker Desktop.
- Homebrew for installing supporting utilities.
- Terminal access.

### Linux

Recommended distributions:

- Ubuntu Server
- Debian
- Other distributions supported by Docker Engine.

A Linux installation requires administrative access through `sudo`.

## 4. Required Software

| Software | Purpose |
|---|---|
| Docker | Container runtime |
| Docker Compose | Container orchestration |
| Git | Source code management |
| curl | HTTP connectivity testing |
| OpenSSL | Certificate inspection |
| mkcert | Internal TLS certificate generation |
| Technitium DNS | Internal DNS management |
| Nginx Proxy Manager | Reverse proxy and HTTPS management |

Docker Compose is included with Docker Desktop. On Linux, install the Docker Compose plugin.

Verify the core tools:

```bash
docker --version
docker compose version
git --version
curl --version
openssl version
```

## 5. Network Requirements

The host machine should have a stable connection to the local network.

You should
