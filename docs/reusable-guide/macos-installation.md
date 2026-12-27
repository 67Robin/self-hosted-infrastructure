# macOS Installation Guide

This guide prepares a macOS machine to host the self-hosted infrastructure using Docker Desktop, Docker Compose and supporting command-line utilities.

Both Apple Silicon and Intel Macs are supported, provided the required software and container images support the host architecture.

## 1. System Requirements

Before starting, ensure that the Mac has:

- A supported macOS version.
- Administrative access.
- A stable LAN connection.
- Sufficient memory and disk space.
- Internet access for downloading software and container images.

Check the system:

```bash
sw_vers
uname -m
```

Architecture output:

- `arm64` — Apple Silicon.
- `x86_64` — Intel.

## 2. Install Homebrew

Homebrew is used to install and manage supporting command-line utilities.

Install Homebrew using the official installation instructions:

https://brew.sh/

Verify:

```bash
brew --version
brew doctor
```

## 3. Install Essential Utilities

Install Git, curl, OpenSSL and other useful tools:

```bash
brew install git curl openssl
```

Install mkcert for optional internal HTTPS:

```bash
brew install mkcert nss
```

Verify:

```bash
git --version
curl --version
openssl version
mkcert -version
```

## 4. Install Docker Desktop

Download Docker Desktop for Mac:

https://www.docker.com/products/docker-desktop/

Select the appropriate installer:

- Apple Silicon for M1, M2, M3 and newer Apple Silicon Macs.
- Intel for supported Intel-based Macs.

Install Docker Desktop and launch it.

Follow the initial setup prompts and wait until the Docker engine is running.

## 5. Verify Docker Installation

Open Terminal and execute:

```bash
docker --version
docker compose version
docker info
```

The Docker daemon must be running before Docker commands that interact with containers will work.

Check the host architecture reported by Docker:

```bash
docker info --format '{{.Architecture}}'
```

## 6. Configure Docker Desktop Resources

Open Docker Desktop settings and review the available resource configuration.

Consider:

- CPU allocation.
- Memory allocation.
- Disk image size.
- Resource usage by running containers.

Allocate resources according to the host's available hardware and expected application workload.

Avoid allocating most of the host's memory to Docker, especially on machines with limited RAM.

## 7. Prepare the Project Directory

Create a directory for infrastructure configuration:

```bash
mkdir -p ~/self-hosted
cd ~/self-hosted
```

A suggested directory structure:

```text
self-hosted/
├── nginx-proxy-manager/
├── applications/
├── certificates/
└── backups/
```

Keep deployment files and persistent application data organized.

Do not store private keys or production secrets in a public Git repository.

## 8. Prepare the Host Network

Identify the Mac's LAN IP address:

```bash
ipconfig getifaddr en0
```

For a more detailed network overview:

```bash
ifconfig
```

The LAN IP is used by other devices to reach the reverse proxy and DNS services.

For a stable environment, configure a DHCP reservation on the router so the Mac retains the same LAN IP.

Do not assume the IP will remain unchanged when switching networks or reconnecting to a router.

## 9. Check Port Availability

The reference deployment uses:

| Port | Service |
|---|---|
| 53 UDP/TCP | Technitium DNS |
| 80 TCP | HTTP |
| 81 TCP | Nginx Proxy Manager dashboard |
| 443 TCP | HTTPS |

Inspect port usage:

```bash
sudo lsof -i -P -n
```

Check individual ports:

```bash
sudo lsof -i :53
sudo lsof -i :80
sudo lsof -i :81
sudo lsof -i :443
```

Resolve conflicts before deploying services.

Technitium DNS in the reference environment ran natively on macOS. Do not start a second DNS service that conflicts with its port 53 listener.

## 10. Test Docker with a Sample Container

Run a test container:

```bash
docker run --rm hello-world
```

A successful execution confirms that Docker can download and run a container.

Check running containers:

```bash
docker ps
```

## 11. Create the Shared Docker Network

Create the external network used by the infrastructure:

```bash
docker network create webnet
```

Verify:

```bash
docker network ls
docker network inspect webnet
```

This network will be shared by Nginx Proxy Manager and application containers.

If the network already exists, inspect and reuse it instead of creating a duplicate.

## 12. Verify the Environment

Run:

```bash
sw_vers
uname -m
brew --version
git --version
docker --version
docker compose version
docker info
docker network inspect webnet
```

Confirm that:

- macOS is operational.
- Required utilities are installed.
- Docker Desktop is running.
- Docker Compose is available.
- The `webnet` network exists.
- The host has a stable LAN connection.

## 13. Security Recommendations

- Keep macOS updated.
- Restrict access to Docker Desktop and administrative interfaces.
- Use strong credentials.
- Avoid exposing unnecessary ports.
- Protect environment files.
- Back up persistent application data.
- Never publish private TLS keys.
- Review Docker Desktop resource and network settings periodically.

## 14. Next Steps

After preparing macOS, continue with:

1. [Docker Network Configuration](docker-network.md)
2. [DNS Configuration](dns-configuration.md)
3. [Reverse Proxy Configuration](reverse-proxy.md)
4. [Application Deployment](application-deployment.md)
5. [SSL/HTTPS Configuration](ssl-https.md)

For Linux-based deployments, see the [Linux Installation Guide](linux-installation.md).
