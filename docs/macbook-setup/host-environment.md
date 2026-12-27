
# MacBook Host Environment

## 1. Overview

This document describes the host environment used for the self-hosted Docker infrastructure reference implementation.

The original environment was built on an Apple Silicon MacBook Air running macOS.

The MacBook acted as the central host for containerized applications, internal DNS services and reverse proxy infrastructure.

**Documentation note:** This describes the reference environment previously deployed and tested. The infrastructure has since been cleared from the host. The reusable installation guides explain how to recreate it.

## 2. Hardware Specifications

| Component | Specification |
|---|---|
| Machine | MacBook Air |
| Processor | Apple M1 |
| CPU cores | 8 |
| Memory | 8 GB |
| Architecture | ARM64 |

## 3. Operating System

| Component | Version |
|---|---|
| Operating System | macOS |
| Version | 27.3 |
| Build | 26C62 |

## 4. Container Environment

Docker Desktop was used to manage the containerized infrastructure.

| Component | Version |
|---|---|
| Docker Engine CLI | 29.10.1 |
| Docker Compose | 5.8.1 |
| Runtime architecture | aarch64 |
| Docker runtime CPUs | 4 |
| Docker runtime memory | Approximately 2.84 GiB |

The Docker runtime resource allocation is separate from the MacBook's physical hardware specifications.

## 5. Network Configuration

The MacBook was used as the central host on the local network.

The LAN IP address is assigned dynamically by the network and may change.

For a stable deployment, configure a DHCP reservation on the router.

To discover the current IP address on macOS:

```bash
ipconfig getifaddr en0
```

Replace `en0` with the appropriate network interface if necessary.

## 6. Infrastructure Responsibilities

The host environment was responsible for:

- Running Docker Desktop.
- Hosting Nginx Proxy Manager.
- Providing container networking through a shared Docker network.
- Running Technitium DNS natively on macOS.
- Providing access to internal applications over the LAN.
- Managing independent Docker Compose projects.

## 7. Resource Considerations

The reference machine has 8 GB of physical memory.

When operating multiple containers and local development tools, resource consumption should be monitored.

Recommended practices:

- Avoid running unnecessary containers.
- Configure Docker Desktop resource allocation appropriately.
- Monitor memory and CPU usage.
- Use lightweight container images where possible.
- Avoid excessive concurrent workloads.

## 8. Useful Diagnostic Commands

Display macOS version:

```bash
sw_vers
```

Display hardware information:

```bash
system_profiler SPHardwareDataType
```

Display processor architecture:

```bash
uname -m
```

Display Docker version:

```bash
docker --version
```

Display Docker Compose version:

```bash
docker compose version
```

Display Docker runtime information:

```bash
docker info
```

Display LAN IP:

```bash
ipconfig getifaddr en0
```

## 9. Recreating the Environment

Refer to the reusable installation guide for instructions to recreate this infrastructure on a clean macOS or Linux machine.

- [macOS Installation](../reusable-guide/macos-installation.md)
- [Linux Installation](../reusable-guide/linux-installation.md)
- [Prerequisites](../reusable-guide/prerequisites.md)

