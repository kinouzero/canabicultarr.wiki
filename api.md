# API reference

The REST API is rooted at `/api/v1`. [OpenAPI](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/openapi.yaml) contains endpoint schemas and response contracts. Routes and request validators in `backend` are the implementation reference when adding or changing an endpoint; update the contract alongside them.

## Authentication and errors

The browser uses same-origin Laravel sessions and CSRF protection. `GET /api/v1/auth/csrf` initializes the required session/CSRF cookies. Local login, logout and current-user endpoints belong under `/api/v1/auth`. OIDC redirects/callbacks also use this prefix. Do not put credentials into query strings.

Successful resource responses use a `data` wrapper. Errors expose a stable `error.code`; validation errors include a field error map. Codes are translated by the frontend. Do not show raw exception messages or provider responses to users.

Treat 401 as authentication loss, 403 as missing permission and version conflicts as a need to reload/reconcile. Do not resubmit a stale update indefinitely. Use resource UUIDs, pagination, supported filters and the version field required by the specific operation.

## Main endpoint families

| Family | Purpose |
| --- | --- |
| `/setup`, `/auth`, `/users`, `/access-profiles` | Bootstrap, sessions, identity and access |
| `/sites` | Nested site, room and zone infrastructure |
| `/strains`, `/plants` | Catalog, records, actions, history and photos |
| `PATCH /strains/batch` | Apply shared traits to 1–100 distinct strain IDs with their current versions. Send `strains` and `changes`. A conflict rejects the entire selection. |
| `/assets`, `/sensors`, `/measurement-types` | Hardware, assignments and channels |
| `/measurements` and channel report/export routes | Observations and bounded history |
| `/events` | Operational journal and revisions |
| Document and inventory routes | Private files, folders, stock and movements |
| Integration routes | Provider imports, source bindings and diagnostic status |
| Settings and notification routes | Versioned configuration and delivery controls |

This table groups capabilities; use OpenAPI and actual route definitions for exact verbs and nested URLs instead of constructing an endpoint from the family name.

## HTTP ingestion

`POST /api/v1/ingestion/http/{source}` uses its own source-specific bearer token, not a browser session. Send the JSON value, exact configured unit and timezone-aware `observed_at` timestamp. Keep decimal values as strings when exact precision matters. Source pause, expiration and revocation are authoritative. Token issuance reveals the credential once; store it securely on the sender.

Samples are validated and retain source/device/channel identity plus observed and received times. Repeated and out-of-order samples must follow the ingestion endpoint's deduplication semantics; do not invent a client-side timestamp to force a reading through. See [integrations](https://github.com/kinouzero/canabicultarr/wiki/integrations) for setup.

## Culture overview and planning

The activity series in `/culture/overview` and the planner use the instance time zone from the server's `TZ` variable or the time zone of the computer running Desktop. Authenticated clients read the effective IANA name from `GET /instance-settings` in `data.timezone`. Calendar days run from local midnight up to, but excluding, the next local midnight. Timestamps remain UTC. A culture export keeps the zone selected when queued, even if the server configuration changes before rendering.

Desktop always uses its host computer's time zone. On a server, a configured `TZ` takes precedence over the request's `timezone` for planning and culture exports. Without it, the application defaults to UTC and API clients can supply their own time zone for these requests.

Send `include_calendar=1` with `from`, `range_days` and the instance `timezone` to `/culture/planning` to get the paginated list and full daily counts in one response. The optional `calendar` array uses the same cells as `/culture/planning/calendar`. Counts cover every matching page within the requested dates and access scope. Changing the page affects only the detail rows. The weekly summary combines action kinds for each day's scheduled and recorded totals.

Each row's `phase` remains the plant's current stage. For recorded actions, `eventStage.id` identifies the stage immediately after the action. The optional name reflects the label captured when the event was saved. Scheduled actions have a null `eventStage`.

## Private uploads

The server checks access before the transfer and again before committing the document. An upload can therefore fail if the session, permissions, folder or target changes during the transfer. When two mobile attempts use the same upload ID and identical input, the server returns the saved document and removes the redundant copy.

## Long-running operations

Collection and larger exports can return an accepted/queued result before work completes. Poll the operation status and distinguish ready, failed, cancelled and expired. An accepted command does not prove a provider measurement exists. Export artifacts are private, time-limited and subject to authorization at download.

