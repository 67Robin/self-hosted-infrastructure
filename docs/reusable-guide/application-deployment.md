# Application Deployment Guide

This guide explains how to deploy containerized applications using Docker Compose and connect them to an existing self-hosted infrastructure.

The deployment model uses:

- Docker Compose for application lifecycle management.
- A shared external Docker network (`webnet`) for communication.
- Nginx Proxy Manager (NPM) for reverse proxy routing.
- Environment files for application configuration.
- Docker volumes and bind mounts for persistent data.

> **Note:** This is a reusable deployment procedure. Application names, ports, environment variables, and storage requirements must be adjusted for each application. Historical application configurations in this repository are reference examples, not guaranteed working configurations.

---

## 1. Deployment Architecture

Applications run in separate Docker Compose projects and connect to the shared `webnet` network.

```text
                    LAN Clients
                         |
                         |
                  Technitium DNS
                         |
                         |
                  Nginx Proxy Manager
                     (80 / 443)
                         |
                         |
                  Docker Network
                      webnet
                         |
          +--------------+--------------+
          |              |              |
      Application A  Application B  Application C
          |              |              |
       Database       Database       Database
```

Nginx Proxy Manager routes requests to the appropriate application using its Docker service or container name and internal listening port.

### Important principles

- Keep applications in separate Compose projects when practical.
- Attach applications to the shared `webnet` network.
- Avoid publishing application ports to the host unless direct host access is required.
- Use persistent storage for application data.
- Store secrets outside version control.
- Configure health checks where supported.
- Use explicit image versions instead of relying on `latest` for controlled deployments.

---

## 2. Prepare the Application Directory

Create a directory for the application.

```bash
mkdir -p ~/self-hosted/apps/my-app
cd ~/self-hosted/apps/my-app
```

A recommended structure:

```text
my-app/
├── docker-compose.yml
├── .env
├── .env.example
├── data/
├── config/
└── backups/
```

The exact directories depend on the application.

For example:

- `data/` stores persistent application data.
- `config/` stores configuration files.
- `backups/` stores application backups.
- `.env` stores local environment variables.

Do not create unnecessary directories if the application does not require them.

---

## 3. Verify the Shared Docker Network

Before deploying the application, verify that the external network exists.

```bash
docker network ls
```

Check the network:

```bash
docker network inspect webnet
```

If it does not exist, create it:

```bash
docker network create webnet
```

Compose projects can then connect to this network using an external network declaration.

Do not create a separate network with the same purpose for every application unless isolation is intentionally required.

---

## 4. Configure Environment Variables

Applications commonly require environment variables for:

- Database connections.
- Application ports.
- Database credentials.
- Secret keys.
- Application environment.
- External service configuration.

Create an environment file:

```bash
nano .env
```

Example:

```env
APP_ENV=production
APP_PORT=8080

DB_HOST=my-app-db
DB_PORT=5432
DB_NAME=myapp
DB_USER=myapp_user
DB_PASSWORD=replace_with_a_strong_password

APP_SECRET=replace_with_a_random_secret
```

These are illustrative variables. Use the exact variable names expected by the application.

### Generate secure secrets

For a random application secret:

```bash
openssl rand -hex 32
```

For a database password:

```bash
openssl rand -base64 32
```

Do not use example passwords or default credentials in production.

### Protect the environment file

Set restrictive permissions:

```bash
chmod 600 .env
```

Ensure `.env` is excluded from Git.

Add an `.env.example` file containing placeholders, not actual secrets:

```env
APP_ENV=production
APP_PORT=8080

DB_HOST=my-app-db
DB_PORT=5432
DB_NAME=myapp
DB_USER=myapp_user
DB_PASSWORD=change_me

APP_SECRET=change_me
```

The example file can be committed to the repository.

---

## 5. Create the Docker Compose Configuration

Create the Compose file:

```bash
nano docker-compose.yml
```

The following is a generic example of an application with a PostgreSQL database.

```yaml
services:
  app:
    image: my-application:1.0.0
    container_name: my-app
    restart: unless-stopped

    env_file:
      - .env

    expose:
      - "8080"

    depends_on:
      db:
        condition: service_healthy

    networks:
      - webnet

    healthcheck:
      test: ["CMD", "curl", "-f", "http://127.0.0.1:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 20s

  db:
    image: postgres:15-alpine
    container_name: my-app-db
    restart: unless-stopped

    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}

    volumes:
      - postgres_data:/var/lib/postgresql/data

    networks:
      - webnet

    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:

networks:
  webnet:
    external: true
```

