
# Infrastructure Architecture

## 1. Overview

This project implements a centralized self-hosted application hosting environment using Docker, Technitium DNS and Nginx Proxy Manager.

The infrastructure is designed to host multiple independent applications on a local network while providing centralized DNS resolution and reverse proxy management.

## 2. Architecture Diagram

```mermaid
flowchart TB
    CLIENT["LAN Clients<br/>Browsers and Devices"]

    DNS["Technitium DNS<br/>Native macOS Host"]

    HOST["MacBook Air M1<br/>macOS Host"]

    DOCKER["Docker Desktop"]

    NPM["Nginx Proxy Manager<br/>Ports 80, 443, 81"]

    NETWORK["Shared Docker Network<br/>webnet"]

    APP1["NECROSAND<br/>Internal Nginx: 20000"]
    APP2["Anubis<br/>Application: 3000"]
    APP3["Cookie Forge<br/>Application: 8080"]
    APP4["Challenge<br/>Application: 30003"]

    CLIENT -->|"DNS query"| DNS
    DNS -->|"Resolves hostname to LAN IP"| CLIENT
    CLIENT -->|"HTTP / HTTPS request"| NPM

    HOST --> DOCKER
    DOCKER --> NPM
    NPM --> NETWORK

    NETWORK --> APP1
    NETWORK --> APP2
    NETWORK --> APP3
    NETWORK --> APP4
```

## 3. Architecture Components

### 3.1 Host Machine

The current infrastructure runs on a MacBook Air M1.

Responsibilities:

- Hosts Docker Desktop.
- Runs Technitium DNS natively on macOS.
- Hosts Nginx Proxy Manager and application containers.
- Provides LAN connectivity to internal applications.

Current example LAN address:

`172.16.1.111`

This address may change unless a DHCP reservation is configured.

### 3.2 DNS Server

Technitium DNS provides internal DNS resolution.

Internal hostnames resolve to the MacBook's LAN IP address.

Example:

`home.necrosand.local`

DNS resolution allows LAN devices to access applications through readable hostnames instead of IP addresses and port numbers.

### 3.3 Docker Environment

Docker Desktop manages the containerized services.

Nginx Proxy Manager and application containers communicate through an external Docker network named:

`webnet`

Each application can run as an independent Docker Compose project.

### 3.4 Reverse Proxy

Nginx Proxy Manager acts as the centralized reverse proxy.

It receives incoming HTTP and HTTPS requests and forwards them to the appropriate application container.

Management interface:

`http://172.16.1.111:81`

The application-facing ports are not individually published to the host.

### 3.5 Application Containers

Applications connect to the shared `webnet` network.

Current application examples:

| Application | Container | Internal Port |
|---|---|---:|
| NECROSAND | necrosand-proxy | 20000 |
| Anubis | anubis-app | 3000 |
| Cookie Forge | cookie-forge-ctf | 8080 |
| Challenge | challenge-app | 30003 |

These are the intended internal routing targets. Confirm each application's active container name and listening port before using the example in a deployment.

## 4. Request Flow

When a user accesses an internal application:

1. The client requests DNS resolution for the application hostname.
2. Technitium DNS returns the MacBook's LAN IP address.
3. The client connects to the host using HTTP or HTTPS.
4. Nginx Proxy Manager receives the request.
5. Nginx Proxy Manager identifies the configured hostname.
6. The reverse proxy forwards the request to the appropriate container over `webnet`.
7. The application processes the request and returns its response through the reverse proxy.

## 5. Network Design

The infrastructure uses a shared external Docker bridge network.

Network name:

`webnet`

Benefits:

- Container-to-container communication.
- Independent application deployments.
- Centralized reverse proxy routing.
- No need to publish every application port to the host.

## 6. DNS Namespace

The current MacBook configuration uses:

`home.necrosand.local`

The reusable installation guide recommends `home.arpa` for new private home-network deployments.

## 7. HTTPS

HTTPS is intended to terminate at Nginx Proxy Manager.

A private certificate authority can be used for internal hostnames.

The client devices must trust the corresponding CA certificate.

The CA private key must never be committed to this repository.

## 8. Security Considerations

- Keep the Nginx Proxy Manager administration interface restricted to trusted LAN users.
- Avoid publishing application ports directly unless required.
- Use strong application credentials.
- Protect database files and persistent configuration.
- Never commit private keys or production environment files.
- Keep the host operating system and Docker images updated.
