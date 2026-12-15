# Manage a Docker installation

**Using Desktop?** Follow [Desktop backups and updates](https://github.com/kinouzero/canabicultarr/wiki/desktop#keep-a-backup). Desktop and Docker use different backup formats.

[Check startup](#check-health-and-logs) · [Update](#update-safely) · [Back up and restore](#back-up-and-restore) · [Troubleshooting](#troubleshooting)

The production Compose file runs the interface, API, scheduler, queue worker and optional MQTT receiver in one supervised `app` service. PostgreSQL and Redis are separate. The optional `storage` profile adds RustFS. Use `compose.dev.yaml` only for development.

## Check health and logs

```sh
docker compose ps
curl --fail http://localhost:8420/up
docker compose logs --tail=100 app
docker compose exec app php artisan migrate:status
docker compose exec app php artisan queue:failed
```

Adjust the health-check URL to your configured public port. `/up` checks application availability; it does not prove every provider, queue or storage destination works. Inspect Integrations → Diagnostics and saved connection tests for those boundaries. Keep logs private; do not publish environment dumps or setup tokens with a support request.

## PostgreSQL 18 volume layout

When adapting the Compose file to another stack manager, mount the PostgreSQL data volume or bind directory at `/var/lib/postgresql`. The bundled PostgreSQL 18 image stores its cluster under `/var/lib/postgresql/18/docker`.

```yaml
volumes:
  - /your/persistent/database-directory:/var/lib/postgresql
```

The old container target `/var/lib/postgresql/data` is rejected by the PostgreSQL 18 entrypoint, including on a fresh installation with an empty legacy mount. Keep the host directory and correct the container target; do not delete the volume or directory to fix the mount. Recreate only the affected database service after reviewing the change.

If the directory contains an existing cluster, inspect its `PG_VERSION` and back it up before proceeding. Correcting a mount is not a PostgreSQL major-version upgrade; an older cluster needs a supported migration. See the [official entrypoint checks](https://github.com/docker-library/postgres/blob/master/docker-entrypoint.sh).

## Update safely

1. Back up the database, private file storage, configuration and application key.
2. Review the new version's migrations and configuration examples.
3. Build and replace the app container. By default it applies pending migrations before starting its services.

```sh
docker compose build app
docker compose up -d app
```

Set `APP_AUTO_MIGRATE=false` for a controlled manual rollout; run `docker compose run --rm --no-deps app php artisan migrate --force --no-interaction` before starting the new app version. Automatic startup never runs `migrate:fresh`, rollback or seeders. Database connection attempts and migration-lock waits are retried up to 30 times with two-second pauses; migration errors stop startup immediately. The image healthcheck allows a two-minute initialization grace period. The migration lock uses the configured shared cache; when cache storage itself uses the database, initialization uses the persistent file-cache lock so it does not require cache tables before migrations.

For a migration that requires downtime, use Laravel maintenance mode and schedule a maintenance window rather than allowing mixed-schema writes. Verify sign-in, a representative record, a private file and queue processing afterward. Do not regenerate the application key. A code rollback alone cannot undo a schema/data migration safely.

## Back up and restore

The application can create an encrypted backup of PostgreSQL, the effective runtime configuration (including the original `APP_KEY`), and the original files referenced in the database. The same PostgreSQL snapshot is used for the dump and the document list. Originals are read from their local disk or S3 bucket and checked against the stored SHA-256 hash. Regeneratable thumbnails, temporary exports, logs, and Redis state are outside the archive.

### Enable scheduled backups

On a trusted machine with [age](https://github.com/FiloSottile/age), create a recovery identity with `age-keygen -o canabicultarr-recovery.key`. Save the private file separately from the server and the backups. Set the public recipient (starts with `age1`) in the application's `.env`.

| Variable | Purpose and default |
| --- | --- |
| `BACKUP_ENABLED` | Enable the scheduler entry. The application scheduler must be running. Defaults to `false`. |
| `BACKUP_RECIPIENT` | Public age recipient **required** for both scheduled and manual backups. |
| `BACKUP_FREQUENCY` | Use `daily` or `weekly`. Defaults to `daily`. |
| `BACKUP_DAY` | Weekly day, Sunday (0) through Saturday (6). Defaults to `0`. |
| `BACKUP_TIME` | Time in 24-hour HH:MM format. Defaults to `02:00`. |
| `BACKUP_TIMEZONE` | IANA timezone, for example `Europe/Paris`. Defaults to `UTC`. |
| `BACKUP_KEEP` | Number of successful archives retained in the chosen directory. Defaults to `14`. |
| `BACKUP_PATH` | Private, writable destination in the app container. Defaults to `/var/www/html/storage/app/backups`. |
| `BACKUP_CONFIG_FILE` | Optional extra dotenv file, mounted read-only and readable by the app worker. Unset by default. |

The application records variables documented in `.env.example` in an encrypted `runtime-config.json`. To capture your original deployment dotenv file as well, mount it read-only and set `BACKUP_CONFIG_FILE` to its container path. The archive then includes it as `instance.env`. Keep any other deployment files, such as Compose overrides or TLS certificates, with your infrastructure backups.

The default archive directory is in the persistent app volume. To write to an external filesystem, mount a private writable directory at `/backups` and set `BACKUP_PATH=/backups`. Use a dedicated directory for each instance. Copy encrypted archives off the host for recovery after disk failure. The worker needs temporary space for the database dump and one staged copy of the originals in addition to the final encrypted archive.

Recreate the app to apply the environment. Run a manual backup and check the logs before relying on the schedule.

```sh
docker compose exec --user www-data app php artisan backup:create
docker compose logs app
```

A failed backup leaves the previous successful archives in place. A completed archive is published atomically before retention is applied. The scheduler uses wall-clock time, so a missed run while the app is stopped can be replaced with a manual backup.

During a backup, the worker stages unencrypted files in a private temporary directory. If the process stops abruptly, leave the matching `.tar.age.part` file in place. The next run locks the same destination and uses that marker to remove incomplete work before starting a new snapshot. Run the backup with the same worker account, destination path and temporary filesystem. A linked work directory stops cleanup. Investigate it before retrying. Only completed `.tar.age` files are restorable.

### Restore into an isolated instance

1. Create a private restore directory. Decrypt and extract there, using a recovery key whose public recipient matches the archive.

   ```sh
   umask 077
   mkdir -p recovery/extracted
   age --decrypt -i canabicultarr-recovery.key -o recovery/backup.tar /path/to/backup.tar.age
   tar -xf recovery/backup.tar -C recovery/extracted
   ```

2. Prepare the isolated deployment's `.env` using the archived configuration. Preserve the original `APP_KEY` and any `APP_PREVIOUS_KEYS`. Update the URL, database and object-storage destination so the restore stays isolated. Keep its scheduler, outbound integrations and notifications disabled until they are reviewed.
3. Start an empty target PostgreSQL database without starting the app. Use a compatible PostgreSQL and TimescaleDB version as recorded in `manifest.json`. With bundled TimescaleDB, run the following from the **isolated** Compose project. On plain PostgreSQL, skip the extension and the two TimescaleDB calls.

   ```sh
   docker compose up -d --wait postgres
   docker compose exec -T postgres sh -ec '
     psql -X -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
       -c "CREATE EXTENSION IF NOT EXISTS timescaledb;" \
       -c "SELECT timescaledb_pre_restore();"
   '
   docker compose exec -T postgres sh -ec '
     pg_restore --exit-on-error --no-owner --no-privileges -U "$POSTGRES_USER" -d "$POSTGRES_DB"
   ' < recovery/extracted/database.dump
   docker compose exec -T postgres sh -ec '
     psql -X -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
       -c "SELECT timescaledb_post_restore();"
   '
   ```

4. If present, copy the contents of `files/documents/` into the target's `storage/app/documents/` volume directory, keeping the subpaths and giving the app worker access. Copy the contents of `files/documents_s3/` to the chosen private bucket, preserving the object keys relative to that directory. Restore both when both directories exist.
5. Start the isolated app and verify sign-in, record counts, private downloads and decrypted connection settings before any cutover. Remove the temporary plaintext restore files after verification.

Redis contains cache, queues and UI preferences. Starting it empty loses pending work and cached preferences, even though PostgreSQL business records remain. Preserve Redis with your infrastructure backup if you need that state.

For details on restoring hypertables, see the [TimescaleDB logical backup and restore guide](https://www.tigerdata.com/docs/deploy/self-hosted/backup-and-restore/logical-backup).

## Queue and scheduler

Workers are part of `app`. Supervisor runs independent `queue` (identity mail, controls and default jobs), `integrations`, and `exports` workers, so a long export cannot occupy the collection worker. `APP_QUEUE_WORKER_ENABLED` controls all three. The persistent `pump-timers` process checks durable stop deadlines once per second and restarts hourly; `APP_SCHEDULER_ENABLED` controls it alongside the periodic scheduler. `php artisan pumps:stop-due` remains available for a deliberate one-shot run; never run it against real pumps as a diagnostic. Optional process switches are documented in `.env.example`. Disabling scheduling stops periodic dispatch/evaluation; disabling the queue worker leaves mail, collection and large exports pending. Provider collection is bounded and asynchronous: acceptance of a collection request is not a measurement result.

Increasing concurrency requires database, storage and memory budgeting. Retrying a queued job that sends messages or operates an external boundary deserves review; never blindly retry all failed work to clear a dashboard.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Browser cannot connect | Docker/VM running, app port, Compose health and reverse proxy |
| Page stays on loading | Browser console/network, asset requests, API response, app logs and migration status |
| Wrong internal hostname after login | `APP_URL`, OIDC callback and reverse-proxy URL use the browser-facing host |
| Cannot sign in after setup | Activation email, account status, selected auth method and clock |
| Activation email/export never arrives | Queue worker, mail connection, failed jobs and expiration |
| UI field cannot be edited | A nonempty environment value owns that setting |
| Connection test works but no measurements | Import/link enablement, valid numeric state, interval, queue and last collection |
| Homebridge discovers nothing | Homebridge UI Accessories page and Accessory Control |
| Private image/download fails | Document access, original storage destination, credentials, bucket and restored key |
| Expected records are missing | Site selection, active/awaiting scope, saved filters, archive state and permissions |

Never use `docker compose down --volumes` as a repair step on an instance you want to preserve. Normal stop/start and environment recreation do not require deleting data volumes.

## Container images and releases

Publication runs **only when a version tag is pushed**, for example `v0.2.0`. The tag must match `frontend/package.json` and point to the tested commit. The CI runs all checks on that tag; the publication job depends on every check succeeding. Pushes to `master`, pull requests and manual branch runs never publish. After success, the job builds the `runtime` target for Linux AMD64 and ARM64 and pushes it to both GHCR and Docker Hub before publishing the GitHub release.

When changing the version, run `npm --prefix frontend version <version> --no-git-tag-version` from the repository root to update the manifest, lockfile, and Compose image together. If you edit the manifests directly, run `python3 scripts/release-metadata.py --sync-compose` to update the image reference. Commit those files and push the matching `v<version>` tag. Release preflight rejects a mismatched Compose pin, a conflicting tag, or an existing draft. Lightweight and annotated tags are supported.

To republish the current version, set the repository Actions variable `REPUBLISH_RELEASE_SHA` to the full commit SHA approved for republication, then push the version tag pointing to that commit. The publication job requires that exact approval to replace an existing release. It updates both registry tags and replaces the five GitHub installers and checksums after CI passes. Clear the variable after confirming the replacement. An immutable release cannot be republished. Re-running a failed publication can retry the same tested version while the approval remains in place.

Images are named `ghcr.io/kinouzero/canabicultarr` and `<Docker Hub account>/canabicultarr`. Both receive the exact version and `sha-<12-character commit>` tags. Stable releases also receive `latest`. The release notes contain the exact pull commands.

Repository Actions configuration:

- `DOCKERHUB_TOKEN`: a Docker Hub access token with write access, stored as an Actions secret.
- `DOCKERHUB_USERNAME`: the Docker Hub account or organization, stored as an Actions variable or secret.
- GHCR uses the workflow's short-lived `GITHUB_TOKEN`, limited to package publication and release creation in the publication job.

The Docker Hub repository must permit the configured account to publish. When publishing a GHCR package for the first time, check its package visibility and set it to public if anonymous pulls are required; GitHub repository visibility alone does not guarantee package visibility.

Use the Compose file from the release tag you want to install. It defaults to the GHCR image pinned to that exact version. Copy `.env.example` to `.env` and configure the database password, public URL, and authentication. Set `APP_IMAGE` only when choosing a different image, such as the equivalent Docker Hub tag.

The current source uses container port `8420`. On a shared Docker network, point the reverse proxy directly at the service on port `8420`. If the proxy connects through the host, use the configured `APP_PORT`.

Prepare the image and a missing application key without rebuilding from source:

```sh
sh scripts/bootstrap.sh
docker compose up -d
```

The existing local files, database and Redis remain external to the application image. To update, take the Compose file from the new release, run `docker compose pull app`, then `docker compose up -d app`, with pending migrations applied before services start unless automatic initialization is explicitly disabled. Keep the existing application key and backups.
