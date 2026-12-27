# SSL and HTTPS Configuration Guide

This guide explains how to configure HTTPS for internally hosted applications using Nginx Proxy Manager (NPM) and locally trusted TLS certificates.

The recommended approach for a private home or lab network is to use **mkcert** to create certificates signed by a locally generated Certificate Authority (CA).

This allows internal applications to use HTTPS without exposing them to the public internet.

> **Important:** This is a reusable configuration guide. The certificate setup described here is a recommended procedure and should not be interpreted as confirmation that the historical infrastructure used a fully deployed and verified private CA configuration.

---

## 1. Understanding the HTTPS Architecture

In this infrastructure, Nginx Proxy Manager handles HTTPS connections and forwards requests to backend application containers.

```text
                 LAN Client
                     |
                     | HTTPS
                     |
              Internal DNS
                     |
                     |
             Nginx Proxy Manager
                 Port 443
                     |
             TLS Termination
                     |
                webnet
                     |
          +----------+----------+
          |          |          |
       App A       App B       App C
       HTTP        HTTP        HTTP
```

### How it works

1. A client requests an internal application hostname.
2. The DNS server resolves the hostname to the reverse proxy host's LAN IP.
3. The client establishes an HTTPS connection with Nginx Proxy Manager.
4. NPM presents a TLS certificate for the requested hostname.
5. NPM forwards the request to the appropriate application over the Docker network.

In this architecture, HTTPS is terminated at NPM. The connection between NPM and the backend application uses HTTP unless backend TLS is separately configured.

### Internal HTTPS vs public HTTPS

| Feature | Internal HTTPS | Public HTTPS |
|---|---|---|
| Intended use | Private networks | Public websites |
| Certificate | Private CA | Publicly trusted CA |
| Internet access | Not required | Usually required for public validation |
| Client trust | CA must be trusted by clients | Generally trusted automatically |
| Example | `app.home.arpa` | `example.com` |

This guide focuses on internal HTTPS.

---

## 2. Understanding mkcert

mkcert is a development and internal-network certificate utility.

It creates a local Certificate Authority and uses it to issue certificates for specified hostnames.

The main components are:

- `rootCA.pem`: Public root CA certificate.
- `rootCA-key.pem`: Private root CA signing key.
- Server certificate: Certificate presented by Nginx Proxy Manager.
- Server private key: Private key corresponding to the server certificate.

### Important security distinction

The root CA private key is highly sensitive.

Never:

- Upload `rootCA-key.pem` to GitHub.
- Share the root CA private key with clients.
- Store it in a public repository.
- Place it in a publicly accessible directory.
- Include it in application containers unnecessarily.

Only the public root CA certificate should be distributed to devices that need to trust certificates issued by that CA.

---

## 3. Install mkcert

### macOS

Install using Homebrew:

```bash
brew install mkcert
```

Verify the installation:

```bash
mkcert -version
```

Install the required local trust integration:

```bash
mkcert -install
```

This configures the local machine to trust the mkcert CA.

### Linux

Install the required packages:

```bash
sudo apt update
sudo apt install -y libnss3-tools
```

Install mkcert using the official installation instructions for your Linux distribution and architecture.

After installation, verify:

```bash
mkcert -version
```

Install the local CA:

```bash
mkcert -install
```

The exact trust-store integration depends on the Linux distribution and browser.

Refer to the official project documentation:

https://github.com/FiloSottile/mkcert

---

## 4. Understand the Internal Domain Namespace

For internal services, this guide uses the `home.arpa` namespace.

Example hostnames:

```text
app.home.arpa
monitoring.home.arpa
dashboard.home.arpa
```

`home.arpa` is designated for residential home networks and is preferable to using `.local` for ordinary DNS records.

Avoid using `.local` for this purpose because it is reserved for Multicast DNS (mDNS).

Reference:

https://www.rfc-editor.org/rfc/rfc8375

---

## 5. Locate the mkcert Certificate Authority

Check the CA storage directory:

```bash
mkcert -CAROOT
```

This prints the directory containing the local CA files.

List its contents:

```bash
ls -la "$(mkcert -CAROOT)"
```

You should find files similar to:

```text
rootCA.pem
rootCA-key.pem
```

The exact directory depends on the operating system and user account.

### Protect the CA private key

The private key must remain accessible only to the account responsible for managing the CA.

Do not copy it to Nginx Proxy Manager or distribute it to client devices.

If the CA private key is compromised, an attacker could issue certificates trusted by devices that trust that CA.

---

## 6. Generate an Internal Wildcard Certificate

