# DNS Configuration Guide

This guide explains how to configure internal DNS resolution using Technitium DNS for a self-hosted infrastructure environment.

Technitium DNS allows devices on a local network to resolve internal hostnames without relying on public DNS records.

## 1. DNS Architecture

The reference architecture uses Technitium DNS as the internal DNS server.

```text
                 LAN Clients
                      |
                      v
               Router / Gateway
                      |
                      v
                Technitium DNS
                      |
              Internal DNS Records
                      |
                      v
              Nginx Proxy Manager
                      |
                      v
                Applications
```

Internal DNS records resolve to the LAN IP address of the machine hosting Nginx Proxy Manager.

Nginx Proxy Manager then forwards requests to application containers through the shared Docker network.

## 2. Choose an Internal DNS Namespace

For new deployments, this guide uses:

```text
home.arpa
```

Example hostnames:

```text
app.home.arpa
dashboard.home.arpa
service.home.arpa
```

The historical reference environment used `home.necrosand.local`.

The `.local` namespace is reserved for multicast DNS and can conflict with mDNS-based name resolution. Use `home.arpa` for new home-network deployments.

Choose the namespace before creating DNS records or generating TLS certificates.

## 3. Install Technitium DNS

Download Technitium DNS Server from its official website:

https://technitium.com/dns/

Choose the installation method appropriate for your operating system.

For a native macOS installation, follow the macOS-specific installation instructions provided by Technitium.

For Linux, follow the official Linux installation documentation.

After installation, start the DNS server and verify that its service is running.

The installation procedure and service-management commands vary by operating system and installation method.

## 4. Access the DNS Dashboard

Open the Technitium DNS web console using the address and management port configured during installation.

For a typical default installation:

```text
http://<DNS_SERVER_IP>:5380
```

Replace the address with the actual DNS server IP.

Complete the initial setup and configure a strong administrator password.

Restrict access to the management dashboard to trusted administrators.

## 5. Configure the DNS Server

Identify the host's LAN IP address.

On macOS:

```bash
ipconfig getifaddr en0
```

On Linux:

```bash
hostname -I
```

Configure the DNS server to be reachable from the intended LAN clients.

Ensure that the firewall permits DNS queries on:

| Protocol | Port | Purpose |
|---|---:|---|
| UDP | 53 | Standard DNS queries |
| TCP | 53 | DNS queries requiring TCP |

DNS management access should be restricted separately from ordinary DNS query access.

## 6. Create an Internal DNS Zone

In the Technitium DNS dashboard:

1. Open the Zones section.
2. Select Add Zone.
3. Choose the appropriate primary zone type.
4. Enter the zone name:

```text
home.arpa
```

5. Save the zone.

The zone now provides the namespace for internal DNS records.

## 7. Create an A Record

An A record maps a hostname to an IPv4 address.

For example, suppose the host running Nginx Proxy Manager has this LAN address:

```text
192.168.1.100
```

Create an A record:

| Field | Value |
|---|---|
| Record name | app |
| Record type | A |
| IP address | 192.168.1.100 |
| TTL | Default |

The resulting hostname is:

```text
app.home.arpa
```

Repeat the process for other internal services as required.

Example records:

| Hostname | Record type | Destination |
|---|---|---|
| app.home.arpa | A | NPM host LAN IP |
| dashboard.home.arpa | A | NPM host LAN IP |
| service.home.arpa | A | NPM host LAN IP |

Multiple hostnames can resolve to the same reverse proxy address. Nginx Proxy Manager distinguishes the requested hostname and routes it to the appropriate application.

## 8. Configure DNS Forwarders

Internal DNS servers may need to resolve public domain names as well.

Configure upstream forwarders in Technitium DNS according to your network requirements.

Common choices include:

- Your router or ISP DNS resolver.
- A trusted public DNS resolver.
- An organization-managed DNS resolver.

Use the forwarder configuration supported by your deployment and avoid creating forwarding loops.

Test both internal and external DNS resolution after configuring forwarders.

## 9. Configure Router DHCP Settings

Clients need to use Technitium DNS to resolve internal hostnames.

Open your router's DHCP or LAN configuration.

Configure the DNS server address distributed to clients:

```text
Primary DNS: <TECHNITIUM_DNS_IP>
```

