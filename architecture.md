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

## Browser BLE observations

The Bluetooth integration queues server-owned discovery, association and manual read operations. Linux Docker hosts can use the bounded Python/Bleak helper through BlueZ system D-Bus; macOS/Windows hosts can run the authenticated native Python relay using CoreBluetooth/WinRT. Both paths share the same standard read-only GATT protocol. The frontend polls opaque, user/session-scoped operation IDs and never accesses browser Bluetooth or submits sensor values. Encrypted addresses, version checks, deduplication and historical provenance stay in the backend. Relay HTTP is bounded, authenticated, private-address pinned and redirect-free; TLS is required unless the operator explicitly opts into a trusted local HTTP link. No extra Docker service, privileged mode, host networking, GATT writes or periodic collector is required. Physical platform/device acceptance remains pending. See [integration setup](https://github.com/kinouzero/canabicultarr/wiki/integrations#bluetooth-low-energy-ble).