A wildcard certificate can cover multiple hostnames under the same domain level.

For example:

```text
app.home.arpa
dashboard.home.arpa
monitoring.home.arpa
```

Generate a wildcard certificate:

```bash
mkcert "*.home.arpa" home.arpa
```

This generates a certificate and private key in the current working directory.

The filenames will resemble:

```text
_wildcard.home.arpa+1.pem
_wildcard.home.arpa+1-key.pem
```

The exact filenames may differ.

### Important wildcard limitation

A wildcard for `*.home.arpa` covers names such as:

```text
app.home.arpa
dashboard.home.arpa
```

It does not cover:

```text
app.internal.home.arpa
```

For deeper subdomains, issue an appropriate additional certificate.

### Inspect the certificate

Use OpenSSL:

```bash
openssl x509 \
  -in "_wildcard.home.arpa+1.pem" \
  -noout \
  -subject \
  -issuer \
  -dates \
  -ext subjectAltName
```

Verify that:

- The subject alternative names contain the intended hostnames.
- The issuer is the expected local CA.
- The certificate validity dates are correct.

---

## 7. Configure Nginx Proxy Manager

Before configuring the certificate, make sure Nginx Proxy Manager is running.

Check:

```bash
docker ps
```

Open the NPM administration dashboard:

```text
http://<NPM_HOST_LAN_IP>:81
```

### Add a custom SSL certificate

1. Open the Nginx Proxy Manager dashboard.
2. Navigate to **SSL Certificates**.
3. Select **Add SSL Certificate**.
4. Choose the custom certificate option.
5. Provide a certificate name.
6. Paste or upload the generated certificate.
7. Paste or upload the corresponding private key.
8. Save the certificate.

Use the generated server certificate and its matching private key.

Do not upload `rootCA-key.pem`.

### Configure the Proxy Host

Navigate to:

**Hosts → Proxy Hosts**

Edit the required application Proxy Host.

Example:

| Setting | Value |
|---|---|
| Domain Names | `app.home.arpa` |
| Scheme | `http` |
| Forward Hostname | `my-app` |
| Forward Port | `8080` |
| SSL Certificate | Generated wildcard certificate |

Open the SSL tab and:

- Select the generated certificate.
- Enable Force SSL if appropriate.
- Enable HTTP/2 if supported and required.
- Save the configuration.

Repeat this process for other application hostnames covered by the wildcard certificate.

---

## 8. Configure Client Certificate Trust

A private CA certificate is not automatically trusted by every device.

Each client that accesses the internal HTTPS services must trust the public root CA certificate.

Locate the public certificate:

```bash
cp "$(mkcert -CAROOT)/rootCA.pem" ./rootCA.pem
```

Only copy the public certificate.

Do not copy the CA private key.

### macOS client

On a macOS client:

1. Transfer `rootCA.pem` securely.
2. Open Keychain Access.
3. Import the public CA certificate into the appropriate keychain.
4. Open the imported certificate.
5. Configure trust according to your organization's or device's security policy.
6. Restart the browser if necessary.

Verify that the certificate is trusted before accessing the internal application.

### Linux client

On Debian or Ubuntu, copy the public CA certificate into the system CA directory:

```bash
sudo cp rootCA.pem \
  /usr/local/share/ca-certificates/home-lab-root-ca.crt
```

Update the system trust store:

```bash
sudo update-ca-certificates
```

Different Linux distributions use different trust-store commands.

### Browser-specific trust

Some browsers maintain their own certificate stores or have additional trust requirements.

If the system trusts the CA but a browser still reports a certificate warning, check that browser's certificate configuration.

---

## 9. Verify HTTPS

After configuring DNS, NPM and client trust, test the application.

### Verify DNS resolution

```bash
nslookup app.home.arpa
```

The hostname should resolve to the LAN IP address of the Nginx Proxy Manager host.

### Test HTTPS with curl

```bash
curl -Iv https://app.home.arpa
```

A correctly trusted certificate should complete certificate verification.

If testing from a device that does not yet trust the CA, provide the public CA certificate explicitly:

```bash
curl --cacert rootCA.pem \
  -Iv https://app.home.arpa
```

Avoid using `curl -k` as a normal verification method because it disables certificate verification.

### Inspect the certificate with OpenSSL

```bash
openssl s_client \
  -connect app.home.arpa:443 \
  -servername app.home.arpa \
  -showcerts
```

Review:

- Certificate subject.
- Certificate issuer.
- Validity period.
- Subject alternative names.
- Verification result.

### Test from a browser

