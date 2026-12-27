# SSL/HTTPS Configuration

This guide explains how to configure HTTPS for internally hosted applications using **mkcert** and **Nginx Proxy Manager (NPM)**.

The approach uses a locally trusted Certificate Authority (CA) to generate certificates for internal domain names without requiring publicly trusted certificates.

> **Reference note:** This is a reusable configuration procedure. The previous infrastructure was cleared, so this guide does not claim that every step was recently tested on the current machine.

## 1. Architecture

HTTPS is terminated at Nginx Proxy Manager. The reverse proxy forwards requests to application containers over the internal Docker network.

```text
Client Browser
      |
      | HTTPS
      v
Nginx Proxy Manager
      |
      | HTTP over webnet
      v
Application Container
```

The client must trust the local CA certificate for browsers and operating systems to accept the generated certificates without security warnings.

## 2. Why mkcert?

mkcert is a tool for generating locally trusted development certificates.

It creates a local Certificate Authority and installs its root certificate into the local trust stores supported by the operating system.

Benefits:

- Generate certificates for internal hostnames.
- Generate wildcard certificates.
- Avoid browser certificate warnings after the CA is trusted.
- No public certificate authority or public domain validation required.

These certificates are intended for internal environments, not as a replacement for publicly trusted production certificates.

## 3. Install mkcert on macOS

Install mkcert using Homebrew:

```bash
brew install mkcert
```

Install the required local CA tools:

```bash
brew install nss
```

Verify the installation:

```bash
mkcert -version
```

## 4. Create a Local Certificate Authority

Initialize the local CA:

```bash
mkcert -install
```

This creates a local CA and attempts to install its root certificate into the system trust store.

Find the CA directory:

```bash
mkcert -CAROOT
```

The directory contains files including:

```text
rootCA.pem
rootCA-key.pem
```

Important:

- `rootCA.pem` is the public root certificate.
- `rootCA-key.pem` is the private CA key.
- Never share or publish `rootCA-key.pem`.
- Never commit either CA file to a public Git repository.

The private CA key can issue certificates trusted by devices that trust this CA. Protect it carefully.

## 5. Generate a Wildcard Certificate

For a new internal deployment, this guide uses the `home.arpa` namespace.

Create a directory for the certificate files:

```bash
mkdir -p ~/certificates/home-arpa
cd ~/certificates/home-arpa
```

Generate a wildcard certificate:

```bash
mkcert "*.home.arpa" home.arpa
```

The command generates certificate and private-key files similar to:

```text
_home.arpa+1.pem
_home.arpa+1-key.pem
```

The exact filenames depend on the names passed to mkcert.

The wildcard certificate covers names such as:

```text
app.home.arpa
dashboard.home.arpa
service.home.arpa
```

It does not cover deeper subdomains such as:

```text
app.dev.home.arpa
```

## 6. Verify the Certificate

Inspect the generated certificate:

```bash
openssl x509 \
  -in "_home.arpa+1.pem" \
  -noout \
  -subject \
  -issuer \
  -dates \
  -ext subjectAltName
```

Confirm that the Subject Alternative Name includes:

```text
DNS:*.home.arpa
DNS:home.arpa
```

Check the certificate and private key:

```bash
openssl x509 -noout -modulus \
  -in "_home.arpa+1.pem" | openssl md5

openssl rsa -noout -modulus \
  -in "_home.arpa+1-key.pem" | openssl md5
```

The resulting hashes should match.

## 7. Configure Nginx Proxy Manager

Open the Nginx Proxy Manager dashboard:

```text
http://<MACBOOK_LAN_IP>:81
```

Navigate to:

**SSL Certificates → Add SSL Certificate → Custom**

Provide:

- Certificate name: `home-arpa-wildcard`
- Certificate: Contents of the generated `.pem` certificate file.
- Certificate Key: Contents of the generated `-key.pem` file.

Save the certificate.

The certificate and key must be uploaded securely. Do not place them in the public Git repository.

## 8. Enable HTTPS for a Proxy Host

Navigate to:

**Hosts → Proxy Hosts**

Edit the required Proxy Host.

