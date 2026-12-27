# Linux Installation Guide

This guide explains how to prepare a Linux server for the self-hosted infrastructure using Docker Engine, Docker Compose and supporting utilities.

The instructions primarily target Ubuntu Server and Debian-based distributions. Other distributions may require different package-management and firewall commands.

## 1. System Requirements

Recommended starting configuration:

| Component | Recommendation |
|---|---|
| CPU | 4 cores or more |
| RAM | 8 GB minimum; 16 GB recommended |
| Storage | 20 GB free space or more |
| Network | Stable LAN or server network |
| Architecture | AMD64 or ARM64 |
| OS | Supported Ubuntu or Debian release |

Check the operating system:

```bash
cat /etc/os-release
uname -m
```

Check available resources:

```bash
lscpu
free -h
df -h
```

## 2. Update the System

Update package indexes and installed packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install essential utilities:

```bash
sudo apt install -y \
  ca-certificates \
  curl \
  git \
  gnupg \
  openssl \
  nano \
  lsb-release
```

Verify:

```bash
git --version
curl --version
openssl version
```

## 3. Remove Conflicting Docker Packages

If Docker or related packages were previously installed from another source, check for conflicts.

Docker's official installation guide lists packages that may conflict with Docker Engine:

```bash
docker.io
docker-compose
docker-compose-v2
docker-doc
docker-buildx
podman-docker
containerd
runc
```

If any are installed, review them before removing them:

```bash
dpkg -l | grep -E \
  'docker|containerd|runc|podman'
```

Remove conflicting packages only when appropriate:

```bash
sudo apt remove docker.io docker-compose docker-compose-v2 \
  docker