> Replace the image, port, health-check endpoint, and environment variables with values supported by your application. The example assumes the application image contains `curl`; otherwise, use an appropriate health-check command or omit the health check.

### Understanding the configuration

| Configuration | Purpose |
|---|---|
| `image` | Application container image |
| `container_name` | Explicit container name |
| `restart` | Restart policy |
| `env_file` | Loads application environment variables |
| `expose` | Documents an internal container port |
| `depends_on` | Controls startup dependency |
| `networks` | Connects containers to `webnet` |
| `healthcheck` | Checks container health |
| `volumes` | Persists database data |

### Why use `expose` instead of `ports`?

For applications accessed through Nginx Proxy Manager, the internal port usually does not need to be published on the host.

Example:

```yaml
expose:
  - "8080"
```

Avoid this unless direct host access is necessary:

```yaml
ports:
  - "8080:8080"
```

Publishing ports can expose services beyond the intended reverse-proxy path, depending on host firewall and network configuration.

---

## 6. Deploy the Application

Before starting the application, validate the Compose configuration:

```bash
docker compose config
```

If the configuration is valid, pull the required images:

```bash
docker compose pull
```

Start the services:

```bash
docker compose up -d
```

Check running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f app
```

View database logs:

```bash
docker compose logs -f db
```

Check the container state:

```bash
docker ps
```

A running container does not necessarily mean the application is ready. Check its health status and application logs.

---

## 7. Verify Docker Network Connectivity

Confirm that the application is attached to the shared network:

```bash
docker network inspect webnet
```

You should see the application and any required database containers listed as network members.

Check application logs:

```bash
docker logs my-app
```

Test connectivity from Nginx Proxy Manager:

```bash
docker exec nginx_proxy curl -I http://my-app:8080
```

If the Nginx Proxy Manager container does not include `curl`, use a temporary diagnostic container:

```bash
docker run --rm \
  --network webnet \
  curlimages/curl:latest \
  -I http://my-app:8080
```

A successful HTTP response indicates that the upstream is reachable. It does not necessarily confirm that all application functionality is working.

### Important application requirement

The application should listen on:

```text
0.0.0.0
```

rather than only:

```text
127.0.0.1
```

Otherwise, other containers may not be able to reach the application.

---

## 8. Configure Nginx Proxy Manager

After verifying connectivity, configure a Proxy Host in Nginx Proxy Manager.

Example configuration:

| Field | Example |
|---|---|
| Domain | `myapp.home.arpa` |
| Scheme | `http` |
| Forward Hostname | `my-app` |
| Forward Port | `8080` |
| Cache Assets | Optional |
| Block Common Exploits | Enabled where appropriate |
| WebSockets | Enable if required |

Save the Proxy Host configuration.

Make sure the hostname resolves to the LAN IP of the Nginx Proxy Manager host through your DNS server.

For internal applications, the DNS record should generally point to the reverse proxy host, not the individual application container.

See the DNS and reverse proxy guides for the complete configuration process.

---

## 9. Deploying Multiple Applications

Multiple applications can run independently while sharing the same external Docker network.

Example:

```text
webnet
  |
  +-- my-app
  |
  +-- monitoring-app
  |
  +-- documentation-app
  |
  +-- Nginx Proxy Manager
```

Each application should have its own Compose project and persistent storage.

Example:

```bash
~/self-hosted/apps/
├── my-app/
│   └── docker-compose.yml
├── monitoring/
│   └── docker-compose.yml
└── documentation/
    └── docker-compose.yml
