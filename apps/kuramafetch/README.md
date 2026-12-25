# KuramaFetch

[KuramaFetch](https://github.com/SmolSoftBoi/KuramaFetch) is a private, self-hosted Usenet header indexer offering search, bounded NNTP scanning and a Newznab API. This entry pins the verified **0.2.0-rc1** image manifest (not a stable release). Demo records are synthetic; the application does not fetch article bodies.

## What it includes

- One non-root container with its built-in HTTP health check.
- A project-scoped named volume for the SQLite index and cursors.
- An isolated bridge network with outbound TLS NNTP access; no shared services or automatic scans.

## Requirements and setup

Docker Engine and Compose v2; AMD64 or ARM64; authorised access to the private GHCR package. Use a package-read credential in the Docker credential store, never in Compose or Git. See the [upstream RC instructions](https://github.com/SmolSoftBoi/KuramaFetch/blob/develop/v0.2/README.md).

```bash
docker login ghcr.io -u YOUR_GITHUB_USERNAME
cp .env.example .env
chmod 600 .env
python3 -c 'import secrets; print(secrets.token_urlsafe(32)); print(secrets.token_urlsafe(32))'
# Enter the two distinct values into .env locally.
docker compose config --quiet
docker compose pull
docker compose up -d --no-build
docker compose ps
```

Open http://127.0.0.1:8080 and sign in as `admin` with your configured password. Check synthetic demo results. For remote administration use a trusted HTTPS proxy or an authorised SSH port-forward; do not expose plain HTTP to the internet. Keep secrets out of logs and Git. The app refuses to start without distinct strong admin/API values.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `KURAMA_IMAGE` | pinned RC1 manifest | Exact image; change only after review. |
| `BIND_ADDRESS` / `KURAMA_HOST_PORT` | 127.0.0.1 / 8080 | Local host binding and port. |
| `KURAMA_BASE_URL` | http://localhost:8080 | Actual client origin for generated links; adjust when changing port/proxy. |
| `TZ` | Europe/London | Timezone. |
| `KURAMA_ADMIN_PASSWORD` / `KURAMA_API_KEY` | required | Distinct random values (at least 16/32 characters). |
| `KURAMA_DEMO` | 1 | Synthetic demo mode. |
| `NNTP_HOST` / `NNTP_PORT` / `NNTP_TLS` | blank / 563 / 1 | Provider endpoint; keep verified TLS. |
| `NNTP_USERNAME` / `NNTP_PASSWORD` | blank | Provider login; both or neither. |
| `KURAMA_PROVIDERS_JSON` | blank | Alternative named-provider list, not combined with single-provider credentials. |
| `KURAMA_GROUPS` | blank | Explicit authorised group:category pairs. |
| `KURAMA_BATCH` | 25 | Maximum article-number range per group/batch. |
| `KURAMA_SCAN_INTERVAL` / `KURAMA_BACKFILL_INTERVAL` | 0 / 0 | Manual-only by default. |

If credentials contain shell/Compose special characters, use single-quoted literal values in the local .env file (per Compose dotenv syntax); do not source that file into a shell. Do not print rendered Compose configuration with real secrets.

### Live mode

Use a separate project and private environment file, e.g. `docker compose --env-file .env.live -p kuramafetch-live up -d`; stop the demo or assign a different free port and matching base URL. This creates a separate named index volume. Set `KURAMA_DEMO=0` and configure an authorised verified-TLS provider and explicit groups. Test connection in the admin dashboard before running a single bounded scan. Start with a generic test group if offered by the provider. Leave both scheduler intervals at zero until acceptance succeeds. Never reuse the demo database for live data. Do not attach another app's configuration directory or credentials to the long-running service.

## Ports, volumes and network

| Resource | Purpose |
|---|---|
| 127.0.0.1:8080 → 8080/tcp | Admin UI, health and Newznab API. |
| `index-data` → /data | Complete SQLite database and sidecars; back up. |
| `app` bridge | Isolated app networking; outbound provider/registry traffic as applicable. |

## Security notes

The image runs as UID/GID 10001, uses a read-only root filesystem, drops all capabilities, and grants no additional privileges. Only the dedicated index volume is writable persistently. Docker administrators can inspect environment variables, so restrict host access. For remote clients configure HTTPS, access controls and rate limiting; no proxy or public exposure is enabled here. Treat .env, index data and backups as private. Use only authorised newsgroups and lawful files.

## Backup, restore and updates

Before upgrading, record the image's exact digest, copy the private .env and any local overrides to protected backup storage, and stop the project. Back up the entire project-scoped volume (not just the database while running); use a trusted volume-backup tool or a temporary container with no network and a read-only source volume. Preserve numeric UID/GID and verify the archive. Restart the original project after the backup.

Restore into a separate empty project volume using the recorded digest and configuration. Preserve ownership (10001:10001), start the restored project on a separate free loopback port, verify health, authenticated search and cursor state. Keep the original data intact until restore has passed. Never run `docker compose down -v` against a project whose state you intend to keep.

For upgrades, read upstream release/migration notes, back up first, change `KURAMA_IMAGE` to the new verified digest, then `docker compose pull` and `docker compose up -d --no-build`. For rollback restore the pre-upgrade volume and matching image together, not just the previous image.

## Validation and review

```bash
docker compose config --quiet
docker compose --env-file .env.example config --quiet
docker compose config --profiles
```

No profiles are required. Configuration validation succeeds even without secrets; runtime enforces them. Upstream [CI run 51814670766](https://github.com/SmolSoftBoi/KuramaFetch/actions/runs/51814670766) verified image pull-back/startup, health and API/NZB smoke tests on AMD64 and ARM64. This catalogue definition still requires its own deployment verification. Live acceptance on Hellmouth reached the provider via TLS but authentication was rejected; group/overview checks and stable release are pending. Keep the catalogue in draft until further review.