If a secondary DNS server is configured, ensure it can also resolve the internal zone.

A public secondary resolver may not know your private hostnames and could produce inconsistent results.

For a stable environment, configure a DHCP reservation for the DNS host so its address does not change unexpectedly.

## 10. Configure Client DNS

After updating DHCP settings, renew the network configuration on client devices.

### macOS

Inspect DNS configuration:

```bash
scutil --dns
```

Check the configured network service:

```bash
networksetup -getdnsservers Wi-Fi
```

If needed, configure the DNS server manually:

```bash
sudo networksetup -setdnsservers Wi-Fi <TECHNITIUM_DNS_IP>
```

To return to DHCP-provided DNS settings:

```bash
sudo networksetup -setdnsservers Wi-Fi Empty
```

### Linux

Inspect resolver configuration:

```bash
resolvectl status
```

If NetworkManager is used, DNS settings can be configured through the connection profile or desktop network settings.

Avoid manually editing generated resolver files when the operating system manages them automatically.

## 11. Verify DNS Resolution

Use `nslookup`:

```bash
nslookup app.home.arpa
```

Query the intended DNS server directly:

```bash
nslookup app.home.arpa <TECHNITIUM_DNS_IP>
```

Use `dig`:

```bash
dig @<TECHNITIUM_DNS_IP> app.home.arpa
```

Check TCP DNS:

```bash
dig +tcp @<TECHNITIUM_DNS_IP> app.home.arpa
```

Expected result:

```text
app.home.arpa.    IN    A    192.168.1.100
```

The IP address shown should match the actual LAN address of the reverse proxy host.

## 12. Test Application Access

After DNS resolution works, test the reverse proxy.

```bash
curl -I http://app.home.arpa
```

For HTTPS, after configuring and trusting the certificate:

```bash
curl -I https://app.home.arpa
```

DNS resolution and reverse proxy routing are separate components. A successful DNS response does not guarantee that the application is reachable.

## 13. DNS Cache Management

DNS clients and operating systems may cache previous results.

If a DNS record changes, clear the relevant client cache.

### macOS

```bash
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

### Linux

On systems using systemd-resolved:

```bash
sudo resolvectl flush-caches
```

Check the result again:

```bash
nslookup app.home.arpa
```

## 14. Troubleshooting

### NXDOMAIN response

Possible causes:

- The DNS zone does not exist.
- The requested record does not exist.
- The hostname is incorrect.
- The client is querying another DNS server.

Check the zone and record in Technitium.

Query the intended DNS server directly:

```bash
dig @<TECHNITIUM_DNS_IP> app.home.arpa
```

### DNS query timeout

Check:

- Technitium DNS service status.
- Host firewall configuration.
- UDP and TCP port 53 availability.
- Network connectivity between client and DNS server.

### Internal hostname resolves to the wrong IP

Check the A record and compare it with the current host address.

```bash
ipconfig getifaddr en0
```

For Linux:

```bash
hostname -I
```

Update the record if the address has changed.

### Internal DNS works on one device but not another

Check whether both clients use the same DNS server.

Potential causes include:

- Different DHCP configuration.
- Manually configured DNS.
- VPN DNS settings.
- Encrypted DNS or private DNS settings.
- Cached DNS records.

### Public domains do not resolve

Review Technitium's forwarding configuration and verify that the upstream resolver is reachable.

## 15. Security Recommendations

- Restrict DNS management access.
- Use strong administrator credentials.
- Allow DNS queries only from trusted networks where appropriate.
- Keep Technitium updated.
- Protect DNS configuration backups.
- Avoid exposing an internal DNS resolver as an unrestricted public resolver.
- Use stable addressing for the DNS server.
- Monitor DNS service availability.

## 16. Summary

Technitium DNS provides internal hostname resolution for services hosted on the local network.

By pointing internal hostnames to the LAN IP of Nginx Proxy Manager, multiple applications can be accessed using readable domain names without exposing each application directly.

DNS resolves the hostname, while Nginx Proxy Manager handles application routing.

## Official References

- [Technitium DNS Server](https://technitium.com/dns/)
- [Technitium DNS Documentation](https://blog.technitium.com/)
- [RFC 8375 — Special-Use Domain home.arpa](https://www.rfc-editor.org/rfc/rfc8375)

