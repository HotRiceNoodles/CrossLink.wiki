**English** · [中文](Troubleshooting_zh)

# Troubleshooting

Find the stage you are in, then look for your symptom. Each entry gives the cause and the fix. If you cannot find it, see [Where to get help](#where-to-get-help).

Run all commands from the repository root.

## Collect information first

When you ask for help, include the output of the first three commands.

```bash
docker compose --env-file .env -f deployments/docker-compose.prod.yaml ps
docker compose --env-file .env -f deployments/docker-compose.prod.yaml logs --tail=200 gateway
curl -sS http://localhost/health
```

| What you need | Command |
|---|---|
| State of the containers | `docker compose --env-file .env -f deployments/docker-compose.prod.yaml ps` |
| Gateway log | `docker compose --env-file .env -f deployments/docker-compose.prod.yaml logs --tail=200 gateway` |
| Dashboard log | `docker compose --env-file .env -f deployments/docker-compose.prod.yaml logs --tail=100 frontend` |
| Health | `curl -sS http://localhost/health`. The answer should be `{"status":"ok"}`. |
| Is `.env` valid? | `docker compose --env-file .env -f deployments/docker-compose.prod.yaml run --rm --no-deps gateway -preflight` |
| Installed versions | `bash scripts/upgrade.sh --status` |
| A single request | See [First request](First-Request). |

Never post `.env`, API keys or provider keys. Error messages from providers can contain parts of a key. Remove them first.

## Installation and startup

### `No permission for /var/run/docker.sock`

Your user cannot use Docker. Add it to the `docker` group, then log out and back in:

```bash
sudo usermod -aG docker $USER
```

Running the script as root also works.

### `port 80 is already in use by something else`

Another program listens on port 80. The Compose deployment publishes the dashboard on port 80. Find the program with `ss -tlnp` and stop it, or move it to another port.

### `less than 1.2GB RAM detected`

This is a warning, not an error. The installer continues. It means a local image build can run out of memory. The build only happens when the prebuilt images cannot be pulled. Add swap if the build fails.

### The script builds locally instead of pulling

You see `skipping the pull (ghcr.io unreachable) — building locally`. The image registry could not be reached. The script falls back to a local build, which takes several minutes. This is expected on a network that cannot reach `ghcr.io`. See [Restricted networks](Installation#restricted-networks).

### `gateway did not become healthy`

The gateway did not answer within three minutes. Read its log:

```bash
docker compose --env-file .env -f deployments/docker-compose.prod.yaml logs --tail=200 gateway
```

| In the log | Cause | Fix |
|---|---|---|
| `insecure default admin password detected` | `ADMIN_PASSWORD` is missing or is a default value. | Set a strong `ADMIN_PASSWORD` in `.env`, then start the stack again. |
| `insecure default gateway auth key detected` | `GATEWAY_AUTH_KEY` is a default value. | Set `GATEWAY_AUTH_KEY` in `.env`. |
| `Set DB_PASSWORD`, `Set GATEWAY_AUTH_KEY`, `Set JWT_SECRET` or `Set ADMIN_PASSWORD` | A required value is missing from `.env`, or `.env` was not passed to Compose. | Always pass `--env-file .env`. Restore the missing values. |

### `the DB_PASSWORD in .env does not match the existing database volume`

PostgreSQL keeps the password from its **first** start. Changing `DB_PASSWORD` in `.env` later has no effect. The gateway cannot connect and restarts repeatedly.

- **The containers still run.** They hold the original values. Run `bash scripts/upgrade.sh --recover-env`.
- **You know the original password.** Put it back in `.env`.
- **You want to start over.** This erases all data. Stop the stack with `down`, then remove the PostgreSQL volume. In a default install it is called `deployments_pgdata`. Run `docker volume ls` to confirm the name before you remove it.

Deleting the containers and images does not delete the volume.

### The dashboard is unreachable although the gateway is healthy

The frontend container publishes port 80 and starts only after the gateway is healthy. Check that the frontend is running:

```bash
docker compose --env-file .env -f deployments/docker-compose.prod.yaml ps
```

## Sign-in and dashboard

### Login fails with `ADMIN_PASSWORD`

`ADMIN_PASSWORD` sets the password for the first login only. After the password is changed in the dashboard, the database holds it. Editing `.env` does not reset it.

- On a new install, check the value in `.env`. It is the initial password.
- On an install that was used before, use the password set in the dashboard.

### `too many login attempts, please try again later`

There were more than ten failed logins from your address within 15 minutes. Wait 15 minutes, then try again with the right password.

If several people are locked out at the same time although only one of them mistyped a password, CrossLink sees all of them as one address. This happens when another proxy sits in front of the dashboard. Add its address to `TRUSTED_PROXIES` in `.env`.

### The dashboard asks for a new password at the first login

This is intended. Choose a new password to continue.

## Requests to the gateway

Test with `curl` first, as in [First request](First-Request). If `curl` works, the problem is in the client's settings.

### `401` with `authentication_error`

The key is missing, unknown or disabled.

- Send the key in the header `Authorization: Bearer <key>`.
- Use a **gateway key** from CrossLink, which starts with `cl-`. A provider key works only if it was [imported](Migrate-to-CrossLink).
- Copy the key again. A character lost in copying is a common cause.
- Check in the dashboard that the key is enabled and has not expired.

### `429` with `too many failed authentication attempts`

There were more than 20 failed requests with wrong keys from your address within 15 minutes. A client that keeps sending an invalid key causes this. Fix the client, then wait 15 minutes.

### `403` with `permission_error`

The key may not use this model or protocol. In the dashboard, allow the Model Name and the protocol for the key. See [Gateway keys and permissions](API-Keys-and-Permissions).

### The model is not found or not available

The name in the `model` field must be a **Model Name** in CrossLink, not the provider's model ID.

1. List what your key may call:

   ```bash
   curl -sS http://localhost/v1/models -H "Authorization: Bearer $CROSSLINK_API_KEY"
   ```

2. If the model is missing, check that its mapping is enabled in **Providers**.
3. If the model is in the list of mappings but not in the key's list, allow it for the key.

## Providers and the setup wizard

### The wizard says the API key is invalid or expired

The provider rejected the key.

- Copy the key again from the provider's site. A character lost in copying is a common cause.
- Check that the key belongs to the service in the API URL.
- Check that the account is active and has credit.

### The wizard says it cannot connect, or the connection timed out

CrossLink could not reach the API URL.

- Check the URL, including `/v1` where the provider needs it.
- Check that the server can reach the provider. Test it with `curl` from the server.
- See the next entry if the address is on a private network.

### The API URL is refused as an internal address

The message says the address is not in the internal allowlist. CrossLink refuses base URLs that point to private network addresses until you allow them. Follow [Ollama or another model server on your own network](Connect-a-Provider#ollama-or-another-model-server-on-your-own-network).

### The wizard stops with the message that the provider name already exists

Choose another name for the provider. Names are unique.

### The upstream returns an authentication error

CrossLink reached the provider, and the provider rejected its key.

- Open the provider and check the key.
- On a fresh install, the preinstalled **DeepSeek** provider may still have a placeholder as its key. Paste your real key. See [The provider that a fresh install already has](Connect-a-Provider#the-provider-that-a-fresh-install-already-has).
- Check that the key belongs to the service in the base URL.

### `502`, or an upstream error

All providers for the model failed. Check each one:

- the provider key and the account quota;
- the Provider Model ID;
- the base URL.

On the provider, click **Test Connection**.

### A provider receives no traffic for a while

Its circuit breaker is open after failures such as rate limits or an exhausted quota. Open **Providers**. The model is listed under **Runtime Circuits** with state `Open`. It depends on the failure:

- A rate limit or a server error opens the circuit only after repeated failures, for a shorter time.
- An exhausted quota or an invalid key opens it at once, for about 30 minutes.

Fix the cause at the provider. CrossLink tests the provider again when the cooldown ends. See [Routing and failover](Routing-and-Failover).

### `429` with `rate_limit_error`, `budget_exceeded` or a quota message

The key reached a limit set on it: requests or tokens per minute, a spending limit, or a number of calls. Raise or remove the limit on the key.

### `413 Request Entity Too Large`

CrossLink accepts up to 10 MB for `/v1/` requests and 50 MB for other endpoints.

If the rejected request does not appear in the dashboard, a reverse proxy in front of CrossLink rejected it before it arrived. Nginx allows 1 MB by default. Set `client_max_body_size` to match in your own proxy.

### Long requests are cut off

A reverse proxy of your own may time out. The nginx configuration shipped with CrossLink waits 900 seconds. Check `proxy_read_timeout` in your proxy.

### Streaming output arrives late or not at all

A proxy between the client and CrossLink buffers the response. Turn off response buffering. The shipped configuration uses `proxy_buffering off`.

### `stream_interrupted`

The provider's stream ended before it was complete. The output before the error is incomplete. Send the request again. If it keeps happening, check the provider.

### All users share one login limit or rate limit

CrossLink sees every client as the address of the proxy in front of it. Set `TRUSTED_PROXIES` in `.env` to the addresses of the proxies you trust. The default covers Docker's own address range.

## Upgrade

### The upgrade stops with exit code `3`

The checkout has local modifications, commits of its own, or is not on a branch. The script does not overwrite them. Commit or stash your changes. A source tree without `.git` cannot be updated this way.

### `.env` is incomplete

The script checks `.env` before it changes anything. Run `bash scripts/upgrade.sh --recover-env` while the containers still run.

### The new version does not start

The script restores the previous image by itself. Read the cause in `backups/failed-upgrade-*.log`.

### The script finds a second CrossLink stack

A host can run one install. Two stacks would replace each other's images. Remove one of them.

More on this topic is in [Upgrade and rollback](Upgrade-and-Rollback).

## Where to get help

- **A question or an idea.** Open a [Discussion](https://github.com/HotRiceNoodles/CrossLink/discussions).
- **A bug.** [Open an issue](https://github.com/HotRiceNoodles/CrossLink/issues/new/choose) and use the bug report template. Attach the output of the commands at the top of this page.
- **A security problem.** Do not open a public issue. Follow [SECURITY.md](https://github.com/HotRiceNoodles/CrossLink/blob/main/SECURITY.md).
