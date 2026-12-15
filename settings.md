# Application settings

Open **Administration → Settings** to change how the app works for everyone. For your own language, dark mode, or notification preferences, open [My account](https://github.com/kinouzero/canabicultarr/wiki/accounts#your-account).

| I want to… | Choose |
| --- | --- |
| Change the app title, date format, or colors | [General and themes](#general-and-themes) |
| Change which actions appear on plants | [Lifecycle](#lifecycle) |
| Reuse a comment or create a type | [Templates and types](#templates-and-types) |
| Connect a device service, email, or file storage | [Connections](#connections) |
| Choose how the app sends alerts | [Notifications](#notifications) |
| Limit how long readings are kept | [Data and retention](#data-and-retention) |
| Check my version | [About](#about) |

**Saving changes** — On the page, pause after editing to let the app save. In a dialog, use its save button. If a change fails, check the message and retry. If someone else changed the same settings, reload to review the latest values.

![General settings with identity and date controls](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/settings.png)

## General and themes

General controls the application title/subtitle and date/time presentation, with a preview. Choose a common short or long date format and a 12- or 24-hour clock. A display format does not change stored timestamps.

Themes offers supplied palettes and editable color definitions, including genetics colors and semantic action colors. Review contrast in light and dark modes after editing. Each user's appearance preference can follow the system or select light/dark explicitly.

## Data and retention

Open **Settings → Data** as an administrator. **Application status** shows the database engine, document storage, default queue, and recorded job failures. For local storage, the free space is for the volume holding your documents. An unavailable value means the app could not measure it. **Configured** means connection settings are present. Use **Connections** to test a service.

Open **Recent settings changes** to see who changed general settings, connections, the lifecycle, or notifications and when. The list includes the last ten changes recorded since this feature was installed. It keeps no setting values, passwords, or tokens.

On Docker, **Backups** shows the schedule and the number and most recent modification time of recognized archive files. The app skips unfinished files and symbolic links. An archive still needs a test restore to prove it is usable. On Desktop, check the backup destination in Desktop settings. Open **Recovery guide** for the steps for your installation. The guide is read-only. Always practice on an isolated copy.

### Check backup integrity

For Docker installations, the scheduler compares each encrypted archive with its original SHA-256 fingerprint daily at 04:35 UTC. The backup panel shows the latest check, verified files and warnings for unreadable, missing or changed files. **Not yet checked** covers new files awaiting their first check and older files that have no original fingerprint.

If a check fails, keep the affected copy, check the backup location and test another copy in isolation. An operator can run `php artisan backup:verify` to repeat the check. Keep the private key off the server. Only a separate test restore can confirm that you can recover your data.

### Keep or delete readings

The default is **Keep everything**. Leave it selected if you’re unsure. To delete older readings, [back up your data](https://github.com/kinouzero/canabicultarr/wiki/deployment#back-up-and-restore) first. On Desktop, use the [Desktop backup](https://github.com/kinouzero/canabicultarr/wiki/desktop#keep-a-backup).

- **One-time purge** removes old readings once. It leaves the scheduled rule unchanged. Select **Invalid readings only** to keep good, suspect, and unclassified readings. Enter 0 days to include recent invalid readings. Failed connections without a stored reading do not appear in the preview.
- **Automatic retention** removes old readings daily. Enabling or changing the rule also starts a cleanup immediately.

Review the cutoff date, scope, and estimated count in the preview. Previewing is safe. Confirming starts permanent deletion and requires a global administrator. Stopping a running cleanup takes effect after the current batch. Choosing **Keep everything** stops future automatic deletions. Neither option restores deleted readings. Plant history, stock movements, and files are separate.

## About

Select the version in the footer when an update is available, or open **About** to see the installed version, technologies, and [project link](https://github.com/kinouzero/canabicultarr). The app checks GitHub every 12 hours while visible and checks again when you return if the result has expired.

An unavailable check means the app could not confirm the latest version. Opening the release page leaves your installation unchanged. Follow the [Desktop](https://github.com/kinouzero/canabicultarr/wiki/desktop#keep-a-backup) or [Docker](https://github.com/kinouzero/canabicultarr/wiki/deployment#update-safely) steps to update it.

<details>
<summary>Which releases are considered?</summary>

The checker considers version tags from the 100 most recent releases, including alpha, beta, and RC versions. It skips drafts and unsupported tags. The footer and About share a cached result. Refreshing the page uses the same server cache. No user data or GitHub token is sent.

</details>

## Lifecycle

Follow the stages from top to bottom to check their durations and see where each action leads. Select the pencil next to a stage to change its duration, available actions, or destination. For a change that applies to only one strain, edit the strain’s durations instead. [See how stages work](https://github.com/kinouzero/canabicultarr/wiki/lifecycle).

## Templates and types

Choose **Comment templates** for text you often repeat. **Measurement types** describe what a sensor measures and its unit. **Maintenance types** are reusable choices for care actions. **Event types** classify entries. Built-in event types have protected behavior. Removing a custom choice leaves historical entries intact.

### Reuse a comment

1. Create a template, give it a name, and enter your text.
2. Open the variable list to insert details from the current record. For example, `{{ plant.name }}` inserts the plant’s name.
3. When recording an action, choose the template, review the filled-in text, and insert it. The selector appears only if you have active templates.

Example for a watering comment

```text
{{ plant.name }} — {{ date.today }}
Location: {{ plant.location.zone.name }}
Water: {{ action.inventory.waterLiters }} L
```

If a value is missing or the result is too long, correct it before inserting the comment. Editing a template later leaves saved comments unchanged.

For advanced templates, the variable list covers the plant, strain, location, readings, events, photos, and draft action you can access. Lists start at index 0. Use `.length` for their size. Date options include `date.today`, `date.now`, and `date.iso`. Variables insert plain text.

## Connections

Choose a service under **Access and storage**, **Home automation**, or **Notification delivery**. On a phone, tap the current service to choose another. See [required and optional environment variables](https://github.com/kinouzero/canabicultarr/wiki/installation#required-and-optional-variables) for startup requirements, fallback values and feature-specific credentials. Nonempty environment values lock matching fields. Blank secret inputs preserve existing credentials unless the UI explicitly offers removal. Editable connection fields save automatically after a short pause. Secret entries wait until you leave the field. Once the changes are saved, you can test the connection.

OIDC's display name and selfh.st icon are configurable, including through `OIDC_PROVIDER_NAME` and `OIDC_PROVIDER_ICON`. Use the generic `OIDC_ENABLED`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` and `OIDC_REDIRECT_URI` variables for any compatible provider. Set the strict callback to your public `/api/v1/auth/oidc/callback` URL, not an internal Docker hostname.

Connection tests have specific effects: storage checks access, provider tests read APIs, and MQTT authenticates without publishing commands. Mail/webhook/push tests can send messages. OIDC discovery success still requires an interactive login to validate the full callback and client configuration.

<details>
<summary>Connection details for server administrators</summary>

Connection configuration is provider-neutral. Homebridge uses its UI username/password and automatically renews its encrypted API session; no static token is needed. SMTP exposes server, port, credentials and sender, with TLS selected from the port. `DOCUMENTS_DISK` is the sole default file/photo destination (`documents` or `documents_s3`); it does not move existing files. Redis-compatible servers are supported independently of the chosen implementation.

</details>

## Notifications

This tab manages installation-wide channels and rules for delivery. User opt-ins live in My account → Notifications. Delivery attempts are visible in Monitoring → Journal → Delivery history. See [Alerts and journal](https://github.com/kinouzero/canabicultarr/wiki/notifications).