Open:

```text
https://app.home.arpa
```

Confirm:

- The application loads.
- The hostname matches the certificate.
- The browser does not display a certificate warning.
- HTTP requests are redirected to HTTPS if Force SSL is enabled.

---

## 10. Certificate Renewal and Replacement

Certificates have an expiry date.

Inspect the validity period:

```bash
openssl x509 \
  -in "_wildcard.home.arpa+1.pem" \
  -noout \
  -dates
```

When a certificate approaches expiry, generate a replacement certificate.

For example:

```bash
mkcert "*.home.arpa" home.arpa
```

Then:

1. Review the new certificate details.
2. Update the custom certificate in Nginx Proxy Manager.
3. Confirm that the certificate and private key match.
4. Test HTTPS access.
5. Confirm the new expiry date.

The CA does not necessarily need to be regenerated when renewing a server certificate.

If the CA itself is replaced, all clients must trust the new public CA certificate.

---

## 11. Certificate Backup

Back up the following items securely:

- Public root CA certificate.
- Server certificates.
- Corresponding server private keys.
- Nginx Proxy Manager certificate configuration and persistent data.

The root CA private key requires especially strong protection.

If the CA private key is lost, you may need to establish a new CA and distribute its public certificate to every client.

If the CA private key is compromised, consider the CA untrusted and replace it.

Store backups in encrypted storage with restricted access.

Never commit certificate private keys or CA private keys to a public Git repository.

---

## 12. Common HTTPS Problems

### Browser reports that the connection is not private

Possible causes:

- The client does not trust the local CA.
- The certificate has expired.
- The hostname does not match the certificate.
- The wrong certificate is configured in NPM.
- The certificate chain is incomplete or incorrectly configured.

Check the certificate and client trust configuration.

### Certificate hostname mismatch

Inspect the certificate:

```bash
openssl x509 \
  -in "_wildcard.home.arpa+1.pem" \
  -noout \
  -ext subjectAltName
```

Make sure the requested hostname is covered by the certificate.

### Nginx Proxy Manager returns 502

This is generally an upstream connectivity issue rather than a certificate trust issue.

Check the backend:

```bash
docker exec nginx_proxy \
  curl -I http://my-app:8080
```

Verify:

- The application container is running.
- The correct upstream hostname is configured.
- The internal port is correct.
- Both containers share the required Docker network.

### HTTPS works on one device but not another

Check whether the second device trusts the local root CA.

Installing a certificate on one computer does not automatically install it on other computers, phones or tablets.

### DNS resolves but HTTPS fails

Check:

- Port 443 availability.
- Nginx Proxy Manager status.
- Proxy Host configuration.
- Certificate selection.
- Firewall rules.
- Client trust configuration.

---

## 13. Security Best Practices

Follow these recommendations when managing internal TLS certificates:

- Protect the root CA private key.
- Distribute only the public CA certificate.
- Use certificates with the correct subject alternative names.
- Monitor certificate expiry dates.
- Replace compromised certificates and keys.
- Restrict access to NPM administration.
- Use strong passwords for administrative accounts.
- Back up certificate data securely.
- Avoid disabling certificate verification.
- Do not expose internal certificate management interfaces publicly.
- Use a separate CA for environments that require stronger security separation.
- Use publicly trusted certificates when hosting services that must be trusted by arbitrary external clients.

A private CA should only be trusted by devices and users that are intended to trust that authority.

---

## 14. HTTPS Configuration Checklist

Before considering internal HTTPS configuration complete, verify:

- [ ] mkcert installed.
- [ ] Local CA created.
- [ ] CA private key protected.
- [ ] Correct wildcard or hostname certificate generated.
- [ ] Certificate subject alternative names verified.
- [ ] Certificate added to Nginx Proxy Manager.
- [ ] Correct certificate assigned to the Proxy Host.
- [ ] DNS resolves to the reverse proxy host.
- [ ] Client devices trust the public CA certificate.
- [ ] HTTPS access tested with curl.
- [ ] HTTPS access tested in a browser.
- [ ] Certificate expiry recorded.
- [ ] Certificate and configuration backup completed.

---

## 15. Related Documentation

- [Infrastructure Architecture](../01-architecture.md)
- [Host Environment](../macbook-setup/host-environment.md)
- [DNS Configuration Guide](dns-configuration.md)
- [Reverse Proxy Guide](reverse-proxy.md)
- [Application Deployment Guide](application-deployment.md)
- [Troubleshooting Guide](troubleshooting.md)

---

**End of SSL and HTTPS Configuration Guide**