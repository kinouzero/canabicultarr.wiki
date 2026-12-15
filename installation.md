# Install Canabicultarr

- **On your own computer** — [Use the Desktop installer](https://github.com/kinouzero/canabicultarr/wiki/desktop). It includes a setup assistant for Mac, Windows, and Linux.
- **On a phone** — [Open an existing installation](#install-on-a-phone).
- **On a server** — [Use Docker Compose](#prepare-configuration). Already installed? [Look up a setting](#required-and-optional-variables) or [update and back up your installation](https://github.com/kinouzero/canabicultarr/wiki/deployment).

## Install on a phone

Your phone uses the same records as your computer. For Desktop, [enable phone access](https://github.com/kinouzero/canabicultarr/wiki/desktop#connect-a-phone) first. If someone else runs the app, ask them for its HTTPS address.

Open that address in the phone’s browser. For a local installation, join the same network. Check that you see the sign-in page without a certificate warning.

- **iPhone or iPad** — In Safari, choose **Share → Add to Home Screen** and enable **Open as Web App** when offered. [Apple’s instructions](https://support.apple.com/guide/iphone/open-as-web-app-iphea86e5236/ios)
- **Android** — In the browser menu, choose **Install app** or **Add to Home Screen**. [Chrome instructions](https://support.google.com/chrome/answer/9658361?co=GENIE.Platform%3DAndroid&hl=en)

Open the new icon and sign in with your existing account. You can also keep using the browser.

**Going offline?** While connected, [pair the phone](https://github.com/kinouzero/canabicultarr/wiki/accounts#pair-a-phone) and [save an offline copy](https://github.com/kinouzero/canabicultarr/wiki/accounts#save-sites-and-plants-for-offline-use). The icon alone doesn’t save your records. Device commands require a live connection.

## Prepare configuration

### Get the server files

Use this route if you manage a server. You need Docker with the Compose plugin, a shell, and either an outgoing mail service or an existing sign-in provider. The included configuration runs the app, database, and Redis. Files are stored locally by default.

Download and extract **Source code (zip)** from the [release you want to install](https://github.com/kinouzero/canabicultarr/releases). Open a terminal in the folder containing `compose.yaml` and `scripts/`. For a **new** installation only, make a private copy of the settings file.

```sh
cp .env.example .env
```

Open `.env` in a text editor. Show hidden files if necessary. Keep this file private and preserve it across upgrades.

1. Replace the sample **DB_PASSWORD** with a strong, unique password.
2. Set **APP_URL** to the address people will use, including the port if necessary. Keep the example for a local test on this computer. Links sent by email use this address.
3. Leave **APP_KEY** empty on the first install. The setup script generates it. Back it up with your data.
4. Configure one sign-in method below **before starting the app**. Leave the other defaults alone for now.

### Choose how to sign in

**Email and password** — Remove the leading `#` from the mail settings you use and fill in the values from your mail provider. Gmail users can [create an app password](https://github.com/kinouzero/canabicultarr/wiki/desktop#if-you-use-gmail).

| Variable | Value to supply |
| --- | --- |
| `MAIL_MAILER` | `smtp` for SMTP delivery |
| `MAIL_HOST` | Your provider's SMTP host |
| `MAIL_PORT` | Optional; defaults to `587`, use `465` for implicit TLS |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | Credentials only if your SMTP server requires authentication |
| `MAIL_FROM_ADDRESS` | A permitted sender address |
| `MAIL_FROM_NAME` | Optional; defaults to `APP_NAME` |

SMTP security follows the port: 465 uses implicit TLS; other ports negotiate STARTTLS when advertised (normally 587). There is no separate SMTP URL or scheme to configure. The `log` mailer does not deliver activation messages. Recreate the app after changing environment configuration.

**Existing sign-in provider** — Configure OpenID Connect (OIDC) in `.env` using `OIDC_ENABLED=true`, the provider's `OIDC_ISSUER`, client ID/secret and `OIDC_REDIRECT_URI`. Use your public address followed by `/api/v1/auth/oidc/callback` as the callback. Configure the provider to supply a verified email address and test a complete sign-in afterward. See [provider examples](#generic-oidc-providers).

## Pull and start

```sh
sh scripts/bootstrap.sh
docker compose up -d
docker compose ps
```

Wait for the app to become healthy. The first start can take a few minutes while the database is prepared. If a service keeps restarting, [check its logs](https://github.com/kinouzero/canabicultarr/wiki/deployment#check-health-and-logs) before continuing.

## Create the first administrator

Run this command in the same folder to print a private, one-time setup code.

```sh
docker compose exec app php artisan app:setup-token
```

1. Open your **APP_URL** in a browser. For a local test use [http://localhost:8420](http://localhost:8420).
2. Enter the code on the setup screen. Choose local credentials or your configured sign-in provider.
3. For a local account, open the activation email and follow the link. If the link points to localhost, open it on the computer running the app.
4. Sign in. When the dashboard opens, [create your first plant](https://github.com/kinouzero/canabicultarr/wiki/getting-started).

Only this initial setup grants administrator access automatically. OIDC setup requires a verified email, issuer, and subject. Public registration starts off. To invite others, see [accounts and access](https://github.com/kinouzero/canabicultarr/wiki/accounts#manage-users).

## Server reference

You can stop here if your dashboard works. The sections below cover advanced configuration.

- [Variables and defaults](#required-and-optional-variables)
- [Change settings after installation](#choose-configuration-ownership)
- [Optional file storage](#optional-rustfs)
- [Sign-in providers](#generic-oidc-providers)

The root `.env` is shared by Compose and Laravel. Bootstrap links `backend/.env` to it for direct Artisan commands. Compose explicitly sets the public URL and development switches. The private file stays out of Git, Docker builds, and the frontend bundle.

Bootstrap validates Compose, pulls the pinned GHCR image and generates `APP_KEY` only when missing. On normal container startup, `app:initialize` waits for the database and applies pending migrations before Supervisor starts the web server or workers. Migration-lock contention is retried; a failed migration stops startup instead of leaving background processes running against missing tables. Keep the original application key: encrypted configuration depends on it.

If migrations are managed separately, set `APP_AUTO_MIGRATE=false`, run `docker compose run --rm --no-deps app php artisan migrate --force --no-interaction` after the database is ready, then start the app. One-off Artisan commands bypass automatic initialization.

Open `http://localhost:8420`, or your configured URL. For public access, terminate HTTPS at your reverse proxy, forward to the app's published port and keep the configured public URL consistent. Configure secure session cookies for HTTPS. Do not expose PostgreSQL or Redis publicly. The Compose service is named `redis`; `REDIS_IMAGE` optionally selects another Redis-compatible image and `REDIS_VOLUME_NAME` preserves an existing deployment volume. Changing an image must respect the server’s data-format compatibility; it does not convert stored data.

## Required and optional variables

`.env.example` labels each entry as **Required**, **Optional**, or required only for a named feature. The values shown are a recommended deployment preset, not always the fallback used when a variable is absent.

**Omit or comment out an optional variable to use its fallback. An empty assignment is not equivalent to omission.** For connection settings managed through the UI, an absent value lets the saved setting or built-in default apply. A nonempty environment value locks that field, including `false` and `0`.

### Keep these for the bundled Compose deployment

| Variable | Requirement |
| --- | --- |
| `APP_KEY` | Required at runtime; bootstrap generates it when missing. Preserve it across updates. |
| `APP_URL` | Set your actual public URL for callbacks, activation and password-reset links. The local Compose fallback uses `http://localhost:8420`, or the configured `APP_PORT`. |
| `DB_CONNECTION` | Keep `pgsql`; omission selects Laravel's SQLite default. |
| `DB_HOST` | Keep `postgres`, or your external PostgreSQL hostname. Omission falls back to `127.0.0.1` inside the app container. |
| `DB_DATABASE`, `DB_USERNAME` | Keep names matching your database. Compose defaults to `canabicultarr`, but Laravel's omitted-value defaults are `laravel` and `root`. |
| `DB_PASSWORD` | Required by the bundled PostgreSQL service; use a strong password. |
| `REDIS_HOST` | Keep `redis`, or your external server hostname. Omission falls back to `127.0.0.1`. |

These connection settings are environment configuration, not fields configured through the application UI. The bundled PostgreSQL and Redis services are private to Docker; their ports are not published by default.

### Optional overrides and actual defaults

| Variables | Behavior when omitted |
| --- | --- |
| `APP_PORT` | `8420` on the host, forwarding to `8420` in the app container. |
| `APP_TRUSTED_PROXIES` | Empty. For HTTPS terminated by a reverse proxy, list the proxy's IP addresses or CIDRs so pairing can recognize forwarded HTTPS. Configure that proxy to overwrite `X-Forwarded-Proto`. |
| `DB_PORT` | `5432` for PostgreSQL. |
| `REDIS_PORT` | `6379`. |
| `S3_CONSOLE_PORT` | `9001`, bound to loopback. |
| `APP_IMAGE` | Use the versioned GHCR image pinned in Compose. Set this variable to override it. |
| `APP_ENV`, `APP_DEBUG` | `production`, `false`. |
| `APP_NAME` | Framework fallback `Laravel`; the example explicitly supplies `Canabicultarr`. |
| `TZ` | Optional IANA time zone, such as `Europe/Paris` or `America/Toronto`. The default is `UTC`. Recreate the application container to apply changes. |
| `APP_LOCALE`, `APP_FALLBACK_LOCALE`, `APP_FAKER_LOCALE` | `en`, `en`, `en_US`. The faker locale affects test/demo data. |
| `APP_MAINTENANCE_DRIVER`, `APP_MAINTENANCE_STORE` | `file`, `database`; the store matters only for cache-based maintenance. |
| `APP_AUTO_MIGRATE` | Image default `true`; set `false` only for a separately managed migration rollout. |
| `APP_QUEUE_WORKER_ENABLED`, `APP_SCHEDULER_ENABLED`, `APP_MQTT_WORKER_ENABLED` | Image defaults are `true`; the MQTT integration itself remains disabled until configured. |
| `CACHE_STORE`, `QUEUE_CONNECTION`, `REDIS_CLIENT` | `redis`, `redis`, `phpredis`. |
| `CACHE_PREFIX` | Derived from the application name. |
| `REDIS_PASSWORD` | No password; supply one if your server requires authentication. |
| `REDIS_IMAGE`, `REDIS_VOLUME_NAME` | Standard Redis image and a volume name derived from the Compose project. Keep a configured volume override when reusing existing data. |
| `SESSION_DRIVER`, `SESSION_LIFETIME` | `database`, `120` minutes. |
| `SESSION_ENCRYPT`, `SESSION_PATH`, `SESSION_DOMAIN` | `false`, `/`, host-only cookie. |
| `SESSION_SECURE_COOKIE` | Follows request security; set `true` for an HTTPS-only deployment. |
| `LOG_CHANNEL`, `LOG_LEVEL` | Framework defaults `stack`, `debug`; the example intentionally uses container-friendly `stderr`, `info`. |
| `LOG_STACK`, `LOG_DEPRECATIONS_CHANNEL` | `single`, no deprecation log channel. |
| `AUTH_LOCAL_ENABLED`, `AUTH_REGISTRATION_ENABLED` | `true`, `false`, unless changed through the UI. |
| `AUTH_PASSKEYS_ENABLED` | `true`; available at the configured HTTPS hostname or localhost. |
| `PASSWORD_RECOVERY_ENABLED` | `false`; enabling it also needs working email and a trusted `PASSWORD_RECOVERY_URL`. |
| `DOCUMENTS_DISK` | Private local `documents`, unless changed through the UI. |
| `BLUETOOTH_ENABLED`, `BLUETOOTH_TRANSPORT`, `BLUETOOTH_ADAPTER` | `false`, `auto`, `hci0`. |
| `BLUETOOTH_RELAY_ALLOW_HTTP`, `BLUETOOTH_RELAY_CA_FILE` | `false`, system certificate trust. |

`BCRYPT_ROUNDS` is not used by the current Argon2id password driver and may be omitted. `REDIS_SCHEME` is not read by the current Redis configuration; setting it does not configure TLS.

### Required only when using the corresponding feature

Connections may be configured in the UI instead of the environment. Their credentials are not required to start an installation that does not use them.

| Feature | Setup and defaults |
| --- | --- |
| **SMTP email** | For activation emails, set `MAIL_MAILER=smtp`, a server, and an approved sender. Supply credentials if required. The port defaults to `587` and `MAIL_FROM_NAME` uses `APP_NAME`. The default `log` mailer sends nothing. |
| **OIDC** | Enable it and supply issuer, client ID and confidential client secret. Callback defaults to `APP_URL/api/v1/auth/oidc/callback`. You can edit the name and icon in the app. |
| **S3 storage** | Supply the bucket and credentials. For RustFS or another compatible service, add its endpoint. The default region is `us-east-1` and path-style addressing defaults to `false`. |
| **Bundled RustFS** | Enable the `storage` Compose profile and supply `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. It is disabled when the profile is not selected. |
| **Home Assistant** | URL and long-lived access token. Synchronization enabled, interval `60` seconds, events disabled. |
| **Homebridge** | UI URL, username and password. Synchronization enabled, interval `60` seconds, events disabled. |
| **MQTT** | Enable MQTT and supply a broker host and any required credentials. Port `8883`, TLS `true`, system certificate trust. |
| **Webhooks** | Supply the receiver URL and any required token. The default format is `generic` and the internal destination allowlist starts empty. Topic and Apprise settings depend on the receiver. |
| **Web Push** | VAPID public/private keys and contact URI. Built-in trusted push-service hosts are used unless overridden. |
| **Native Bluetooth relay** | Relay URL and authentication token. HTTPS is required by default. A custom CA is optional. |

## Choose configuration ownership

Optional connections can be configured in **Administration → Settings → Connections** or in `.env`. A nonempty environment value locks the matching UI field, including explicit `false` and `0`. Leave optional variables commented out to manage them in the UI. Secrets already saved are not revealed by the form.

After changing environment files:

```sh
docker compose up -d --force-recreate app
```

A simple restart does not reload Compose environment values. Frontend source changes require rebuilding the image.

## Optional RustFS

Set `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in root `.env`, then start:

```sh
docker compose --profile storage up -d
```

The bundled server and S3 client reuse the same `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`; there is no second credential pair in `.env`. Compose maps these generic names to the native variables required inside the RustFS image. These are installation settings, so the bundled server needs them in `.env` even if application connection settings are managed through the UI.

Create a private bucket using the storage service's console, which is bound to loopback on `S3_CONSOLE_PORT` (default `9001`). Configure the S3 client in Settings → Connections → Storage, or use `AWS_ENDPOINT=http://rustfs:9000`, the bucket/region and matching credentials in `.env`. Use path-style addressing when required. Test the connection before selecting S3 as the default destination. See [files and photos](https://github.com/kinouzero/canabicultarr/wiki/documents).

For updates, backups and startup failures, see [operations](https://github.com/kinouzero/canabicultarr/wiki/deployment). For live source development, use the separate [development override](https://github.com/kinouzero/canabicultarr/wiki/local-development).

## Generic OIDC providers

Use the exact issuer from the provider's discovery document, including any trailing slash. Configure a confidential Authorization Code client with the callback `APP_URL/api/v1/auth/oidc/callback` and the `openid profile email` scopes. Standard client-secret Basic/Post authentication is discovered automatically. Asymmetric RSA, ECDSA and EdDSA signatures are accepted; unsigned and HMAC tokens are excluded. Issuer, audience, nonce, signature and verified-email rules remain enforced.

| Provider | Typical issuer shape |
| --- | --- |
| Authentik | `https://identity.example/application/o/canabicultarr/` |
| Authelia | `https://sso.example` |
| Pocket ID | `https://identity.example` |
| Keycloak | `https://identity.example/realms/canabicultarr` |

These are examples; copy discovery's exact `issuer`, rather than constructing it from the table. Provider name/icon are optional presentation settings, not authentication adapters. Accounts remain keyed by issuer and subject; changing issuer does not transfer existing identities. Automated fixtures cover the issuer shapes, Basic client authentication and RSA/ECDSA signatures; real interactive acceptance has been performed with the owner's Authentik instance only. See [Authelia client settings](https://www.authelia.com/configuration/identity-providers/openid-connect/clients/) and [Pocket ID signing keys](https://pocket-id.org/docs/advanced/custom-keys).