Keep caller retries idempotent where request keys are supported, and preserve the same key/options when retrying the same operation. A new request key means a new operation. Do not blindly retry uncertain physical device commands.

When you retry plant creation with the original `request_id` and unchanged input, the API returns the same plants in their original order. If a plant in the request was deleted, the entire retry returns HTTP 409 without a new inventory movement. The server retains only the creation key for this check. Keys for records deleted before this migration cannot be recovered. Use a new request ID only for a deliberate new creation.

## Device control discovery

`GET /api/v1/power-targets` and `GET /api/v1/pump-targets` accept a provider and an optional `asset_id`. Editing an imported hardware record limits discovery to the linked device on the current provider instance. Manually added hardware can discover compatible controls across the chosen integration.

## Pump stop controls

`GET /api/v1/assets/{asset}/pump-context` returns `running` for a timer/manual activation that blocks a new start, and `stoppable` for the activation available to stop manually. `stoppable` can include the latest auto-mode activation; it indicates command availability rather than a live measurement of the pump state. Both fields are nullable.

`POST /api/v1/assets/{asset}/pump-activations/{activation}/stop` also accepts stoppable auto-mode activations. It preserves the configured mode and does not record watering. Repeated confirmed stops are idempotent. Press-only Home Assistant button/input_button targets reject stopping because they have no off command. Hardware permissions and the activation's original provider instance remain enforced.

## Live device readings

`GET /api/v1/assets/{asset}/live-readings?sensor_ids[]=...` reads up to ten enabled channels belonging to an authorized hardware record. Only the enabled source on the current provider instance is used; ambiguous sources are skipped. The response contains channel IDs, validated values/units, provider timestamps, quality and freshness. Unavailable states have a null value. This operation never commands hardware or writes measurement history.

Live and canonical plant/dashboard readings include `sourceRevision`, an opaque provider-binding fingerprint. It changes when the source link, version, entity or configured instance changes; no credential or provider address is exposed. Clients discard snapshots for obsolete bindings and release unavailable snapshots when a newer canonical measurement arrives. Canonical readings include `device.category` for hardware-specific controls.

Pump dialogs use `GET /assets/{asset}/pump-context` with optional `search` (120 characters), `page` and `plant_id`. The response contains `plants` plus `plantsMeta` with fifty choices per page. `GET /assets/{asset}/pump-status` returns only mode, seconds, running and stoppable activations for lightweight polling; both require hardware editing rights and neither contacts the provider.

### Browser Bluetooth readings

These requests require `integrations.manage` and global location access. Use JSON bodies and the usual CSRF and session rules. All paths below start with `/api/v1/integrations/bluetooth/`.

| Request | Body and result |
| --- | --- |
| **GET** `status` | Host-side enablement, adapter and latest operation ID |
| **POST** `discovery` | `request_id` UUID; queues server discovery, returns operation (202) |
| **GET** `operations/{id}` | User/session-scoped operation: pending/completed/failed, data and safe error code |
| **GET** `devices?page=1&per_page=20` | Paginated associations; no radio address or identity hash |
| **POST** `devices` | `request_id`, `discovery_id`, `candidate_id`; queues server association and initial reading (202) |
| **PATCH** `links/{id}` | `version`, `is_enabled`; 204 |
| **DELETE** `devices/{id}` | `version`; 204, history preserved |
| **POST** `devices/{device}/readings` | `request_id`, `version`; queues server read (202). Client readings/timestamps prohibited. |

Readings are atomic per request. Duplicate kinds are invalid. Exact same channel/time/value repeats are idempotent; conflicting values return 409 without partial writes. Percentages are 0–100, battery is integral, and temperature is −273.15–327.67 °C. Device/channel configuration conflicts return 409; invalid/stale timestamps return 422. Pairing is limited to ten requests/minute and collection to sixty/minute per authenticated client. A Bluetooth channel cannot also bind to HTTP or MQTT. These endpoints import observations; they do not authenticate the physical truth of browser-supplied sensor data and do not issue hardware commands.

MQTT and HTTP sources without stored readings can be removed with a versioned `DELETE /api/v1/integrations/{mqtt|http}/sources/{source}`. Sources with measurement history return 409. Pause them to keep their readings and provenance.

For equipment, `PATCH /api/v1/assets/{asset}` accepts `add_location: { type, id }` to append a site, room or zone without replacing the existing assignments. Supply either `locations` or `add_location`.
