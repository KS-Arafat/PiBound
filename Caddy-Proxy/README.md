# Centralized Caddy Reverse Proxy

This directory runs a centralized Caddy instance for Pi-hole and other LAN services. Caddy and the backend containers attach to the external Docker network `caddy-proxy`.

## Prerequisites

- Docker Engine and Docker Compose v2
- [mkcert](https://github.com/FiloSottile/mkcert)
- A local DNS or hosts entry for `homelab.local` pointing to the Docker host

## Create the shared Docker network

Run this once on the Docker host:

```bash
docker network create caddy-proxy
```

If Docker reports that `caddy-proxy` already exists, continue. To inspect it:

```bash
docker network inspect caddy-proxy
```

The Pi-hole Compose file and this directory's Compose file both use `caddy-proxy` as an external network.

## Generate certificates with mkcert

From this directory:

```bash
mkdir -p certs
cd certs
mkcert -install
mkcert -cert-file lan.pem -key-file lan-key.pem \
  homelab.local 192.168.1.101
```

Replace `192.168.1.101` with the Docker host's LAN IP. Add every hostname or IP address that clients use to reach Caddy. If the name or IP changes, regenerate the certificate; a certificate for `homelab.local` will not cover a direct request to an IP address unless that IP is included as a SAN.

The expected files are:

- `Caddy-Proxy/certs/lan.pem`
- `Caddy-Proxy/certs/lan-key.pem`

The key should remain private and should not be committed to source control.

### Configure the Caddy Caddyfile

The included [Caddyfile](Caddyfile) serves `homelab.local` and the configured LAN IP with the mkcert certificate:

```caddy
{
    default_sni 192.168.1.101
}

homelab.local, 192.168.1.101 {
    tls /certs/lan.pem /certs/lan-key.pem
    redir / /admin/
    reverse_proxy pibound:80
}
```

Update the IP/name in both the `Caddyfile` and mkcert command when changing the LAN address. The current Pi-hole container name is `pibound`, and it must remain attached to `caddy-proxy`.

## Trust the mkcert Root CA

`mkcert -install` creates and trusts a local Root CA on the Docker host running mkcert. Find the CA directory:

```bash
mkcert -CAROOT
```

The directory contains `rootCA.pem` (the CA certificate) and `rootCA-key.pem` (the private CA key). Only distribute `rootCA.pem`; never distribute or publish `rootCA-key.pem`.

To copy the Root CA certificate to the current directory with a `.crt` filename for clients that prefer it:

```bash
cp "$(mkcert -CAROOT)/rootCA.pem" rootCA.crt
```

Install `rootCA.pem` as a trusted root on every other client device that will open the HTTPS services. Common trust steps are:

- Linux: add the PEM to the system CA store or use distribution-specific tooling
- macOS: open Keychain Access and add/import the certificate as `System` > `Certificates`, then set trust to Always Trust
- Windows: import `rootCA.pem` as a trusted root certificate
- Android/iPhone: transfer it and install it as a CA credential/profile
- Firefox: if Firefox does not use the OS trust store, import `rootCA.pem` under Firefox certificate authorities

Trust is client-specific. Mounting or serving `lan.pem` in Caddy does not make a remote browser trust the certificate.

## Start Caddy

From the repository root:

```bash
docker compose -f Caddy-Proxy/docker-compose.yml up -d
docker compose -f docker-compose.yml up -d
```

It is usually best to start Caddy after creating the network and certificates, and Pi-hole can be started before Caddy.

## Verify

Check Compose and network attachment:

```bash
docker compose -f Caddy-Proxy/docker-compose.yml ps
docker network inspect caddy-proxy
```

From the Docker host:

```bash
curl --cacert "$(mkcert -CAROOT)/rootCA.pem" https://homelab.local/
```

From a client that has `rootCA.pem` trusted:

```bash
curl https://homelab.local/
```

For a direct IP check, include the IP SAN and use the IP in the URL:

```bash
curl --cacert /path/to/rootCA.pem https://192.168.1.101/
```

If Caddy cannot start, confirm `Caddy-Proxy/certs/lan.pem` and `Caddy-Proxy/certs/lan-key.pem` exist and are readable.