```

Use unique container names and avoid port conflicts when publishing host ports.

---

## 10. Updating an Application

Before updating, review the release notes and compatibility requirements for the new application version.

Update the image version in `docker-compose.yml`.

For example:

```yaml
image: my-application:1.1.0
```

Pull the updated image:

```bash
docker compose pull
```

Recreate the application:

```bash
docker compose up -d
```

Check its status:

```bash
docker compose ps
```

Review logs:

```bash
docker compose logs --tail=100 app
```

Verify the application through its internal URL and reverse proxy hostname.

Avoid automatically upgrading database versions without reviewing migration and compatibility requirements.

---

## 11. Rollback Strategy

If an update causes problems, a previous application image can be restored if it is still available.

Change the image version in the Compose file:

```yaml
image: my-application:1.0.0
```

Then run:

```bash
docker compose pull
docker compose up -d
```

Check logs and application functionality.

### Database rollback warning

Reverting an application image does not automatically reverse database schema migrations.

Before performing upgrades:

1. Back up the database.
2. Record the currently deployed image version.
3. Review migration requirements.
4. Confirm that the previous application version supports the current database schema.

Do not restore an old database backup without understanding the effect on data created after that backup.

---

## 12. Backup and Restore

Application data should be backed up according to its storage requirements.

For PostgreSQL, an example logical backup is:

```bash
docker exec my-app-db \
  pg_dump -U myapp_user myapp \
  > myapp-backup.sql
```

Replace the username and database name with the actual values.

To restore into an existing database:

```bash
cat myapp-backup.sql | docker exec -i my-app-db \
  psql -U myapp_user -d myapp
```

Test backup and restore procedures before depending on them.

Also back up required application configuration and persistent files, not just the database.

Store backups separately from the application container and, where possible, on another device or storage location.

---

## 13. Common Deployment Problems

### Container exits immediately

Inspect logs:

```bash
docker compose logs app
```

Check:

- Environment variables.
- Image compatibility.
- Required configuration files.
- Application startup command.
- File permissions.

### Application is running but inaccessible

Check the container:

```bash
docker compose ps
```

Inspect its network:

```bash
docker inspect my-app
```

Verify that the application listens on the expected internal port and on `0.0.0.0`.

### Nginx Proxy Manager returns 502 Bad Gateway

Check connectivity from the proxy container:

```bash
docker exec nginx_proxy curl -I http://my-app:8080
```

Verify:

- Both containers share `webnet`.
- The upstream container name is correct.
- The internal port is correct.
- The application is healthy.
- The application is listening on the correct interface.

### Database connection fails

Check database logs:

```bash
docker compose logs db
```

Verify:

- Database hostname.
- Database port.
- Username and password.
- Database name.
- Database health status.
- Network connectivity.

### Data disappears after recreation

Check whether persistent volumes are configured:

```bash
docker volume ls
```

Inspect the volume:

```bash
docker volume inspect <volume_name>
```

Do not use `docker compose down -v` unless you intentionally want to remove the Compose-managed volumes.

---

## 14. Security Recommendations

Follow these practices when deploying applications:

- Never commit `.env` files or real credentials.
- Use strong, unique database passwords.
- Avoid exposing database ports publicly.
- Keep application and database images updated.
- Pin image versions for controlled deployments.
- Restrict access to administration dashboards.
- Use HTTPS for applications accessed through the reverse proxy.
- Back up important data regularly.
- Review container permissions and avoid privileged mode unless required.
- Use read-only filesystems where application compatibility permits.
- Monitor container logs and resource consumption.
- Do not expose internal services directly to the internet without an appropriate security design.

Remember that containers connected to the same Docker network can generally communicate with one another. A shared network provides connectivity, not application-level access control.

---

## 15. Deployment Checklist

Before considering a deployment complete, verify the following:

- [ ] Application directory created.
- [ ] Environment variables configured.
- [ ] Secrets protected and excluded from Git.
- [ ] Compose configuration validated.
- [ ] Persistent storage configured.
- [ ] Application and database containers started.
- [ ] Container health checked.
- [ ] Application attached to `webnet`.
- [ ] Internal connectivity tested.
- [ ] DNS record configured.
- [ ] Nginx Proxy Manager Proxy Host configured.
- [ ] HTTPS configured where required.
- [ ] Application tested through its hostname.
- [ ] Backup and recovery approach documented.

---

## 16. Related Documentation

- [Infrastructure Architecture](../01-architecture.md)
- [Docker Networking Guide](docker-network.md)
- [DNS Configuration Guide](dns-configuration.md)
- [Reverse Proxy Guide](reverse-proxy.md)
- [SSL and HTTPS Guide](ssl-https.md)
- [Troubleshooting Guide](troubleshooting.md)

---

**End of Application Deployment Guide**