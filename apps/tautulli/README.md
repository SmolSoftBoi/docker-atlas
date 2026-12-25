# Tautulli

[Tautulli](https://tautulli.com/) monitors Plex Media Server activity, watch history, library statistics and notifications. This standalone entry follows the [upstream Docker installation guide](https://github.com/Tautulli/Tautulli/wiki/Installation) with portable storage and a loopback-only web interface.

## What it includes

- One official Tautulli container with a dedicated application bridge network.
- Persistent local configuration and database storage at `/config`.
- Configurable host port, service UID/GID and timezone. No Docker socket, privileged mode, host networking or automatic updates.

## Requirements

- Docker Engine and Docker Compose v2; verify the selected image tag supports your architecture.
- A reachable, authorised Plex Media Server and a Plex account with the appropriate access.
- A dedicated local data directory owned by the intended service UID/GID; use storage with reliable file locking. The container's `/config` holds credentials and private history.

## Setup (new deployments only)

```bash
cd apps/tautulli
cp .env.example .env
chmod 600 .env
# Review PUID, PGID, DATA_ROOT, TAUTULLI_IMAGE, and BIND_ADDRESS.
# For the default DATA_ROOT only:
mkdir -p data
chmod 700 data
# Ensure the data directory belongs to the chosen numeric UID/GID.
# Create and secure the custom directory instead if DATA_ROOT is overridden.
docker compose --env-file .env config --quiet
docker compose up -d
```

Open `http://127.0.0.1:8181` on the Docker host or through an authorised SSH tunnel. Complete onboarding, enable strong administrator authentication and connect to Plex from within the application. Use the actual Plex address reachable from the container, not `localhost` unless Plex is in that container. The standalone template does not manage Plex itself.

For an existing installation, do **not** copy the example over its site-local `.env`, move data, adopt the container, or run the setup commands. Compare the original effective configuration first, including identity, mounts, permissions, networks, image and binding. Use a separate reviewed host configuration; the portable template is not a replacement for an existing custom deployment.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `TAUTULLI_IMAGE` | `ghcr.io/tautulli/tautulli:latest` | Official image; use an approved version or digest for controlled deployments. |
| `BIND_ADDRESS` | `127.0.0.1` | Host bind address; preserve loopback unless a reviewed access design needs otherwise. |
| `TAUTULLI_PORT` | `8181` | Host TCP port. |
| `DATA_ROOT` | `./data` | Local directory mapped directly to `/config`. |
| `PUID`, `PGID` | `1000`, `1000` | Numeric service UID/GID; match data ownership. |
| `TZ` | `Europe/London` | IANA timezone. |

## Plex and notification integration

Configure the Plex connection and authentication in Tautulli's setup/settings flow. Keep the Plex URL private where appropriate; never put real Plex tokens, API keys, notification credentials or database files in Git, examples or validation logs. Protect the Tautulli API key too. Use a reachable private Plex endpoint and test connection to the intended server. Notification destinations are configured in the application; review what activity data they send and test only an authorised recipient.

For a shared media stack, join an explicitly managed external network through a reviewed host override if needed, retaining the `app` network and selecting an unambiguous Plex address. A Plex logs bind is not included in this standalone entry; if a particular deployment needs one, document its purpose and mount only the required directory read-only. Avoid adding unrelated media folders or theme scripts by default.

## Ports, volumes and networking

| Host | Container | Purpose |
|---|---|---|
| `127.0.0.1:8181` (default) | `8181/tcp` | Web UI and API. |
| `${DATA_ROOT:-./data}` | `/config` | Persistent state, databases and settings (read/write). |

The local `app` bridge supports outbound connections to Plex and authorised notification providers. A proxy on the host can access the loopback port. For a containerised proxy, use an explicitly reviewed shared network and target `http://tautulli:8181` instead of the proxy's own loopback. Use HTTPS and restrict access to the application/API. Do not expose the setup or administrator interface directly to the internet.

## Security and maintenance

- No additional privileges, host networking or Docker socket access is requested. The upstream image uses its own startup logic and user/group settings; do not assume it can run with arbitrary capability or read-only filesystem restrictions without testing.
- Keep data, backups and actual `.env` files private. Custom directories should be outside the checkout or covered by explicit local ignore rules.
- The default `latest` tag is a moving reference, not an immutable version. Pin a reviewed tag or digest before controlled updates and preserve the deployed image and matching application data for rollback.

## Backup and restore

Arrange a maintenance window. Record the deployed image digest, project name, data directory, UID/GID and permissions without recording tokens. Stop Tautulli and make an application-consistent backup of the entire `/config` directory (including hidden and database sidecar files) using a private, permission-preserving backup mechanism. Store an independent copy; never commit the backup.

Restore into a separate local directory first, retaining ownership and permissions and using the recorded image digest. For an isolated runtime test, use a different project name and unused loopback port; do not point the test at live config or send real notifications. Confirm login, database integrity, expected history and Plex connectivity; keep notification agents disabled or isolated during testing. Only replace live state after review, and retain the previous directory and image for rollback.

## Update

Use the [upstream release notes](https://github.com/Tautulli/Tautulli/releases) to review compatibility, particularly database changes. Complete a consistent backup and verify its recovery first. In the approved window update the image reference, pull the reviewed version, recreate only this app and verify health, login, Plex connectivity, history and authorised notifications. Roll back using the matched previous image and backup if necessary; do not downgrade against migrated data.

## Validate

```bash
docker compose config --quiet
docker compose --env-file .env.example config --quiet
docker compose config --profiles
```

No profiles are defined. Before promotion from `draft`, test an isolated deployment with an unused loopback port, dedicated storage, a non-production Plex connection, UI authentication, restart persistence, and backup/restore. Verify the selected image architecture and runtime health. This standalone catalogue template intentionally omits site-specific network names, mounts and themes; it has not yet been independently runtime-tested.

### Validation evidence (25 December 2026)

Compose v5.8.1 configuration validation passed with defaults, `.env.example`, and a custom data path containing spaces. Rendered configuration assertions confirmed loopback TCP 8181, the single `/config` mount and app network, and no privileged mode. All catalogue Compose files and available profiles also passed local configuration validation. These are configuration-only tests; no image pull, standalone runtime or backup restore was attempted. The entry remains `draft` until the independent runtime checks above pass.
