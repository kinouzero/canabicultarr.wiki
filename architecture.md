# Architecture and data model

One same-origin application serves the Vue interface and Laravel API. Separate services provide persistence and cache/queue transport. Optional providers supply identity, observations, device commands or private object storage.

```text
Browser
  │ same-origin session and CSRF
  ▼
app: Nginx + PHP/Laravel + compiled Vue
  ├── supervised scheduler, pump timers and independent queue workers
  ├── optional MQTT receiver
  ├── PostgreSQL / TimescaleDB: business records and observations
  ├── Redis: cache, queued work and UI preferences
  ├── private local storage or S3-compatible storage
  └── OIDC / Home Assistant / Homebridge / MQTT / HTTP / delivery services
```

## Repository organization

```text
canabicultarr/
├── backend/                 Laravel application, migrations and server tests
├── frontend/
│   ├── src/pages/           Complete screens grouped by application domain
│   ├── src/components/      Reusable UI, feature sections and record dialogs
│   ├── src/api/             Typed HTTP clients and resource types
│   ├── src/lib/             Shared behavior and composables
│   ├── src/locales/         English and French translations
│   ├── src/styles/          Shared visual rules
│   └── tests/               Unit and browser checks
├── infrastructure/app/      Container image and runtime configuration
├── infrastructure/testing/  Disposable test environment
├── scripts/                 Bootstrap and infrastructure checks
├── docs/                    Handbook and API contract
├── compose.yaml             Production services
└── compose.dev.yaml         Explicit development override
```

