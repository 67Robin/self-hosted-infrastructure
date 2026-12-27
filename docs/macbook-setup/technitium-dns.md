
# Technitium DNS Configuration

## 1. Overview

Technitium DNS is used as the internal DNS server for the self-hosted infrastructure.

It provides hostname resolution for applications hosted on the local network.

The original implementation ran Technitium DNS natively on macOS rather than inside Docker.

This allowed the MacBook to provide DNS services directly to other LAN devices.

**Documentation note:** The previous DNS configuration was tested successfully. The original installation has since been removed from the host. The configuration described here is a reference for recreating the environment.

## 2. Architecture

```text
             LAN CLIENTS
                  |
                  | DNS Query
                  v
          MacBook LAN Interface
                  |
                  v
           Technitium DNS
            Native macOS
                  |
                  v
          Internal DNS Records
                  |
                  v
         MacBook LAN IP Address
```

## 3. Previous Configuration

| Setting | Previous value |
|---|---|
| DNS software | Technitium DNS |
| Installation type | Native macOS |
| DNS port | 53 |
| Tested hostname | home.necrosand.local |
| Previously tested server IP | 172.16.1.111 |

The LAN IP address is not permanent and depends on the network configuration.

For a new installation, identify the host's current LAN IP address.

## 4. DNS Resolution

The DNS server was configured to resolve an internal hostname to the MacBook's LAN IP address.

Previously tested hostname:

```text
home.necrosand.local
```

Previously tested resolution:

```text
home.necrosand.local -> 172.16.1.111
```

This allowed LAN devices to reach the reverse proxy using an internal hostname.

## 5. DNS Port Requirements

DNS normally uses:

- UDP port 53 for standard DNS queries.
- TCP port 53 for DNS queries that require TCP.

Ensure that another DNS service is not already occupying these ports.

Check port usage on macOS:

```bash
sudo lsof -nP -iUDP:53 -iTCP:53
```

## 6. Configure LAN Clients

To use the internal DNS server, LAN clients must be configured to send DNS queries to the MacBook's LAN IP address.

This can be configured manually on individual devices or distributed through the router's DHCP settings.

For a stable deployment, configure a DHCP reservation for the MacBook.

The MacBook must remain powered on, connected to the LAN and running the DNS service.

## 7. DNS Testing

### Check the DNS server

```bash
nslookup home.necrosand.local
```

### Query a specific DNS server

```bash
nslookup home.necrosand.local <MACBOOK_LAN_IP>
```

### Test with dig

```bash
dig @<MACBOOK_LAN_IP> home.necrosand.local
```

A successful response should contain the configured internal IP address.

## 8. DNS Forwarding

Technitium can forward external DNS queries to configured upstream DNS resolvers.

Configure upstream forwarding in Technitium according to the network's DNS policy.

Avoid configuring an upstream resolver that sends queries back to the same Technitium instance, as this can create a forwarding loop.

## 9. Private DNS Namespace

The previous implementation used:

```text
home.necrosand.local
```

For new private home-network deployments, this guide recommends:

```text
home.arpa
```

The `.local` namespace is reserved for multicast DNS and can conflict with mDNS-based name resolution.

Use a consistent namespace for all internal application records.

## 10. Troubleshooting

### DNS queries time out

Check:

- Whether Technitium is running.
- Whether the host IP is correct.
- Whether UDP and TCP port 53 are available.
- Whether the firewall permits DNS traffic.
- Whether the client is using the correct DNS server.

### Address resolves incorrectly

Check the configured DNS zone and record in Technitium.

Verify that the record points to the current LAN IP address.

### DNS works on the MacBook but not other devices

Check:

- LAN client DNS settings.
- Router DHCP DNS configuration.
- Firewall rules.
- Network isolation between wireless and wired clients.

### Port 53 is already occupied

Identify the process using port 53 before changing the DNS configuration.

Do not run multiple DNS services on the same host interface and port without a deliberate network design.

## 11. Security Considerations

- Restrict DNS administration access to trusted devices.
- Do not expose the DNS administration interface publicly.
- Avoid operating an unrestricted public recursive resolver.
- Keep the DNS server updated.
- Use trusted upstream resolvers.
- Maintain backups of DNS configuration.

