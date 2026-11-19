# Application settings

Outside dialogs, settings and notification preferences save automatically after a short pause. If a save fails, your edits remain available to correct or retry. Reloading after a version conflict lets you review the latest settings.

Open **Administration → Settings**. Primary tabs group configuration; button-style subtabs select connection or catalog sections. Personal language, theme and notification preferences are in [My account](https://github.com/kinouzero/canabicultarr/wiki/accounts).

![General settings with identity and date controls](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/settings.png)

## General and themes

General controls the application title/subtitle and date/time presentation, with a preview. Choose a common short or long date format and a 12- or 24-hour clock. A display format does not change stored timestamps.

Themes offers supplied palettes and editable color definitions, including genetics colors and semantic action colors. Review contrast in light and dark modes after editing. Each user's appearance preference can follow the system or select light/dark explicitly.

## Data and retention

Measurement retention defaults to **keep everything**. The **Automatic retention** section shows the current rule and lets you configure or edit daily deletion. Enabling or changing the rule also starts an immediate purge. The separate **One-time purge** section deletes old measurements once without changing that rule. Both require a preview and explicit confirmation by a global administrator. Preview alone deletes nothing. Review the age cutoff, scope and estimated count before confirming.

A purge is irreversible. Keep a verified backup before deleting historical observations. **Keep everything** stops future automatic retention; it does not restore deleted samples. An active purge can be stopped at the next batch boundary. Plant events, inventory movements and document files are separate from measurement retention.

## About

The **About** tab shows the installed application version, PHP/Laravel runtime versions, principal technologies and links to the public [GitHub repository](https://github.com/kinouzero/canabicultarr). Once signed in, the footer checks published GitHub releases through the server every 12 hours while the application is visible, and rechecks when returning to a tab if the result has expired. An update indicator beside its version opens this About tab. Both views share the result and any in-flight request. Failed checks clear the indicator; public sign-in pages do not request protected metadata. The settings header's reload action refreshes the view using the same 12-hour server cache.

The checker compares versioned releases, including alpha/beta/RC pre-releases, among the 100 most recent releases. Drafts and unsupported tags are ignored. No published release, an unreachable repository, GitHub rate limits and network failures have distinct states; a failed check never means the installation is up to date. Release links open GitHub; installation remains manual. No GitHub token or user data is sent. The Docker build copies the frontend version manifest into the backend so the page and footer share the same application version.

## Lifecycle

Configure stages, icons, durations, care capabilities, transition branches and planned consumption in this tab. Apply a stage edit in its dialog to update the full configuration automatically. See [Lifecycle](https://github.com/kinouzero/canabicultarr/wiki/lifecycle) for snapshots and existing-plant behavior.

## Templates and types

Subtabs manage comment templates, measurement types, maintenance types and event types. Measurement types define a reading's nature/unit. Custom maintenance types are reusable choices; removing a choice preserves existing history. System event types have protected behavior; custom ones can be managed without rewriting historical entries.

Create a comment template with a readable name and text. Its searchable variable reference shows field descriptions, examples and available values. Typical variables include:

```text
{{ plant.name }} — {{ date.today }}
Location: {{ plant.location.zone.name }}
Water: {{ action.inventory.waterLiters }} L
```

Variables access the current accessible plant, strain, location, measurements, saved events, gallery and draft action. Use dot paths and zero-based list indexes; `.length` counts a list. `date.today`, `date.now` and `date.iso` provide date variants. The editor reference is authoritative for the available context; do not assume a missing field has a value.

When recording an action, choose an active template in the inline select, inspect its expanded text and insert it into the comment. The selector is hidden when no active templates exist. Missing values or an overlong result must be corrected before insertion. Expansion is plain text, not executable code; the recorded comment does not change later when the template changes.

## Connections

Configure storage, Home Assistant, Homebridge, MQTT, OIDC and delivery services in their respective subtabs. See [required and optional environment variables](https://github.com/kinouzero/canabicultarr/wiki/installation#required-and-optional-variables) for startup requirements, fallback values and feature-specific credentials. Nonempty environment values lock matching fields. Blank secret inputs preserve existing credentials unless the UI explicitly offers removal. Editable connection fields save automatically after a short pause. Secret entries wait until you leave the field. Once the changes are saved, you can test the connection.

OIDC's display name and selfh.st icon are configurable, including through `OIDC_PROVIDER_NAME` and `OIDC_PROVIDER_ICON`. Use the generic `OIDC_ENABLED`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` and `OIDC_REDIRECT_URI` variables for any compatible provider. Set the strict callback to your public `/api/v1/auth/oidc/callback` URL, not an internal Docker hostname.

Connection tests have specific effects: storage checks access, provider tests read APIs, and MQTT authenticates without publishing commands. Mail/webhook/push tests can send messages. OIDC discovery success still requires an interactive login to validate the full callback and client configuration.

## Notifications

This tab manages installation-wide channels and rules for delivery. User opt-ins live in My account → Notifications. Delivery attempts are visible in Monitoring → Journal → Delivery history. See [Alerts and journal](https://github.com/kinouzero/canabicultarr/wiki/notifications).

Connection configuration is provider-neutral. Homebridge uses its UI username/password and automatically renews its encrypted API session; no static token is needed. SMTP exposes server, port, credentials and sender, with TLS selected from the port. `DOCUMENTS_DISK` is the sole default file/photo destination (`documents` or `documents_s3`); it does not move existing files. Redis-compatible servers are supported independently of the chosen implementation.
