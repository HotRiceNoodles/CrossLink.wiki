**English** · [中文](Upgrade-and-Rollback_zh)

# Upgrade and rollback

Use `scripts/upgrade.sh` to update an install. Do not use a plain `docker compose up --build` for this. It does not back up the database, does not wait for the gateway to become healthy, and cannot undo a failed update.

All commands run from the repository root.

## Commands

| Command | Action |
|---|---|
| `bash scripts/upgrade.sh --check` | Is there a newer version? Changes nothing. |
| `bash scripts/upgrade.sh --status` | What is installed, and what is recorded. |
| `bash scripts/upgrade.sh` | Upgrade the frontend and the gateway. |
| `bash scripts/upgrade.sh --frontend` | Upgrade the dashboard only. Takes no database backup. |
| `bash scripts/upgrade.sh --backend` | Upgrade the gateway only. |
| `bash scripts/upgrade.sh --rollback` | Return to the versions from before the last upgrade. |
| `bash scripts/upgrade.sh --recover-env` | Rebuild a damaged `.env` from the running containers. |

## Upgrade

1. Check for an update. `--check` compares the installed commit with the head of the upstream branch and builds nothing.

   ```bash
   bash scripts/upgrade.sh --check
   ```

   | Exit code | Meaning |
   |---|---|
   | `0` | Up to date. |
   | `10` | An update is available. |
   | `2` | Cannot tell. The upstream is unreachable, or the installed revision is not recorded. |

2. Run the upgrade.

   ```bash
   bash scripts/upgrade.sh
   ```

3. Check that the stack is healthy.

   ```bash
   curl -fsS http://localhost/health
   ```

## What an upgrade does

- **Updates the code.** A local build compiles what is on disk. If the checkout is behind the upstream, the script fast-forwards it first.
- **Builds or pulls the new images** under a staging tag. The running containers are not touched yet.
- **Backs up the configuration** into `backups/`, before the gateway is switched. The newest five backups are kept.
- **Switches the images** and recreates the containers.
- **Waits for the gateway to become healthy.** If it does not, the previous image is restored. The failed container's state and its last 80 log lines are saved to `backups/failed-upgrade-*.log`.

An upgrade never changes passwords, API keys, `.env` or the data volumes.

### Downtime

- **Dashboard.** A brief connection blip.
- **Gateway.** A short outage, because it runs as a single instance. Requests in progress are given up to 60 seconds to finish first. A new version may also run database migrations at startup.

Plan the upgrade for a quiet moment.

### What the backup contains

A new version can change the database schema, and a bad change damages configuration: users, providers, keys and rules. The pre-upgrade backup holds the structure of every table and the data of all configuration tables. It leaves out the data of large tables, such as the usage log.

So the backup is quick and small however much traffic the gateway has served. Restoring it leaves the usage and metric tables empty. It is the recovery for a bad migration, not a substitute for scheduled backups.

| Variable | Effect |
|---|---|
| `CROSSLINK_BACKUP_MODE=full` | Take a complete dump instead. Slower and larger. |
| `CROSSLINK_NO_BACKUP=1` | Skip the backup. Not recommended. |
| `CROSSLINK_KEEP_BACKUPS=<n>` | How many backups to keep. The default is 5. |

## Rollback

Run this when an upgrade succeeded but the new version does not work for you.

```bash
bash scripts/upgrade.sh --rollback
```

It puts back the images from before the last upgrade. Database migrations are written to be compatible with the previous version, so the schema does not need to be rolled back. For the rare case where it does, see [Rollback guide](https://github.com/HotRiceNoodles/CrossLink/blob/main/docs/rollback.md).

## When the script stops

| Message or exit code | Cause | What to do |
|---|---|---|
| Exit `3` | The checkout has local modifications, commits of its own, or is not on a branch. The script does not overwrite work in progress. | Commit or stash your changes, then run it again. `CROSSLINK_NO_FETCH=1` leaves the checkout alone. |
| `.env` is incomplete | The script checks `.env` first and refuses to change anything. | If the containers still run, `bash scripts/upgrade.sh --recover-env` rebuilds it. |
| A second CrossLink stack is found | An install takes a whole host. Two stacks would replace each other's images. | Remove the other stack, or use another host. |
| The script returns at once | The install is already up to date. Nothing is built or restarted. | Run `bash scripts/upgrade.sh --check` to confirm. |

## Repair `.env`

`.env` is the one file that cannot be regenerated. Lose `ENCRYPTION_KEY` and the stored provider keys are unreadable.

If a bad edit or an interrupted write damaged `.env`, and the containers still run, they hold the last good values:

```bash
bash scripts/upgrade.sh --recover-env
```

The command rewrites `.env`, keeps the damaged file as `.env.damaged-<timestamp>`, and never prints a value.

## Other settings

| Variable | Effect |
|---|---|
| `REF=<tag or branch>` | What to install. The default is `main`. |
| `CROSSLINK_NO_PULL=1` | Always build locally. |
| `CROSSLINK_CN=0` | Build with the standard Dockerfiles instead of the ones that use package mirrors. |
| `CROSSLINK_FORCE=1` | Build even when the checkout is behind the upstream. This installs the code that is on disk. |

## Backups you schedule yourself

The pre-upgrade backup does not replace regular backups. All state lives in the PostgreSQL volume and in `.env`. For a nightly dump, see [Backups](https://github.com/HotRiceNoodles/CrossLink/blob/main/docs/deployment.md#backups) in the repository documentation. Back up `.env` on the same schedule and keep it apart from the dumps.