Pages are grouped into `dashboard`, `culture`, `monitoring`, `integrations`, `administration`, `account` and `auth`. `App.vue` remains the shell and loads screens asynchronously; `router.ts` owns URLs. Shared dialogs and feature sections stay in `components`. See the [frontend guide](https://github.com/kinouzero/canabicultarr/blob/master/frontend/README.md) for placement rules.

The backend follows Laravel's responsibility-based directories: `Http/Requests` validates input, `Http/Controllers` adapts requests, `Policies` authorizes actions, and `Services` coordinates domain operations. `Jobs`, `Models`, `Console` and `database/migrations` retain their framework roles. Domain boundaries below describe responsibilities rather than adding another directory layer to each framework convention.

## Domain boundaries

| Domain | Main responsibility and invariant |
| --- | --- |
| Identity | One profile-based permission model; explicit user denials win; location access is enforced on the server |
| Infrastructure | Sites → rooms → zones; hardware supports multiple assignments; channels inherit assignments |
| Catalog | Strain metadata, linked seed stock and duration overrides |
| Tracking | Individual plants, captured durations, versioned actions and immutable historical snapshots |
| Measurements | Numeric values, source identity, observed/received timestamps, quality and historical assignment context |
| Inventory | Independent storage locations, immutable movements and transactionally updated balances |
| Documents | Private objects, versions, record associations and authorized previews/downloads |
| Events | Operational journal entries and retained correction history |
| Notifications | Alert episodes, delivery outbox, attempts and user preferences |
| Exports | Bounded, authorized CSV/PDF generation and expiring private artifacts |

A strain is not a plant. A channel is not a separately assignable piece of hardware. A storage location is not a culture zone. OIDC authentication is not an authorization profile. These distinctions keep source data and historical attribution unambiguous.

## Request and job boundaries

Request classes validate input, policies authorize it, and services coordinate business transactions. Controllers expose versioned JSON resources. Queued jobs handle long-running exports, mail/delivery and provider collection. Workers resolve current configuration at execution and must not treat queue acceptance as external success.

Records use optimistic versions where concurrent edits require conflict detection. Stock-changing plant actions coordinate their event and inventory movements transactionally. Historical readings retain captured assignment context instead of joining only to current hardware placement.

## Persistence and scale

PostgreSQL migrations define constraints/indexes; TimescaleDB handles the measurement time series. Sensor queries, collection dispatch, exports and deletion use bounded windows or batches. Queues have timeouts and retry bounds. Do not remove query limits or introduce an unbounded load of all historical readings to implement a chart.

Default measurement retention is unlimited. An explicit preview/confirmation flow authorizes deletion with a frozen cutoff; retention does not remove plant history or stock movements. Local/S3 destinations are recorded per document, so changing the default is not a data migration.

## Security boundaries

Session authentication and CSRF protect browser writes. Initial administrator setup requires a one-time server-issued token; local accounts activate by email. OIDC identities are matched by validated issuer and subject, with verified email required for bootstrap. Profiles and individual exceptions stay in the application database.

Connection settings can come from environment or encrypted database overrides. Environment-provided fields are read-only through the settings API. Private files remain authorization-checked. Outbound notification destinations are constrained against SSRF, with explicit approved internal networks rather than unrestricted private-host access.

The frontend uses existing Naive UI components, Vue I18n, sanitized Markdown/rich-note rendering, shared icons and chart components. Interface icons use Lucide through the offline Iconify renderer, with only explicitly imported icons bundled. Official integration logos remain in Simple Icons, and configured OIDC logos use selfh.st. Basic PWA support does not implement general offline writes or a desktop synchronization engine.

Use [operations](https://github.com/kinouzero/canabicultarr/wiki/deployment) for deployment/backup and [API](https://github.com/kinouzero/canabicultarr/wiki/api) for external contracts. Product behavior belongs in the user guides; development journals and one-time audit discussions are not part of this handbook.

## Server, Desktop, and mobile

Docker and Desktop run the same Vue frontend and Laravel API. Docker uses PostgreSQL, Redis, and the configured document storage. Desktop keeps SQLite and private documents in the local profile. It listens on loopback by default and can expose HTTPS on a selected private interface. A phone installs the PWA from its server's HTTPS origin and uses the same account and API as the browser.

The PWA provides a public fallback and can read an opt-in encrypted copy of site names, plant summaries, and recent site journal notes on a paired browser. The same browser can queue site journal notes, planned plants, watering, plant maintenance, and gallery photos for upload after reconnecting. Saving the copy again applies journal changes incrementally. Plant moves, lifecycle transitions, historical corrections, standalone inventory adjustments, and equipment controls require the authenticated online application. Mobile pairing and removal of device registrations use the authenticated account API.

### Pairing

Available now. The QR opens the intended HTTPS origin. Pairing uses a short-lived, single-use code bound to that instance and account. The phone completes regular authentication before the server activates its device registration.

### Local data

The site directory with its plant and journal projections and the pending operation queue are stored as separate encrypted records in IndexedDB using AES-GCM. Directory expiry leaves the operation queue available to the paired account. Its separate passphrase derives the key using PBKDF2-HMAC-SHA-256. Storage is scoped to the browser origin, account, and device. A draft is written atomically with its pending count and stays separate from the last confirmed server projection. Keep private responses out of the service worker cache.

### Bootstrap and pull

The current HTTPS bootstrap returns up to 50 accessible sites and is tied to a paired session. It exposes a snapshot version for revalidation. The site journal feed returns bounded pages with encrypted cursors bound to the account, device, and permitted sites. Journal writes update the change sequence in the same transaction, holding the counter lock through commit. A correction outside the authorized site notes yields a removal. A scope change invalidates the previous projection and cursor. Revalidation checks the visible plant IDs and their locations, so a plant leaving the authorized projection invalidates the saved copy even if the site directory is unchanged.

### Push

Site journal uploads accept an operation UUID and commit the new event and receipt in the same database transaction. A receipt is scoped to the account and tracks the original payload digest. Plant maintenance and watering submit the saved plant version and reuse the online event and idempotency rules. Watering with fertilizer uses an active, scoped recipe saved with the offline catalog. A draft preserves the selected balance and dose. The server validates the recipe at the recorded time and deducts stock in the same transaction as the event. Planned plant creation reuses the online creation transaction and rechecks seed stock and location access. Verify the device, session, permissions, dependencies, and business rules on every submission. Commit the mutation and its idempotency receipt together. A retry returns the stored result for the same operation and payload.

### Conflict handling

Use optimistic versions for editable records. Append history through the existing domain services. Apply inventory movements in server transactions and surface stock or version errors for explicit resolution. Keep refused operations visible until the user resolves or removes them.

### Files

Each maintenance, watering, or gallery draft can carry one encrypted file. Files are capped at 2 MiB each and 4 MiB total in the queue. The library transaction saves the document and a scoped upload receipt together. The action references that receipt and reuses normal attachment authorization. Retrying can resend the file, and the receipt prevents a duplicate. The draft and its local bytes stay queued until the action is acknowledged. A document accepted before an action conflict remains in the private library. A gallery upload checks the saved plant version and adds the gallery link in the same transaction as the document and receipt. An opt-in selection of four library files is stored separately from plant data under the same passphrase, with a device-bound authorization ticket and a 24-hour deadline. The client verifies checksums before saving. The public service worker cache holds only the fallback page. The browser drops the file selection when the server rejects its ticket.

### Revocation and logout

Stop synchronization when the session or device is revoked. Clear cached records for the old account when signing out or switching accounts. Warn before discarding pending work. Revocation cannot erase a copy on an unreachable device.

### Execution

An app launch checks for pending drafts after authentication. Sync manually, or unlock a 15-minute session from the startup prompt or **My account → Security → Offline sites**. Automatic sync runs after unlock, on foreground return, and on reconnect while the app is open. When the browser supports Web Locks, one tab sends at a time and a waiting tab reads the updated queue before sending. The server checks operation identifiers on every replay. The passphrase stays in memory for that session. JSON requests have a 20-second deadline and individual file transfers have a 60-second deadline. Require a live server connection for device commands. Never queue a pump, socket, fan, or light command for later replay.

### Offline test coverage

The offline scope covers the site directory, plant summaries, site journal synchronization, and uploads for maintenance, watering, planned plants, and gallery photos. Test the same API contract on both databases, including concurrent commits, permission changes, conflicting versions, and replay after an interrupted response. Reuse existing domain services so the online and synchronized routes enforce the same rules. See [Desktop and mobile acceptance](local-development#desktop-and-mobile-acceptance).

## Browser BLE observations

The Bluetooth integration queues server-owned discovery, association and manual read operations. Linux Docker hosts can use the bounded Python/Bleak helper through BlueZ system D-Bus; macOS/Windows hosts can run the authenticated native Python relay using CoreBluetooth/WinRT. Both paths share the same standard read-only GATT protocol. The frontend polls opaque, user/session-scoped operation IDs and never accesses browser Bluetooth or submits sensor values. Encrypted addresses, version checks, deduplication and historical provenance stay in the backend. Relay HTTP is bounded, authenticated, private-address pinned and redirect-free; TLS is required unless the operator explicitly opts into a trusted local HTTP link. No extra Docker service, privileged mode, host networking, GATT writes or periodic collector is required. Physical platform/device acceptance remains pending. See [integration setup](https://github.com/kinouzero/canabicultarr/wiki/integrations#bluetooth-low-energy-ble).