Under the SSL tab:

1. Select the uploaded `home-arpa-wildcard` certificate.
2. Enable **Force SSL**.
3. Enable **HTTP/2 Support** if supported by the NPM version.
4. Save the configuration.

The application can now be accessed using HTTPS:

```text
https://app.home.arpa
```

The internal upstream connection can remain HTTP:

```text
Nginx Proxy Manager → Application Container
```

## 9. Trust the CA on Other macOS Devices

Other devices must trust the same root CA certificate.

Copy only the public CA certificate (`rootCA.pem`) to the client device using a secure method.

Never distribute `rootCA-key.pem`.

On the client Mac:

1. Open Keychain Access.
2. Select the System keychain.
3. Import `rootCA.pem`.
4. Open the imported certificate.
5. Expand Trust.
6. Configure the appropriate trust setting for your environment.
7. Authenticate if macOS requests administrator permission.

Alternatively, the root certificate can be installed using a managed device configuration or an appropriate operating-system trust-store procedure.

Verify HTTPS access from the client browser.

## 10. Trust the CA on Linux

The exact procedure depends on the Linux distribution.

For Debian and Ubuntu-based systems, copy the public root certificate into the local CA directory:

```bash
sudo cp rootCA.pem \
  /usr/local/share/ca-certificates/home-arpa-root.crt
```

Update the CA trust store:

```bash
sudo update-ca-certificates
```

Restart applications or browsers if they maintain their own certificate stores.

## 11. Verify HTTPS

Check the endpoint:

```bash
curl -I https://app.home.arpa
```

For detailed TLS information:

```bash
openssl s_client \
  -connect app.home.arpa:443 \
  -servername app.home.arpa
```

Verify:

- DNS resolves to the reverse proxy's LAN address.
- Nginx Proxy Manager is listening on port 443.
- The correct certificate is assigned to the Proxy Host.
- The client trusts the root CA.
- The certificate hostname matches the requested domain.

## 12. Certificate Renewal

Locally generated certificates have an expiration date.

Inspect the validity period:

```bash
openssl x509 \
  -in "_home.arpa+1.pem" \
  -noout -dates
```

When a certificate expires or needs replacement:

1. Generate a new certificate using mkcert.
2. Upload the new certificate and matching private key to Nginx Proxy Manager.
3. Update the relevant Proxy Hosts.
4. Verify HTTPS access from client devices.

If the same CA remains in use, clients that already trust its root certificate generally do not need to install it again.

## 13. Security Considerations

- Never publish `rootCA-key.pem`.
- Never commit generated private keys to Git.
- Restrict access to Nginx Proxy Manager's administrative dashboard.
- Protect certificate files with appropriate filesystem permissions.
- Use secure methods to distribute the public root CA certificate.
- Only trust a CA on devices you control.
- Back up the CA securely if it must be retained.
- If the CA private key is compromised, stop trusting that CA and establish a new one.
- Use publicly trusted certificates for services that must be accessed by arbitrary external clients.

## 14. Troubleshooting

### Browser reports certificate not trusted

Possible causes:

- The client has not installed the root CA.
- The wrong root certificate was installed.
- The browser uses a separate certificate store.
- The certificate was generated using a different CA.

### Certificate hostname mismatch

Check the certificate's Subject Alternative Name:

```bash
openssl x509 \
  -in "_home.arpa+1.pem" \
  -noout \
  -ext subjectAltName
```

Ensure the requested hostname is covered by the certificate.

### HTTPS connection refused

Check Nginx Proxy Manager:

```bash
docker ps
docker logs nginx_proxy
```

Confirm that port 443 is published and available.

### HTTP works but HTTPS does not

Check:

- SSL certificate assignment.
- Certificate and private-key pairing.
- NPM logs.
- Port 443 availability.
- DNS resolution.

## 15. Summary

mkcert provides a convenient way to establish an internal Certificate Authority and generate certificates for private hostnames.

Nginx Proxy Manager handles HTTPS termination, while applications continue communicating over the internal Docker network.

The root CA certificate must be trusted by each client device. The CA private key must remain protected
