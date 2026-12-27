# Infrastructure Architecture Diagrams

This document provides visual representations of the self-hosted infrastructure architecture, Docker networking, and application request flow.

The diagrams describe the infrastructure previously deployed and tested on a MacBook Air M1, alongside a reusable architecture for similar deployments.

---

## 1. Infrastructure Architecture

This diagram illustrates the relationship between LAN clients, Technitium DNS, the Docker host, Nginx Proxy Manager, and application containers.

```mermaid
flowchart TB
    CLIENT["LAN Clients<br/>Browser / Devices"]

    DNS["Technitium DNS<br/>Native macOS Service"]

    HOST["MacBook Air M1<br/>Docker Host"]

    NPM["Nginx Proxy Manager<br/>Ports 80 / 443"]

    NETWORK["Docker Network<br/>webnet"]

    APP1["Application A"]
    APP2["Application B"]
    APP3["Application C"]

    DB1[("Optional Database A")]
    DB2[("Optional Database B")]

    CLIENT -. "1. DNS Query" .-> DNS
    DNS -. "2. Resolve hostname to LAN IP" .-> CLIENT

    CLIENT -->|"3. HTTP / HTTPS"| HOST
    HOST --> NPM

    NPM --> NETWORK

    NETWORK --> APP1
    NETWORK --> APP2
    NETWORK --> APP3

    APP1 -.-> DB1
    APP2 -.-> DB2

    classDef client fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef infrastructure fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef application fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef database fill:#f3e8ff,stroke:#9333ea,color:#581c87

    class CLIENT client
    class DNS,HOST,NPM,NETWORK infrastructure
    class APP1,APP2,APP3 application
    class DB1,DB2 database
```

### Components

| Component | Responsibility |
|---|---|
| LAN Clients | Access internal applications |
| Technitium DNS | Resolves internal application hostnames |
| Docker Host | Runs containerized infrastructure |
| Nginx Proxy Manager | Handles reverse proxy routing and HTTPS |
| webnet | Shared Docker network |
| Applications | Run individual services |
| Optional Databases | Store application data where required |

---

## 2. Docker Network Architecture

Applications run in separate Docker Compose projects while connecting to the shared external `webnet` network.

```mermaid
flowchart TB
    subgraph HOST["Docker Host"]
        subgraph NPM_PROJECT["Nginx Proxy Manager Compose Project"]
            NPM["Nginx Proxy Manager"]
        end

        subgraph WEBNET["External Docker Network: webnet"]
            APP1["Application A<br/>Port 3000"]
            APP2["Application B<br/>Port 8080"]
            APP3["Application C<br/>Port 5000"]

            DB1[("Optional Database A")]
            DB2[("Optional Database B")]
        end

        subgraph APP_PROJECTS["Separate Application Compose Projects"]
            PROJECT1["Application A Project"]
            PROJECT2["Application B Project"]
            PROJECT3["Application C Project"]
        end
    end

    NPM -->|"Reverse proxy"| APP1
    NPM -->|"Reverse proxy"| APP2
    NPM -->|"Reverse proxy"| APP3

    APP1 -. "Database connection" .-> DB1
    APP2 -. "Database connection" .-> DB2

    PROJECT1 -. "Connects to webnet" .-> APP1
    PROJECT2 -. "Connects to webnet" .-> APP2
    PROJECT3 -. "Connects to webnet" .-> APP3

    classDef proxy fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef app fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef db fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef project fill:#fef3c7,stroke:#d97706,color:#78350f

    class NPM proxy
    class APP1,APP2,APP3 app
    class DB1,DB2 db
    class PROJECT1,PROJECT2,PROJECT3 project
```

### Network design principles

- Use one shared external network for reverse proxy communication.
- Keep application deployments independent using separate Compose projects.
- Connect Nginx Proxy Manager to the same network.
- Use container names or network aliases for upstream destinations.
- Avoid publishing application ports directly to the host unless required.
- Deploy databases separately when appropriate and connect them to the required network.

---

## 3. DNS and HTTP Request Flow

This sequence illustrates how an internal application request travels from a LAN client to an application container.

```mermaid
sequenceDiagram
    autonumber

    participant Client as LAN Client / Browser
    participant DNS as Technitium DNS
    participant NPM as Nginx Proxy Manager
    participant App as Application Container
    participant DB as Optional Database

    Client->>DNS: DNS query: myapp.home.arpa
    DNS-->>Client: Returns NPM host LAN IP

    Note over Client,NPM: DNS resolution completed

    Client->>NPM: HTTP / HTTPS request to myapp.home.arpa
    NPM->>NPM: Match configured Proxy Host
    NPM->>App: Forward request to my-app:3000

    opt Application requires database
        App->>DB: Database query
        DB-->>App: Database response
    end

    App-->>NPM: HTTP response
    NPM-->>Client: Return response
```

### Request flow explanation

1. The client requests an internal hostname.
2. Technitium DNS resolves the hostname to the reverse proxy host's LAN IP.
3. The client establishes an HTTP or HTTPS connection to Nginx Proxy Manager.
4. Nginx Proxy Manager identifies the configured Proxy Host.
5. The request is forwarded to the application container through `webnet`.
6. The application optionally communicates with its database.
7. The application response returns through Nginx Proxy Manager to the client.

---

## 4. Related Architecture Files

The original Mermaid source files are maintained separately in the repository.

| Diagram | Source |
|---|---|
| Infrastructure Architecture | [infrastructure-architecture.mmd](../diagrams/infrastructure-architecture.mmd) |
| Docker Network Architecture | [docker-network-architecture.mmd](../diagrams/docker-network-architecture.mmd) |
| Request Flow | [request-flow.mmd](../diagrams/request-flow.mmd) |

---

## 5. Related Documentation

- [Infrastructure Architecture Guide](01-architecture.md)
- [Application Deployment Guide](reusable-guide/application-deployment.md)
- [Docker Networking Guide](reusable-guide/docker-network.md)
- [DNS Configuration Guide](reusable-guide/dns-configuration.md)
- [Reverse Proxy Guide](reusable-guide/reverse-proxy.md)
- [SSL and HTTPS Guide](reusable-guide/ssl-https.md)

---

**End of Architecture Diagrams Documentation**
