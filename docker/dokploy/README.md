# Calnode on Dokploy

This deployment runs Calnode as one container. SQLite, the generated application
key material, and other persistent files live in the named `calnode-data` volume.
Do not remove this volume when redeploying or updating the image.

## Build

The GitHub Actions workflow `.github/workflows/build-custom-image.yml` builds
linux/amd64 and linux/arm64 images from this fork's Dockerfile and publishes:

- `ghcr.io/faruqhao/calnode:custom`
- `ghcr.io/faruqhao/calnode:sha-<commit>`

The workflow runs for relevant source changes on `FaruqHAO-patch-1`, or manually
through GitHub Actions. Make the GHCR package public, or configure registry
credentials in Dokploy.

## Dokploy

1. Create a project and a Compose service from `FaruqHAO/calnode`.
2. Select branch `FaruqHAO-patch-1`.
3. Set the Compose path to `docker/dokploy/docker-compose.yml`.
4. Add the required environment variables from `.env.example`.
5. Add a domain pointing to service `calnode`, container port `3000`.
6. Deploy after the custom image build succeeds.

The app listens on port 3000 inside the container. Do not publish a host port;
route the domain through Dokploy/Traefik. Enable HTTPS on the domain only if your
Dokploy proxy is configured to terminate TLS. If using the existing Cloudflare
Tunnel-to-Traefik HTTP origin pattern, leave Dokploy HTTPS disabled; visitors
still use HTTPS at Cloudflare.

## Required secrets

Generate both values locally and enter them directly into Dokploy:

```bash
openssl rand -hex 32
openssl rand -hex 32
```

Use one for `CALNODE_ENCRYPTION_KEY` and the other for
`CALNODE_RECOVERY_SECRET`. Keep them safe and stable. Losing the encryption key
can make stored credentials inaccessible; the recovery secret is the break-glass
recovery path. Never commit populated environment files.

## Persistent data and backups

The named volume `calnode-data` stores `/data`, including the SQLite database
and key material. Back up the volume and keep a separate secure copy of the
encryption and recovery secrets. The volume must survive image updates and
container replacement.

Email, Google/Microsoft OAuth, LiveKit video, and Litestream backups are optional
integrations and can be configured later. Google/Microsoft OAuth callback URLs
must use the deployed HTTPS host and match the provider console configuration.
