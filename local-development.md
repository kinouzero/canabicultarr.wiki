# Development and verification

**Installing the app?** Follow the [Desktop setup assistant](https://github.com/kinouzero/canabicultarr/wiki/desktop) or [Docker instructions](https://github.com/kinouzero/canabicultarr/wiki/installation#prepare-configuration). This page is for building and testing from source.

The repository contains a Laravel 13 backend and a Vue 3/TypeScript frontend. PHP 8.5 and Node 26 are the configured runtimes. Composer and npm lockfiles pin dependencies; the application image supplies its PHP extensions. PostgreSQL 18 with TimescaleDB and Redis match the container configuration.

## Start a development environment

Prepare the shared root `.env` as described in [installation](https://github.com/kinouzero/canabicultarr/wiki/installation), then run:

```sh
sh scripts/bootstrap.sh --dev
docker compose -f compose.yaml -f compose.dev.yaml up --build --watch
```

Bootstrap creates `backend/.env` as a symlink to `../.env`; direct Composer/Artisan commands therefore use the same configuration. Do not replace it with another file. Commands that atomically update environment keys resolve the shared target.

This explicitly adds development dependencies, Vite and Compose Watch. Production uses `compose.yaml` alone and pulls the pinned GHCR image with compiled frontend assets. Rebuild dependency changes; do not expect a production runtime image to contain PHPUnit, Composer development packages or Node.

## Desktop installers in GitHub releases

Pushing a version tag that matches `frontend/package.json` runs the existing CI gates and builds five Desktop installers. The workflow publishes them in the same [GitHub release](https://github.com/kinouzero/canabicultarr/releases) as its versioned container images. The release waits for every installer to pass its package smoke test.

| Platform | Release downloads |
| --- | --- |
| macOS | Apple Silicon and Intel disk images (`.dmg`), ad hoc signed and not notarized |
| Windows | x64 setup program (`.exe`), unsigned and exercised under Wine |
| Debian-family Linux | AMD64 and ARM64 packages (`.deb`) |

Download the installer for your OS and architecture and compare its SHA-256 digest with `SHA256SUMS.txt` in the release. Release filenames include the application version and architecture. Branch and pull request builds do not publish installers.

## Desktop time zone

Desktop detects the computer's time zone each time the local server starts on macOS, Windows and Linux. If you change the system time zone, restart the Desktop server. No profile setting is needed. If the system zone cannot be identified, Desktop uses UTC.

The overview, planner, date fields and exports use the instance time zone, including when a phone connects from a different region. Existing device schedules keep their own time zones. Changing this setting does not rewrite recorded timestamps.

## Build the macOS Desktop installer

The Desktop app uses the same compiled Vue and Laravel application as Docker. To build the macOS disk image, prepare the locked backend dependencies and frontend build, then run the build script on macOS with PHP 8.5, the Xcode Command Line Tools, Go, and Python 3:

```sh
(cd frontend && npm ci && npm run build)
sh infrastructure/desktop/macos/build.sh
```

The package uses the version recorded by the frontend build, including in the installed web app and its About page. For an unpublished preview, set `CANABICULTARR_BUILD_VERSION` when running the frontend build. To upgrade a previous local preview, set `CANABICULTARR_DESKTOP_BUILD` to a higher numeric build revision when packaging.

Open the resulting disk image in `.desktop-build/`, then open **Install Canabicultarr**. Set the port and SMTP details, then choose **Install and open**. The installer copies the app into your Applications folder and starts the embedded server. The installed application includes PHP, its dynamic libraries and the compiled frontend. It requires no terminal commands, Docker, development tools, or system PHP.

Create the first administrator in the Desktop window, then open the activation email from the Mac that runs Canabicultarr. Once activated, use **Open Canabicultarr** to sign in. Closing the window leaves the server running. Click the app icon in the Dock or choose **File → New Window** to reopen the controls. Choose **Stop server** to leave the app open, or quit Canabicultarr to stop the server and close the app. Data and private documents persist in `~/Library/Application Support/Canabicultarr`.

By default this command builds a local preview with an ad hoc signature. Its minimum macOS version depends on the PHP and libraries used to build the image.

For a distributable disk image, install the Developer ID Application certificate and private key in the build Mac's keychain. Use Xcode with `notarytool` and store the Apple notary credentials in a keychain profile using `xcrun notarytool store-credentials`. Then build with the certificate name and profile:

```sh
CANABICULTARR_MACOS_SIGN_IDENTITY='Developer ID Application: Organization (TEAMID)' \
CANABICULTARR_MACOS_NOTARY_PROFILE='canabicultarr-notary' \
sh infrastructure/desktop/macos/build.sh
```

The script signs the bundled runtime and app, submits the disk image to Apple, attaches the notarization ticket, and checks it with Gatekeeper before writing the distribution artifact. Use both variables together. See [Apple's notarization guide](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution).

To verify the macOS package, run the smoke tests from an isolated copy of the app bundled in the disk image:

```sh
sh infrastructure/desktop/macos/test.sh
# For a distributable image:
CANABICULTARR_TEST_MAC_IMAGE="$PWD/.desktop-build/Canabicultarr-Desktop-mac-$(uname -m).dmg" \
CANABICULTARR_TEST_MAC_NOTARIZED=1 sh infrastructure/desktop/macos/test.sh
```

To exercise mobile pairing and offline sync against the installed macOS preview, run this with a private IPv4 address assigned to the test Mac and Playwright Chromium available. The smoke test starts a disposable profile, SMTP fixture, and HTTPS listener on that address. Chromium trusts only the generated test certificate key for this run. The test does not change the system trust store.

```sh
CANABICULTARR_TEST_LAN_BROWSER_ADDRESS=192.168.1.40 sh infrastructure/desktop/macos/test.sh
```

Replace the example address with the test Mac’s address. The browser uses a mobile viewport and touch emulation. A separate phone is required to verify native installation, real certificate trust, camera access, and recovery after reboot.

## Build the Debian-family Linux Desktop package

Choose `linux/arm64` or `linux/amd64` as the build target:

```sh
docker build --platform linux/arm64 --output type=local,dest=.desktop-build -f infrastructure/desktop/linux/Dockerfile .
sh infrastructure/desktop/linux/test.sh arm64
# With Chromium and a test Docker host that exposes loopback ports:
sh infrastructure/desktop/linux/test-browser.sh arm64
```

On a compatible graphical system, open the `.deb` in the system package installer, then launch **Canabicultarr** from the application menu. The launcher opens a local setup page in the default browser. Configure SMTP, then create the first administrator and confirm the activation link. The package includes PHP, its runtime libraries, the scheduler and the compiled web app. A Debian-compatible desktop with glibc 2.36 or later, a package installer and a default web browser is required.

The Linux setup screen uses the same logo, palette and app icon as the web app. The Linux launcher binds to loopback and keeps instance data under the current user's XDG data directory.

## Build the Windows x64 Desktop installer

Build from the repository root on a Docker-enabled development machine:

```sh
docker build --platform linux/amd64 --output type=local,dest=.desktop-build -f infrastructure/desktop/windows/Dockerfile .
```

The build verifies the current NativePHP 8.5 archive against the publisher’s SHA-256. A digest mismatch aborts the build. To rebuild with the pinned PHP 8.5.13 archive, supply the previously verified ZIP via a BuildKit mount.

```sh
docker build --platform linux/amd64 --secret id=windows_php_archive,src=/path/to/verified/php-8.5.zip \
  --output type=local,dest=.desktop-build -f infrastructure/desktop/windows/Dockerfile .
```

Open `Canabicultarr-Desktop-preview-win-x64.exe` from `.desktop-build/`. The installer adds Canabicultarr to the Start menu for the current user. The app opens a branded setup page in the default browser. Configure SMTP there before starting the local server, then create and activate the first administrator. PHP, SQLite and the compiled app come bundled with the installer. This preview is unsigned and native Windows acceptance is pending.

Use **Stop server** in the Desktop setup page before updating or uninstalling. Open the newer installer to update, or remove Canabicultarr from **Settings → Apps → Installed apps**. Data and private documents live in `%LOCALAPPDATA%\Canabicultarr\Data`. Reinstalling and uninstalling preserve this directory.

The installer and uninstaller block file changes while the Desktop launcher is running in the Windows session. An old setup URL left behind after a crash can be ignored.

For a smoke test on a Docker host that can run Linux x64 executables, build the Wine image. The test runs the installer and uninstaller with an isolated profile and SMTP fixture. It checks the running-app guard, Start menu shortcut and data preservation:

```sh
docker build --platform linux/amd64 --target wine -t cana-windows-smoke:local -f infrastructure/desktop/windows/Dockerfile .
sh infrastructure/desktop/windows/test-wine.sh
```

## Read the Desktop startup log

Use **Save startup log** on macOS or **Download startup log** in the Windows and Linux setup window. The log records startup attempts, configuration failures, service exits, and clean shutdowns. Each entry includes a UTC timestamp and, when relevant, the service name. For example, `service-exited web` means the local web server stopped. Check whether the configured port is already in use if it happens during startup.

The original log is `desktop-runtime.log` in the Desktop data directory. It keeps the most recent events within 256 KiB. Entries contain event and service names. Passwords, configuration values, request URLs, application content, and child process output are excluded. Desktop backup archives exclude the startup log.

## Access Desktop over the local network

1. Create and activate the first administrator on the computer that runs Canabicultarr.
2. Open **Change settings → Network** on macOS or **Change settings → Local network HTTPS** on Windows and Linux. On macOS, enabling HTTPS fills the private address and certificate hostname with the Mac’s Bonjour name, such as `studio.local`. Keep that name or enter a private IPv4 address and a matching certificate hostname. A network name used for the listener must resolve to a private IPv4 address assigned to the same computer.
3. Choose **Generate a local certificate**, then open **Trust the certificate**. The assistant offers the public certificate for desktop and Android and a configuration profile for iPhone or iPad. On macOS you can open the certificate locally or share either file through the system share menu. If you already have a valid certificate, select its PEM certificate chain and private key instead.
4. Enable local network access, save, and start the app. Transfer the public certificate to each client you want to connect and explicitly add it to that device’s trusted certificates. Compare its SHA-256 fingerprint with the fingerprint shown in the assistant if your device displays it. On iPhone, install the downloaded profile in Settings, then enable full trust in **Settings → General → About → Certificate Trust Settings** after installing the profile. On macOS, choose **Approve on this Mac** and confirm the system authentication prompt. Desktop saves an SSL trust rule for the configured address in the current user’s trust settings. **Check TLS trust** verifies that the rule applies. If approval fails, open the exported authority in Keychain Access to review its SSL trust policy. On Android, use the device’s option to install a CA certificate. Menu labels vary by device. [Apple certificate trust instructions](https://support.apple.com/en-us/102390)
5. On the same subnet, open the HTTPS address shown in the assistant and sign in.

Use **Restore default name and certificate** to detect the computer’s network name, restore HTTPS port 8443, and generate a new certificate for that name. Use **Remove certificate from Desktop** to turn off LAN HTTPS and clear the certificate and key from the Desktop configuration. Generated files are removed from the profile. Imported PEM originals stay in their existing location. The retired local authority remains identifiable by its name and fingerprint for removal from client devices.

The generated server certificate lasts 365 days. Choose **Replace the local certificate** to issue a replacement. That also creates a new public root certificate. Approve the new root on each client, then use **Trust the certificate → Remove a certificate** to match the previous authority by name or SHA-256 fingerprint and remove it on each device. To disconnect a phone from the account, remove its registration under **My account → Security → Mobile devices**. The server’s private key stays in the Desktop profile. Generated keys are excluded from Desktop backups.

The Desktop **Open Canabicultarr** button opens the configured HTTPS address when LAN access is enabled. Otherwise, it opens the local web address.

The installer leaves LAN access off by default. The service listens only on the configured private interface and accepts peers on its subnet. The PHP runtime and setup assistant continue to use loopback. The app leaves system firewall rules to the operating system. If a port or certificate error prevents startup, correct the HTTPS settings or turn off LAN access in the assistant. Restored profiles start with LAN access off.

### Use a public certificate for Desktop

Use a name from a domain you control, such as `desktop.example.com`, to open the PWA without importing a local certificate on each device. Choose a separate name and key pair for each installation. This setup uses your own DNS and certificate issuer.

1. Configure the name in your LAN DNS resolver to point to the Desktop computer’s private IPv4 address. Check that the phone uses that resolver and resolves the name to the same address. A DHCP reservation can keep the address stable.
2. Obtain a publicly trusted certificate for that name. ACME DNS-01 can issue and renew it through public DNS while the app stays private, so you can leave router port forwarding disabled. Set up renewal in your ACME client and use DNS credentials scoped to the challenge when possible. [Let’s Encrypt DNS-01](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge)
3. In the Desktop network settings, enter the private IPv4 address or its LAN name as the listener, and enter the public DNS name as the **Certificate hostname**. Under **Custom PEM certificate**, select the full PEM certificate chain and its matching PEM private key. Give the Desktop user read access to those files and restrict access to the key. Enable LAN HTTPS and save.
4. From the phone on the same subnet, open the Desktop HTTPS address, including its configured port. Check that the browser accepts it before installing or pairing the PWA. If you switch an existing installation from a local name to a public domain, sync pending changes on the old address first. The new address has separate browser storage and requires a new pairing.

Keep the configured PEM paths stable when your ACME client renews the certificate. Desktop checks them at most once per minute when a new TLS connection arrives. If a renewal is incomplete or the new certificate names another host, Desktop keeps serving the current certificate until its expiration. Check the served expiration date after setting up renewal. Local certificate generation remains available for installations without a public domain.

To check the generated certificate and HTTPS in isolation, build the Debian ARM64 package and run the following script.

```sh
sh infrastructure/desktop/linux/test-lan.sh
```

### Concurrent Desktop sessions

Desktop runs a single PHP HTTP worker and SQLite in WAL mode. SQLite permits one writer at a time. Desktop starts explicit transactions in immediate mode so the configured busy timeout can absorb a short background write lock before a transaction reads its snapshot. [SQLite transaction modes](https://sqlite.org/lang_transaction.html#deferred_immediate_and_exclusive_transactions)

The isolated LAN test creates six independent HTTPS sessions for one fixture account. It holds a background write lock for 800 ms, then checks that the stock movement succeeds, repeated submissions use the original movement, and conflicting versions leave the stock total correct. It also verifies private downloads, runs SQLite’s integrity check, and checks the balance and ledger after restoring a backup. On preview 4 for Debian ARM64, the locked write took about 0.9 seconds. The highest request time across the other batches was 80 ms in the final run. These are observations for that fixture. Large documents, long requests and a sustained writer backlog increase wait times.

## Update a Desktop installation

Back up the Desktop profile and stop Canabicultarr before installing a newer build. On macOS, quit the installed app, open the new disk image and choose **Update and open**. On Debian, open the newer package with the system’s package installer. On Windows, open the newer Canabicultarr installer. The update uses the existing profile. The embedded server applies pending SQLite migrations at its next startup.

For a local upgrade test, copy the previous preview artifacts into a separate directory before rebuilding. Set `CANABICULTARR_TEST_PREVIOUS_PREVIEW` to that directory when running the platform smoke test below. Use a path mounted into Docker for the Debian and Wine checks.

```sh
CANABICULTARR_TEST_PREVIOUS_PREVIEW="$PWD/.desktop-build/upgrade-baseline" sh infrastructure/desktop/macos/test.sh
CANABICULTARR_TEST_PREVIOUS_PREVIEW="$PWD/.desktop-build/upgrade-baseline" sh infrastructure/desktop/linux/test.sh arm64
CANABICULTARR_TEST_PREVIOUS_PREVIEW="$PWD/.desktop-build/upgrade-baseline" sh infrastructure/desktop/windows/test-wine.sh
```

These tests install the previous bundle in a disposable profile, create an active account and a private document, and put an existing migration back into its pending state. They apply the update and confirm the migration runs at startup, sign-in succeeds, and the document can still be downloaded.

## Back up and restore a Desktop profile

1. In the Desktop assistant, choose **Change settings** to stop the local server.
2. Open the encrypted backup section and enter a password of at least 12 characters. Save the ZIP archive to a new file. Use a local APFS, NTFS, or Linux filesystem if the save dialog reports that it cannot publish a file on the selected volume.
3. To recover on a fresh Desktop profile, choose **Restore backup** in the initial assistant, select the ZIP and enter its password. Then save and start the server. Sign in with the account from the backup.

The archive encrypts SQLite, the application key and SMTP settings, and original private documents. It supports up to 8 GiB of uncompressed data and requires all documents to be stored on the local disk. The operation checks document checksums. Restore never replaces a configured profile. Keep the archive and its password separately. Docker backups use a different format.

### Schedule Desktop backups

In the Desktop assistant, open **Change settings → Automatic backups**. Choose daily or weekly, select an existing writable directory or keep the Desktop profile’s default backup folder, and choose how many archives to keep. Set an archive password on the first activation. The assistant seals it with the Desktop profile’s encryption key and never includes it in the exported settings. Keep the password separately so the archive can be restored on a different computer.

The first backup runs when you start Canabicultarr. Further backups run after 24 hours or seven days from the last successful backup. If the app was closed when a backup became due, it runs after you reopen it. Backups run on the local server while you work. Failures are retried after one hour while the app is running. The assistant displays the last successful backup and whether the most recent attempt failed.

Retention applies only to automatic archives for this profile in the selected folder. Other files and manual backups are preserved. The current archive password applies to future backups. A restored profile starts with automatic backups turned off until you configure them again.

## Set up Gmail for Desktop account activation

1. Turn on [2-Step Verification](https://support.google.com/accounts/answer/185839) in your Google Account.
2. Open [Google App Passwords](https://myaccount.google.com/apppasswords), create one named **Canabicultarr**, and copy its 16-character value. Some managed accounts, security-key-only configurations and Advanced Protection accounts do not offer app passwords. See [Google’s app password help](https://support.google.com/accounts/answer/185833).
3. In the installer select **Use Gmail**. The preset sets the SMTP server to `smtp.gmail.com` and port to `587` (STARTTLS). Enter your complete Gmail address in **Sender email** and **SMTP username**, then paste the app password into **SMTP password**. See [Gmail server settings](https://support.google.com/mail/answer/7104828).
4. Continue from the setup screen and create the first administrator account. Open the activation email on the computer that hosts Canabicultarr because the Desktop link points to its local server.

## Desktop and mobile acceptance

### macOS Apple Silicon

**Verified locally** — Built DMG, bundled runtime, account activation, encrypted backup and update in disposable profiles. Native AppKit driver verified server behavior after closing the window.

**Remaining checks** — Signed and notarized distribution, ordinary installer click-through, and phone access through the host firewall.

### Debian ARM64 and AMD64

**Verified locally** — Installed packages without system PHP. Verified activation, update, retained data, and launcher shutdown. ARM64 also passed isolated HTTPS and concurrent-client tests.

**Remaining checks** — Graphical installation on physical desktops and client trust across a real private network.

### Windows x64

**Verified locally** — NSIS install, update with pending migrations, running-app guard, restore, and uninstall exercised under Wine. Existing account and private documents stayed accessible after the update.

**Remaining checks** — The same flows on native Windows, including firewall behavior.

### Android and iOS PWA

**Verified locally** — Production metadata, installation help and public offline fallback exercised in Chromium and WebKit. Native install prompt and recovery exercised in Chromium. A service worker update preserved the encrypted copy and queued actions through an offline reopen. A separate Chromium check closed and restarted the whole browser and unlocked a queued draft without a network.

**Remaining checks** — Install from a physical Android browser and from Safari on iOS. Verify standalone launch, local HTTPS trust, camera, attachments, and recovery after restarting the phone.

### Docker mobile synchronization

**Verified locally** — The current production image passed over a trusted HTTPS proxy with PostgreSQL/TimescaleDB and Redis. The API verified account activation, pairing, replay, private attachments and gallery photos, fertilizer deduction, and offline library downloads. Chromium verified pairing through the interface, an encrypted copy, offline journal authoring, launch unlock, synchronization and revocation. The pairing and journal sync also passed with the same mobile emulation profile used for the macOS preview.

**Remaining checks** — Repeat on physical phones using a trusted certificate and the target network.

### Mobile synchronization

**Verified locally** — Paired journal and plant downloads, planned plant creation, watering with transactional fertilizer deduction, maintenance with attachments, gallery photo uploads, encrypted library downloads, replay, and version conflicts passed on installed Debian ARM64 Desktop over trusted HTTPS. API checks passed on PostgreSQL/TimescaleDB and SQLite. Chromium verified interrupted requests, a stalled upload, retry on reconnect, scope invalidation, and conflict review. Chromium and WebKit verified offline reading and queueing. Mobile Chromium also paired, saved an encrypted copy, queued a journal note offline, and synchronized it exactly once against the installed macOS preview over HTTPS.

**Remaining checks** — End-to-end tests on physical phones, native camera selection, and opening downloaded PDFs on mobile.

### Run installation and offline checks

Use the compiled frontend and the Playwright WebKit browser.

```sh
cd frontend
PLAYWRIGHT_PWA_BROWSER=webkit npm run test:pwa:e2e
```

For the physical pass, use a disposable instance and a test account. Confirm local and custom ports, update with an existing profile, and check that an existing private file still opens. On the phone, open the HTTPS URL over the same network, validate trust, install from the browser, and launch from the Home Screen. Disconnect the network and reopen the PWA. Queue an action with a camera attachment, close the app, and restart the phone. Keep the phone offline while reopening the app from the Home Screen. Confirm the draft stays hidden until unlocked, then check its text, attachment name, and pending count. Reopen the app online, use the pending-actions prompt to unlock sync, then switch pages. Disconnect and reconnect during a send. Confirm one recorded action and one uploaded file. Open a saved PDF on the phone and verify access revocation on reconnect. Record the OS, browser version, package revision and outcome. See [phone installation](installation#install-on-a-phone).

## Repository map

| Directory | Responsibility |
| --- | --- |
| `backend/app` | Requests, policies, services, jobs, models and commands |
| `backend/database` | Schema migrations, factories and seeders |
| `backend/routes` | Application routing |
| `backend/tests` | Domain, API, security and integration checks |
| `frontend/src/pages` | Complete screens grouped by domain |
| `frontend/src/components` | Reusable UI, feature sections and dialogs |
| `frontend/src/api` | Typed API clients and resource contracts |
| `frontend/src/lib` | Shared behavior, composables and utilities |
| `frontend/src/locales`, `frontend/src/styles` | Translations and shared presentation |
| `frontend/tests` | Unit and Playwright behavior/regression tests |
| `infrastructure/app` | Image, web server, process supervision and startup |
| `infrastructure/testing` | Isolated test container configuration |
| `scripts` | Bootstrap, focused infrastructure harnesses and import tooling |
| `docs` | User, operator and developer reference |

## Run focused checks

From `frontend`, use the package scripts:

```sh
npm ci
npm run typecheck
node --test tests/comment-template-variables.test.ts
npm run build
```

`npm run test:unit` runs all configured unit files; target one file during task iteration as shown above. Do not run `npm ci` over a workspace's externally managed dependency symlink; use its established dependency environment instead.

Run a specific backend test inside a development image with isolated settings:

```sh
docker compose -f compose.yaml -f compose.dev.yaml run --rm --no-deps \
  -e APP_ENV=testing -e DB_CONNECTION=sqlite -e DB_DATABASE=:memory: \
  -e SESSION_DRIVER=array -e CACHE_STORE=array -e QUEUE_CONNECTION=sync \
  app php vendor/bin/phpunit tests/Feature/LocationPlantsTest.php
```

Use `php vendor/bin/pint --test path/to/changed.php` for affected PHP files in that environment. Inspect PHPUnit configuration before adding test environment overrides. Tests that refresh a database must never target development or production data. PostgreSQL-specific provenance, concurrency and TimescaleDB checks require a separate disposable test database; SQLite cannot verify those semantics.

The browser harness `scripts/test-auth-e2e.sh` uses its own Compose project and disposable storage. It forwards arguments to Playwright, for example `sh scripts/test-auth-e2e.sh tests/e2e/email-change.spec.ts`. Inspect fixtures before selecting cases. Browser fixtures and provider fakes belong to test environments; real credentials and physical commands do not belong in routine checks.

## Code coverage

For an isolated PostgreSQL dashboard profile, set `DASHBOARD_SQL_PROFILE=1` while running `PlantDashboardTest::test_grouped_dashboard_handles_more_than_a_thousand_zones_without_per_group_sql_ranges`. The test retains its assertions and writes `/tmp/cana-dashboard-profile.json` inside the test container. It compares headers and cards with three samples per variant, JIT on/off and before/after `ANALYZE`, plus the slowest query's `EXPLAIN (ANALYZE, BUFFERS)` plan. Use only the disposable test database enforced by `Tests\TestCase`; profiling intentionally analyzes its tables. Copy the artifact out before removing the container. This flag has no application-runtime behavior.

Coverage complements passing behavior tests; it does not replace assertions or justify excluding difficult application code. Prioritize authorization, failure paths, concurrent updates and actual regressions. Do not add tests for exact spacing, colors or icon paths to raise the percentage.

PHP coverage requires PCOV or Xdebug in the test runtime. From `backend`, with the same isolated database/cache configuration used for tests:

```sh
composer test:coverage
```

This writes HTML, Clover XML and a native PHPUnit coverage artifact under `backend/coverage`. To combine SQLite and PostgreSQL runs of the **same source revision**, use the existing PHPUnit coverage library:

```sh
php vendor/bin/phpunit --coverage-php coverage/sqlite.cov
# Switch to a disposable PostgreSQL test database, then:
php vendor/bin/phpunit --coverage-php coverage/postgres.cov
php scripts/merge-coverage.php coverage/combined 94 coverage/sqlite.cov coverage/postgres.cov
```

The merge command fails below the supplied minimum line percentage. Only load native `.cov` files generated by trusted local/CI tests: they contain serialized PHP data. PCOV measures lines, not branches. CI enables PCOV, merges the two database runs, enforces a 94% line floor and retains the combined HTML/XML report for seven days.

For Chromium browser coverage, run from the repository root:

```sh
sh scripts/test-browser-coverage.sh
# Or select the directly affected scenarios:
sh scripts/test-browser-coverage.sh dashboard-disclosures.spec.ts
```

The wrapper builds source maps for tests, runs the isolated browser harness and writes `frontend/coverage/browser/index.html`, `coverage-summary.json` and `lcov.info`. Unloaded application chunks count as uncovered; vendor code, translation JSON and generated compiler helpers are outside the application-code report. The default full run exercises first-user activation before other flows create accounts. Coverage is opt-in and collects the standard Playwright page; explicitly created browser contexts or pages closed by a test are not captured by this fixture. Test failures still fail the command, even when coverage reports are produced. The reporter retains raw coverage after generation; use `APP_COVERAGE_APPEND=1` only to merge focused runs from the same build. A normal run resets that cache. Do not append after changing application source or rebuilding its chunks. CI retains this report and enforces a 90% V8 byte floor with `APP_COVERAGE_MIN_BYTES=90`; focused local runs have no minimum by default. These floors prevent regressions and should rise as meaningful coverage improves.

Monocart reports V8 byte coverage and source-map-derived statement/branch/line estimates. The native V8 line report also includes non-executable source text; its percentage differs from the executable-line estimate in `coverage-summary.json`. Compare like-for-like metrics and retain the report scope. `npm run test:unit:coverage` measures only modules imported by Node unit tests, not the entire Vue application.

Coverage outputs and test builds are ignored by Git and Docker. Source maps are enabled only with the generated acceptance stack's `APP_COVERAGE=1`; normal application images use `0` and do not publish them. Keep private coverage artifacts within the test environment.

## Continuous integration

`.github/workflows/ci.yml` runs the full backend suite against SQLite and PostgreSQL/TimescaleDB on separate runners. Four independent browser shards each use one worker and a disposable application/database; they exercise account activation before their assigned flows. PWA, packaged-runtime and development-proxy checks run separately. A preparation job downloads the locked Playwright Chromium build once and shares it as a tar archive, preserving executable permissions. All browser jobs restore that artifact and verify that Chromium can launch and capture a page. Linux dependencies are installed only if that check fails, avoiding redundant package updates on prepared runners; a second failed launch fails the job. The unused headless-shell download is omitted. The shards cover every browser case exactly once, apart from the necessary isolated activation bootstrap.

Native PHP and V8 coverage artifacts are merged after their respective jobs succeed. The combined reports retain the 94% executable PHP line floor and 90% browser byte floor, including unloaded application modules. Browser aggregation uses the source maps from the same revision/build; missing shard artifacts fail validation. Releases depend on both aggregate coverage gates and all other validation jobs. Local focused commands keep their existing sequential behavior. A workflow definition does not imply a published branch has passed it.

During development, run the smallest tests for the task and directly affected shared behavior. Use visual review for routine spacing/icon changes. Avoid full-suite repetition and tests that freeze cosmetic markup.

The frontend dependency audit fails CI for moderate or higher advisories and still displays low-severity findings. Quill 2.0.3 currently has the low-severity [HTML-export advisory GHSA-v3m3-f69x-jf25](https://github.com/advisories/GHSA-v3m3-f69x-jf25), with no patched release declared at the November 17, 2026 review. The application does not call `getSemanticHTML`: visual HTML is sanitized before Markdown conversion, and Markdown is sanitized again for display. Preserve both boundaries and the visual/advanced-Markdown XSS regressions when updating the editor. Do not downgrade to hide the audit finding.

## Conventions

Use existing components and typed clients, server-side policies and request validation. English is the source locale, with French translations; add user-facing strings to both locale files. Keep domain identifiers in English and timestamps in UTC. Preserve immutable event/movement history and use version checks for concurrent updates. Read [architecture](https://github.com/kinouzero/canabicultarr/wiki/architecture), [API](https://github.com/kinouzero/canabicultarr/wiki/api) and the repository's engineering instructions before changing cross-module behavior.

To rerun authentication/profile browser tests on a fresh isolated instance, set `AUTH_E2E_BOOTSTRAP=1` when passing explicit test files to `scripts/test-auth-e2e.sh`. This runs the initial activation phase first, just like the default full browser command. The harness removes its own disposable E2E database afterward; never point it at a normal instance.

Acceptance stacks are generated temporarily by `scripts/test-environment.py` from the production/development Compose files and `.env.example`. They do not read the private deployment `.env`. The harness exports the temporary configuration path to shared Docker test helpers and removes it on exit.

## Documentation submodule

`docs/` is the GitHub Wiki repository, included as a Git submodule. There is one documentation source and no copying workflow. The application pins a wiki commit so each application revision has reproducible documentation.

Clone the application with `git clone --recurse-submodules`. For an existing checkout, initialize the wiki with:

```sh
git submodule update --init --recursive
```

Edit the Markdown files and images directly in `docs/`, then commit them in the wiki repository and record its revision in the application:

```sh
git -C docs checkout master
git -C docs add .
git -C docs commit -m "Update handbook"
git add docs
```

Enable Git's native recursive push once per checkout:

```sh
git config push.recurseSubmodules on-demand
```

A subsequent application push publishes the committed wiki revision first. You can also push it explicitly with `git -C docs push origin master`. Uncommitted documentation is never published. To adopt newer pages edited on GitHub, run `git submodule update --remote -- docs`, review them and record the updated `docs` revision with the application change.

The wiki and application have independent Git histories. CI checks out the pinned documentation recursively; editing the wiki does not publish an application release or image.
