**English** · [中文](Installation_zh)

# Installation

This page installs CrossLink on a fresh Linux machine with the installer script. For manual Docker Compose, building from source, systemd, nginx and Caddy, see [Deployment](https://github.com/HotRiceNoodles/CrossLink/blob/main/docs/deployment.md) in the repository.

## What you need

- Linux with Git, Bash and `curl`.
- Docker Engine 23 or later and Docker Compose v2.
- Permission to run Docker. `docker info` must work without an error.
- **Port 80 free** on the host. The Compose deployment publishes the dashboard on port 80.
- A provider key is optional. The built-in demo works without one. See [First request](First-Request).

CrossLink runs as four containers: the gateway, the frontend (the dashboard, served by nginx), PostgreSQL and Redis. Compose starts PostgreSQL and Redis for you.

## Install

```bash
git clone https://github.com/HotRiceNoodles/CrossLink.git
cd CrossLink
bash scripts/install.sh
curl -fsS http://localhost/health
```

The script does the following:

1. Checks Docker, the Docker permission and port 80.
2. Gets the images. It pulls prebuilt images from `ghcr.io`. If the registry is unreachable, it builds the images locally instead, which takes longer and needs more memory.
3. Writes `.env`. It asks for:
   - the deployment shape. Accept the default, `docker`;
   - a database password and a Redis password;
   - the admin password. Leave it blank to generate one;
   - the statistics timezone, the gateway URL, the billing currency and the cryptography standard.
4. Starts the stack and waits up to three minutes for the gateway to become healthy.
5. Writes `.crosslink-state`, which records the installed versions. `scripts/upgrade.sh` reads it.

The health check should print `{"status":"ok"}`.

All later commands in this wiki run from the repository root, in the same shell session.

## Sign in

Open `http://localhost`. Sign in as `admin` with `ADMIN_PASSWORD` from `.env`. Change the password when the dashboard asks you to.

`ADMIN_PASSWORD` sets the password for the first login only. After you change it in the dashboard, the database holds the password. Editing `.env` later does not reset it.

## Back up `.env`

Keep a copy of `.env` in a safe place, separate from the server. Provider keys are encrypted with `ENCRYPTION_KEY`. If that key is lost, the stored provider keys cannot be recovered.

## Before you open CrossLink to others

The stack serves HTTP on port 80, without TLS. Run it in a trusted network until you put a reverse proxy with HTTPS in front of it. See [Reverse proxy](https://github.com/HotRiceNoodles/CrossLink/blob/main/docs/deployment.md#reverse-proxy).

## Installer options

Set a variable in front of the command, for example `REF=<tag> bash scripts/install.sh`.

| Variable | Effect |
|---|---|
| `REF=<tag>` | Install a release tag from `ghcr.io` instead of `main`. |
| `CROSSLINK_NO_PULL=1` | Never pull. Always build locally. |
| `CROSSLINK_IMAGE_TAG=<tag>` | Use an image that is already loaded on this host. Load it first with `docker load`. This is the offline install. |
| `CROSSLINK_CN=0` | Build with the standard Dockerfiles instead of the ones that use package mirrors. |
| `CROSSLINK_SOURCE_COMMIT=<sha>` | For a source tree without `.git`, such as a tarball. Records which commit it came from. |

## Run the installer again

- **`.env` exists.** The script reuses it and checks that `DB_PASSWORD` matches the existing database.
- **`.env` is missing, but a database volume exists.** The script asks whether to wipe the volume. Answer `N` unless you intend to erase everything. Without a terminal, it stops instead of asking.
- **To update an existing install,** do not run `install.sh`. Use `scripts/upgrade.sh`. See [Upgrade and rollback](Upgrade-and-Rollback).

## Install without a terminal

The prompts need a terminal. On an automated host, generate `.env` yourself:

```bash
docker run --rm \
  -e INIT_DB_PASSWORD=<database password> \
  -e INIT_REDIS_PASSWORD=<redis password> \
  -e INIT_ADMIN_PASSWORD=<admin password> \
  crosslink:local init -out - --non-interactive --shape docker > .env

docker compose --env-file .env -f deployments/docker-compose.prod.yaml up -d
```

`crosslink:local` must exist first. The installer creates it, or pull and tag the image yourself:

```bash
docker pull ghcr.io/hotricenoodles/crosslink:main
docker tag ghcr.io/hotricenoodles/crosslink:main crosslink:local
```

Compose refuses to start until `.env` defines `DB_PASSWORD`, `GATEWAY_AUTH_KEY`, `JWT_SECRET` and `ADMIN_PASSWORD`. `INIT_BILLING_CURRENCY` and `INIT_CRYPTO_MODE` are optional. The full list is in the header of `scripts/install.sh` and in `internal/install`.

## Single-node deployment

The installer deploys CrossLink on one host. Everything runs in Docker Compose on that machine. There is no separate database or cache to set up.

### What runs on the host

| Container | Role | Notes |
|---|---|---|
| `gateway` | The CrossLink gateway and its admin API. | Not published. Only the frontend reaches it. |
| `frontend` | The dashboard, served by nginx. It proxies API requests to the gateway. | The only published port: 80. |
| `postgres` | PostgreSQL 16. Holds users, providers, keys and usage. | |
| `redis` | Redis 7. Holds the response cache and routing state. | |

Compose starts them in order. PostgreSQL and Redis start first, then the gateway after they are healthy, then the frontend after the gateway is healthy. All four restart by themselves after a crash or a reboot.

### Where the data lives

| Data | Location |
|---|---|
| Users, providers, keys, usage history | Docker volume `pgdata` |
| Gateway runtime state | Docker volume `gateway-data` |
| Passwords and keys, including `ENCRYPTION_KEY` | `.env` in the repository directory |
| Installed versions | `.crosslink-state` in the repository directory |

The two volumes survive when the containers are removed. Back up `pgdata` and `.env` together. See [Backups you schedule yourself](Upgrade-and-Rollback#backups-you-schedule-yourself).

### Resources

Each service has a memory limit, which you can change in `.env`:

| Variable in `.env` | Service | Default |
|---|---|---|
| `GATEWAY_MEM_LIMIT` | gateway | `1g` |
| `POSTGRES_MEM_LIMIT` | postgres | `1g` |
| `REDIS_MEM_LIMIT` | redis | `384m` |
| `FRONTEND_MEM_LIMIT` | frontend | `256m` |

The defaults add up to about 2.6 GB, on top of what the operating system needs. Container logs rotate by themselves, so they do not fill the disk.

Apply a change in `.env` by starting the stack again:

```bash
docker compose --env-file .env -f deployments/docker-compose.prod.yaml up -d
```

### Start, stop and inspect

All commands use the same prefix:

```bash
docker compose --env-file .env -f deployments/docker-compose.prod.yaml
```

| Followed by | Action |
|---|---|
| `ps` | Show the containers and their state. |
| `logs --tail=200 gateway` | Read the gateway log. |
| `up -d` | Start the stack, or apply a change in `.env`. |
| `down` | Stop the stack. Containers are removed. The volumes and all data stay. |

Do not add `-v` to `down`. It deletes the volumes, including the database.

### One install per host

A host runs one CrossLink install. Two installs would share image tags and replace each other's images. For a second installation, use another host.

## Restricted networks

CrossLink needs to reach `github.com` to clone, `ghcr.io` to pull images and, for local builds, the Go and npm package sources.

- **Clone fails.** Clone through an accelerator you trust, for example `git clone https://gh-proxy.com/https://github.com/HotRiceNoodles/CrossLink.git`.
- **Images are not pulled.** The script falls back to a local build by itself. Local builds use Dockerfiles with package mirrors by default, so nothing needs to be configured.
- **Base images time out during a build.** Configure a registry mirror in `/etc/docker/daemon.json`.

## Next steps

- [Connect a provider](Connect-a-Provider)
- [First request](First-Request)
- [Troubleshooting](Troubleshooting), if the install did not finish
